# Metabolic reconstruction

Like Copilot says: Metabolic reconstruction is the process of inferring the metabolic
network of an organism from its genomic data. This involves identifying genes that
encode metabolic enzymes, predicting the reactions they catalyze, and integrating these
reactions into a coherent network. The reconstructed network can be used to study the
organism's metabolism, predict its growth on different substrates, and identify
potential targets for genetic engineering or drug development.

Usually metabolic reconstructions have two objectives:

1. Identify all metabolic reactions encoded by enzymes in an organism's genome, and
2. Create a closed metabolic network that is capable of producing biomass (gapfilling)

Both usually requires what is called a universal model, which is the collection of all
metabolic reactions across many organisms along with their genomic information and (an)
associated biomass reaction(s). The universal model is usually capable of producing
biomass by default.


## Common universal models

- [BIGG](http://bigg.ucsd.edu/) well-annotated but at this point abandoned and very
  outdated
- [MODELSEED](https://modelseed.org/biochem/reactions) large well-annotated database, no
  supplied universal model or default biomass reactions
- [GAPSEQ](https://github.com/jotech/gapseq) manually curated universal model for use
  with the `gapseq` tool
- [AGORA](https://www.nature.com/articles/s41587-022-01628-0) manually curated,
  universal model is not provided publically, compatible with RECON

One important thing to know here is that all models built from the same universal models
used the same ID systems for metabolites and reactions. So they can be combined into
community models for instance. This is generally not true across universal models.

## Reconstruction paradigms

Without going into detail there are mainly two paradigms when reconstruction from an
organisms genomes. Both start by matching the identified proteins against the the
respective universal model but differ in how they complete the network. Bottom-up
approaches like GAPSEQ start with a skeleton of the found reaction and then try to add
as few reractions as possible to generate a connected model that can produce biomass.
Top-down approaches like CARVEME start from the universal model and then cut away as
many reactions as possible that had no associated protein in the organism.

![reconstruction paradigsm](assets/reconstruction.png)

> [!NOTE] 
> One thing to note is that a reconstruction framework's performance will depend
> on the approach *and* the universal model.

CARVEME is fast and has a very efficient approach *but* the universal model is so
outdated that it does not build good models anymore. That's why our current SOP is using
GAPSEQ.

# Reconstruction using GAPSEQ

## Setup

GAPSEQ is different to install and there are several caveats when setting up its
databases. Due to this we provide a Docker container that is updated regularly. If you
want to use it locally you will need to install [Apptainer](https://apptainer.org/). On
the MedBioNode we will use singularity. If you run the commands further down locally,
just replace `singularity` with `apptainer`.

> [!TIP] 
> A Docker container is a lightweight, portable, and self-sufficient software
> package that includes everything needed to run an application. Containers ensure
> consistency across different environments by isolating the application from the host
> system. For more details, visit the [Docker
> documentation](https://docs.docker.com/get-started/).

Singularity is installed everywhere on the MedBio node.

```bash
singularity run docker://cdiener/gapseq gapseq -v
```

This will download and cache the container the first time.

Creating an alias so it's less work to type. But this into your `.bashrc` if you want it
to survive a new login/logout.

```bash
alias gapseq="singularity run -B $TMPDIR,$HOME docker://cdiener/gapseq gapseq"
```

Now you can run gapseq just with:

```
gapseq test
```

> [!IMPORTANT] 
> By default singularity can only access files in your home directory.
> Access to other locations can be given with the `-B` option.

If you are working on isilon you can use the following for example:

```bash
singularity run -B $TMPDIR,/home/isilon/users/o_xxxxx docker://cdiener/gapseq gapseq [...] [MY_FILES]
```

You can chain more locations with a `,`

```bash
singularity run -B $TMPDIR,/home/isilon/users/o_xxxxx,/home/conda/int_microbiome docker://cdiener/gapseq gapseq [...] [MY_FILES]
```

And you can again alias the full singularity command including the `-B` options to
shorten it. The following should cover most use cases:

```bash
alias gapseq="singularity run -B $TMPDIR,$HOME,/home/isilon/users/$USER docker://cdiener/gapseq gapseq"
```

From here you can either run gapseq manually or by using our workflow.

## Bare Metal GAPSEQ

Please also see the [official GAPSEQ documentation]().

The first steps in GAPSEQ essentially match the proteins in your genome or assembly to the GAPSEQ
universal model. Multiline commands are connected by `\`.

```bash
gapseq find -O -p all -K 1 -v 1 -t Bacteria -b 100 [MY_GENOME.fna]
```

This will look for all known reactions in offline mode (`-O`) using one CPU (`-K 1`)
and using the Bacteria universal model (for Archaea use `-t Archaea`). We will use a
BLAST bit score of 100 as threshold.

> [!TIP]
> GAPSEQ often does not clean up its temporary files well. So clean your temporary directory
> often when using GAPSEQ.

This will create output tables for all found reactions and pathways which you should check manually.
There should be at least a few hundred reactions that were found otherwise something went wrong.

After that, we do the same thing for all the transporters.

```bash
gapseq find-transport -K 1 -v 1 -b 100 [MY_GENOME].fna
```

After that we start building the draft model which adds the biomass reaction but may still
result in a model that can not grow.

```bash
gapseq draft \
    -r [MY_GENOME]-all-Reactions.tbl \
    -t [MY_GENOME]-Transporter.tbl \
    -p [MY_GENOME]-all-Pathways.tbl
    -b Bacteria" \
    -u 100 \
    -l 50 \
    -c [MY_GENOME].fna
```

After that we perform gapfilling on a medium. This can be a prespecified [medium provided
by GAPSEQ](https://github.com/jotech/gapseq/tree/master/dat/media) or you can have GAPSEQ derive
the minimal medium for you:

```bash
gapseq medium -m [MY_GENOME]-draft.RDS \
    -p [MY_GENOME]-all-Pathways.tbl \
    -o medium.csv
```

> [!TIP]
> You can tell GAPSEQ to fulfill particular requirements in your growth medium using the
> `-c` option. For instance, to force an anerobic medium use `-c cpd00007:0`. You can look
> up GAPSEQ metabolite IDs using [MODELSEED](https://modelseed.org/biochem/compounds).

Using either the minimal medium or a prespecified one we can now perform the final
gapfilling on the medium (in the `medium.csv` file).

```bash
gapseq fill -m [MY_GENOME]-draft.RDS \
    -n medium.csv -c {id}-rxnWeights.RDS \
    -b 50 -g [MY_GENOME]-rxnXgenes.RDS -k 0.01
```

Here `-k` denotes the target growth rate. This will now produce an XML file that contains your
gapfilled model in [SBML](sbml.org) format which can be used by most downstream tools.

