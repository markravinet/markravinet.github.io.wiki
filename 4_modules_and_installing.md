# Modules, programs and installations
Mark Ravinet

## Introduction

Now that you know how to work on the cluster and manage your data, you
will need to use different software during your analyses. There are two
ways to currently do this. The first is to use a set of modules
installed on the cluster. Alternatively, you can install programs
yourself. Finally, you can use templates or pre-made environments to
install a suite of tools that a pipeline might need to run.

## Modules on the cluster

Preinstalled programs on Saga can be easily accessed using the `module`
command. This is very similar to loading packages in R - the main
difference here however is that you cannot install them yourself.

Once you have logged in, you can check the modules you have loaded like
so:

``` {shell}
module list
```

If you want to see all the modules available to you, you can use the
following:

``` {shell}
module avail
```

You can also use this for specific information on certain packages -
i.e:

``` {shell}
module avail bcftools
# a similar option
module spider bcftools
```

One thing to note with this example is that there are multiple options
available. Often there are multiple versions of a software installed. It
is important to make sure you use the one you intend to!

Let’s say we want to load `bcftools`, we would use the following:

``` {shell}
module load BCFtools/1.17-GCC-12.2.0
```

You will need to do this everytime you log in, as that automatically
purges all loaded modules. To unload a specific module:

``` {shell}
module unload BCFtools/1.17-GCC-12.2.0
```

If you want to get rid of everything loaded:

``` {shell}
module purge
```

For more information on modules, see
[here](https://documentation.sigma2.no/software/modulescheme.html)

## Installing things yourself

Often you will need to install things yourself. The easiest way to do
this is to use `miniconda` - i.e. a stripped down version of the full
`conda` package manager. At the moment, we do not have a shared group
`conda` installation, so it is important you maintain your own properly.

### Setting up conda

Firstly, ensure you are in your directory on `/cluster/projects/` -
i.e.:

``` {shell}
cd /cluster/projects/nn10082k/name
```

Next, use `wget` to download the latest version of `miniconda`:

``` {shell}
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```

We then load this with bash which will install `conda` in your
directory. **NB** even though we downloaded miniconda, it is still
(confusingly) referred to `conda` when you use it:

``` {shell}
bash Miniconda3-latest-Linux-x86_64.sh
```

Once installation is done, you can update `conda` like so:

``` {shell}
conda update conda
```

It’s also important to ensure you have access to the `bioconda`
channels, which have a lot of the important tools we use in our
analyses. Do this like so:

``` {shell}
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
```

Finally, we will install `mamba` which is a much faster wrapper for
`conda`

``` {shell}
conda install -c conda-forge mamba
```

### Installing with conda

There are lots of possibilities with `conda`. For example, you can set
up environments for specific analyses. You can also install packages
directly. Here is a simple example with installing the latest version
`bcftools` using `mamba`:

``` {shell}
  mamba install bcftools
```

You can check the bioconda website for examples of recipes for how to
install packages.
[Here](https://bioconda.github.io/recipes/bcftools/README.html) is an
example with `bcftools`. You can also install environments from others -
i.e. such as with [the genotyping
pipeline](https://github.com/markravinet/genotyping_pipeline).
