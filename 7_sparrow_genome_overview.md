# Sparrow genome resources overview

## Introduction 

There are now an increasing number of available Passer sparrow genomes. To make it a bit easier to navigate, I have written this general guide to help you get a quick overview and to understand which resources are available to the group. This also includes a short guide on how to convert your datasets between different assemblies. 

## Genome assemblies

For now, this guide will only focus on assemblies for the house sparrow (*Passer domesticus*) - although there will be more information others in the near future. At present, there are **two high quality, widely used house sparrow** reference genomes. 

- **bPasDom1** - this was released in 2024 and is the current newest genome available. It was sequenced using Pac Bio and Hi-C technologies, so it is chromosome level without anchoring to any other genomes and is fully haplotype resolved. It is from a single female individual from the Faroe Islands. There is no current publication for this genome but you can find the information on it at NCBI [here](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_036417665.1/)
- **Passer_domesticus-1.0** - this was published by [Elgvin et al (2017)](https://www.science.org/doi/10.1126/sciadv.1602996) and was sequenced at UiO. This is a chromosome level assembly too but it was sequenced with short-read technology and is anchored to the Zebra Finch assembly. It is from a juvenile female caught in the Helgoland archipelago in Norway. You might also know it as `house_sparrow_genome_assembly-18-11-14.fa` - it is the primary assembly used by the group to date (Jan 2026). The NCBI information on this assembly is [here](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_001700915.1/). 

### A note on the naming conventions of these assemblies

When you look at the fasta files for both assemblies on the cluster, you will see that in the Elgvin genome, these are called `chr1`, `chr2` etc. This is not the case in the bPasDom1 genome or even the Elgvin genome on NCBI. To make it more confusing, there are two versions of the bPasDom1 genome and the chromosomes have different names if you look at the NCBI pages. 

The reasons for a lot of this confusion is that sequence data is typically pulled from two different databases - Refseq or Genbank. Refseq is curated and manually checked - therefore is now considered the gold standard. Genbank is older and an archive that can be submitted to by anyone in the world. It also draws from other databases. See [here](https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.what_is_the_difference_between_1) for a full explanation. Refseq did not exist when the Elgvin genome was put together and so it has only one chromosome code. The guide below should hopefully clarify things:

- Elgvin genome has only one form of sequence from Genbank - i.e. Chromsome 1 is CM004528.1
- bPasDom1 has two sequence sources - Genbank and RefSeq
    - Genbank - Chr1 - CM071426.1
    - RefSeq - Chr1 - NC_087474.1

For clarity, when using bPasDom1 you should **only** use the Refseq version. This is the version uploaded to the cluster and it is also the same naming convention used in all the annotation files. This will ensure it is compatible with all liftover scripts. 

## Chromosome differences between assemblies

One additional confusing point is that the chromosomes are different between the two different assemblies. In the Elgvin assembly, like many bird genomes, they are named after anchoring to the Zebra Finch genome, where chromosome 2 is the largest chromosome. For the bPasDom1 assembly, the chromosomes are ordered by size. This means that chromosome 2 in Elgvin is chromome 1 in bPasDom1. Confusing! 

Luckily, you can easy view the two genomes aligned [here](https://www.ncbi.nlm.nih.gov/cgv/browse/GCA_001700915.1/GCF_036417665.1/56295/48849) to see the differences. A table for conversion is coming soon! 

## Genome assemblies on Saga

All sparrow references and their annotations are available in the directory: `/cluster/projects/nn10082k/ref`

The main files are:

- **Elgvin genome**
    - `house_sparrow_genome_assembly-18-11-14.fa` - unmasked fasta (as a general reference)
    - `house_sparrow_genome_assembly-18-11-14_masked.fa` - repetitive region masked fasta (for population genomic mapping)
    - `house_sparrow.gff` - the genome annotation - based on trancriptomic data from sparrows

- **bPasDom1** 
    - `GCF_036417665.1_bPasDom1.hap1_genomic.fna` - refseq umasked genome sequence
    - `GCF_036417665.1_bPasDom1.hap1_genomic.gff` - refseq based genome annotation - i.e. pulled from NCBI databases

## Centromeres

For some analyses, it is important for you to know where the centromeres are in the genome you are working with. These are generally quite tricky to identify but thanks to Susan Johnston and her lab in Edinburgh, we have a reasonable idea of where they might be for some of the chromosomes. These are mapped mainly to the **bPasDom1** reference but I have also lifted over the coordinates to the **Elgvin** reference. 

You can find all centromere positons in this directory: `/cluster/projects/nn10082k/ref/centromeres`

## Switching between assemblies 

There will likely be some occasions when you need to switch between the two different assemblies that we have available to us. In order to do this, you need to perform an assembly liftover. There are many tools for this but the most convenient and the one I will encourage you to use is [CrossMap(https://crossmap.readthedocs.io/en/latest/#)]. I have already installed this via `conda` and it is simple to use.

### Loading CrossMap

To load CrossMap, you first need to load conda:

```{shell}
module load Miniconda3/23.10.0-1
source ${EBROOTMINICONDA3}/bin/activate
```

After this, you can load the CrossMap environment I have set up. 

```{shell}
conda activate /cluster/work/users/msravine/crossmap
```

### Running CrossMap

Now you can easily liftover a file from one assembly to the other. To do this, you need to use the chainfiles which are available here: `/cluster/projects/nn10082k/ref/chainfiles`.

We will use a simple example of a bedfile here, but if you want to do this for more complex files (CRAMS, vcfs etc), see the [CrossMap documentation](https://crossmap.readthedocs.io/en/latest/#input-and-output). 

### An example of lifting over a bedfile

First we will create a simple bedfile:

```{shell}
echo -e "chr2\t100\t2000" > test.bed
```

Then we run CrossMap to flip this from the Elgvin coordinates to the bPasDom1 coordinates. 

```{shell}
CrossMap bed Elgvin_to_bPasDom1.chn test.bed
```

This will print the new coordinates to the screen but you can easily do this for many many positions in the genome and write it to an output file. For larger examples, it is **strongly** recommended that you use CrossMap within a slurm script.

Note that this example is to show how to liftover from Elgvin to the new genome. If you wish to convert the other way, you can use the `bPasDom1_to_Elgvin.chn` chain file. 

## Other sparrow resources of use

If you are doing population genomic analyses, you might need to use recombination maps. You can find these in the following directory: `/cluster/projects/nn10082k/recombination_maps`. Note that these are derived from the linkage map published [here](https://pubmed.ncbi.nlm.nih.gov/31912659/), developed using the Elgvin genome and *crucially* is for the autosome only. 

A more recent recombination map, which was caclulated on the bPasDom1 reference genome is available from [this paper](https://academic.oup.com/mbe/article/41/9/msae179/7741119) published by Susan Johnston's group. It is not currently available on Saga but can be uploaded if you wish.

