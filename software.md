# Supported software stack

> [!IMPORTANT]  
> You are allowed to use any software stack that you want. The following is a list of what we currently manage
> and where I can give you support or debugging advice. Everybody is always invited to add new options here and 
> provide support.

## Programming languages

![Python](https://img.shields.io/badge/-Python-000?&logo=Python)
![R](https://img.shields.io/badge/-R-000?&logo=R)
![Go](https://img.shields.io/badge/-Go-000?&logo=Go)
![C](https://img.shields.io/badge/-C-000?&logo=C)
![Rust](https://img.shields.io/badge/-Rust-000?&logo=Rust)
![Rust](https://img.shields.io/badge/-Bash-000?&logo=GNUBash)

## Workflow/Pipeline management

[![Nextflow](https://img.shields.io/badge/-Nextflow-313)](https://nextflow.io)

The [lab pipelines](https://github.com/dienerlab/pipelines) are currently written in Nextflow and optimized to run on a Slurm HPC cluster (optimization in progress). Thus, getting familiar with Nextflow is recommended.

We do have a lab team on https://cloud.seqera.io . If you are using Nextflow pipelines you will be added to the team
for monitoring.

### Current state of the [lab pipelines](https://github.com/dienerlab/pipelines)

✓⤫ = optimized for SLURM /
✓✓ = optimized for SLURM and tested on MedBioNode

- **16S amplicon sequencing** ✓✓ 
- **Metagenomics**
  - base ✓✓ 
  - binning ✓✓
  - replication rates ✓⤫
  - simulation ✓✓
- **Metatranscriptomics** 
  - with MGX ✓⤫
  - <i>de novo</i> ✓⤫
- **Isolates/Strains** 
  - assembly + phylogenetics ✓⤫
  - replication rates ✓⤫
- **Genome-scale metabolic models** 
  - builder ✓✓
- **MEDI** ✓✓

### Learning resources

- [Official Nextflow training](https://training.nextflow.io/)
- [Nextflow Docs](https://nextflow.io/docs/latest/index.html)

## Version control

![Git](https://img.shields.io/badge/-Git-000?&logo=Git)

Hosting on Github as you can see :wink:

### Learning Resources

- [Start your journey on GitHub](https://docs.github.com/en/get-started/start-your-journey/git-and-github-learning-resources)
- https://learngitbranching.js.org/
- [When stuff breaks...](https://ohshitgit.com/)

