Disclaimer
==========

This is pre-publication software that is currently under active development.
Use it at your own risk. Bug reports are welcome, but
user support is not provided at this time.


# ARIBA: Antimicrobial Resistance Identification By Assembly

ARIBA is a tool that identifies anitbiotic resistance genes by running local assemblies.
It can also be used for [[MLST calling|MLST-calling-with-ARIBA]].

The input is a FASTA file of reference sequences (can be a mix of genes and noncoding sequences) and paired sequencing reads. ARIBA reports which of the reference sequences were found, plus detailed information on the quality of the assemblies and any variants between the sequencing reads and the reference sequences.

# Installation

Please see the [readme](https://github.com/sanger-pathogens/ariba) from the ARIBA github repository for installation instructions.

# Synopsis

Get reference data. In this example, from
[CARD](https://card.mcmaster.ca/), but we also support several others
(see [[getref|Task:-getref]] for a full list), or
you can provide your own.

    ariba getref card out.card

Prepare reference data for ARIBA

    ariba prepareref -f out.card.fa -m out.card.tsv out.card.prepareref

**Important:** if the previous command reported warnings about removed sequences or variants, please take notice of them!
Inconsistent/bad data is removed and reported
in log files. If this happens, a warning will be written to
stderr. **It is important to check any removed sequences and/or
variants. If you are missing a gene from your final output after running
ARIBA, please check that it was not removed by `prepareref`.**


Run local assemblies and call variants

    ariba run out.card.prepareref reads1.fastq reads2.fastq out.run

Summarise data from several runs (in this case 3)

    ariba summary out.summary out.run1/report1.tsv out.run2/report2.tsv out.run3/report3.tsv

View the results in 
[Phandango](http://jameshadfield.github.io/phandango/)
by dragging and dropping the files `out.summary.phandango.tre` and
`out.summary.phandango.csv` into the Phandago window.


# Tasks

The installation installs a single script called `ariba`, which can be used to run
several tasks. Run `ariba` with no options to list all the available tasks.
The tasks are:

* [[getref|Task:-getref]]: Download reference data
* [[prepareref|Task:-prepareref]]: Prepare reference data for running the pipeline
* [[refquery|Task:-refquery]]: Get cluster or sequence info from prepareref output
* [[run|Task:-run]]: Run the ARIBA local assembly pipeline
* [[summary|Task:-summary]]: Summarise multiple reports made by `run`
* [[micplot|Task:-micplot]]: Plot MIC data
* [[expandflag|Task:-expandflag]]: Expands flag column of report file
* [[flag|Task:-flag]]: Translate the meaning of a flag output by the pipeline
* [[aln2meta|Task:-aln2meta]]: Make metadata input to preparef, using multialignment and SNPs
* [[test|Task:-test]]: Run on a small test dataset
* [[pubmlstspecies|Task:-pubmlstspecies]]: Get available species from PubMLST
* [[pubmlstget|Task:-pubmlstget]]: Download data for one species from PubMLST
* [[version|Task:-version]]: Print versions and exit


