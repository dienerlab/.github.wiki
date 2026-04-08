# Setting up your environment

You should be able to SSH into the login node. From there you can run the following to get the basic lab setup.

```python
python3 <(wget https://github.com/dienerlab/.github/raw/main/setup.py -q -O-)
```

## Managing your session with tmux

Right now when you disconnect from the login node by exiting from SSH or disconnecting your VPN, any program running in your session will be killed :skull: To keep sessions alive we use Tmux. You can start it on the server by typing `tmux` and Enter. This will look almost the same (except for some weird info on the bottom). You can get an idea what you can do with tmux by looking through the [tutorial](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/). Just note that the modifier key in our config is `Ctrl + a` and not `Ctrl + b` as is the default. 

For instance, create a new window/tab by pressing `Ctr + a` followed by `c`. You see that there is a new tab on the bottom and you can change between them by clicking on them with your mouse. Switch to the new tab and type `btm` and you will get a nice overview over the current resource usage. Use `?` for help while it is running or quit by using `q`. 

This session will now survive any disconnect and when you log in to the server again you can use `tmux attach` to re-attach to it and find everything as you left it. If you ever want to start with a clean slate use `tmux kill-session`.

## Nextflow

The installed `.bashrc` already optimizes some nextflow settings. You will also need a nextflow config. For our lab [please use the lab config](https://github.com/dienerlab/internal/wiki/configs) for the MedBio Node. If you are not in the lab but still want to use the setup the [config from the pipeline repo](https://github.com/dienerlab/pipelines?tab=readme-ov-file#nextflow-configuration) should get you close.

## Optional tools

### Resource Monitor

A better resource monitor can be installed by copying and pasting the following into the terminal after logging in.

```bash
wget https://github.com/aristocratos/btop/releases/download/v1.4.6/btop-x86_64-unknown-linux-musl.tbz -O btop.tbz && \
tar -xf btop.tbz && (cd btop && PREFIX=~/.local make install) && rm -rf btop.tbz btop
``` 

After this just type `btop` in any tmux panel to launch a resource monitor. Use `ESC` for the options. You can control panels with your mouse
as well.

### Default metagenomics environment

Set up the default metagenomics environment with mamba:

```bash
wget https://github.com/dienerlab/pipelines/raw/main/metagenomics/conda.yml && \
mamba env create -f conda.yml
```

After that you can activate the environment with:

```bash
conda activate metagenomics
```

In that environment you will also find nextflow. If you want to use nextflow follow the [internal instructions](https://github.com/dienerlab/internal/wiki/configs) first.
