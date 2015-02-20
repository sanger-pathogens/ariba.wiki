# ARIBA: Antibiotic Resistance Identification By Assembly

ARIBA is a tool that identifies anitbiotic resistance genes by running local assemblies.

The input is a FASTA file of reference genes and paired sequencing reads. ARIBA reports which of the reference genes were found, plus detailed information on the quality of the assemblies and any variants between the sequencing reads and the reference genes.

# Installation

Please see the [readme](https://github.com/sanger-pathogens/ariba) from the ARIBA github repository for installation instructions.

# Usage

The installation installs a single script called `ariba`. With your reference genes in the FASTA file `genes.fasta`, and forwards and reverse paired reads in the FASTQ files `reads_1.fq`, `reads_2.fq`, run:

    ariba run genes.fasta reads_1.fq reads_2.fq out_dir

Important: ARIBA assumes that read _N_ in the file `reads_1.fq` is the mate of read _N_ in the file `reads_2.fq`.
All output files will be put in a new directory called `out_dir`.

To see all the options, use `--help`:

    ariba run --help

# Ouptut

A summary of ARIBA's findings can be found in the file `report.tsv` (or the same information is written to the Excel file `report.xls`, if you prefer). There is at least one row per gene that had reads mapped to it. The meaning of the columns is as follows:

| Column          | description |
|-----------------|-------------|
| 1. gene         | Name of gene from reference input FASTA file |
| 2. flag         | Number encoding assembly outcome (see below for explanantion) |
| 3. cluster      | Cluster number that gene came from |
| 4. gene_len     | Length of reference gene in nucleotides |
| 5. var_type     | Type of variant |
| 6. var_effect   | Effect of variant |
| 7. new_aa       | New amino acid(s) in the assembled gene |
| 8. gene_start   | Position of nucleotide in reference gene where variant starts |
| 9. gene_end     | Position of nucleotide in reference gene where variant ends |
| 10. gene_nt     | Nucleotide in reference gene |
| 11. scaffold    | Name of assembly scaffold |
| 12. scaff_len   | Length of scaffold |
| 13. scaff_start | Position of nucleotide in scaffold where variant starts |
| 14. scaff_end   | Position of nucleotide in scaffold where variant ends |
| 15. scaff_nt    | Nucleotide in scaffold |

If a gene is assembled with no variants then there will be one row for that gene, with information only in columns 1, 2 and 3. Otherwise, there is one row per variant. If you want a short summary of genes present and the corresponding flags, run:

    cut -f1,2 report.tsv | uniq

ARIBA currently keeps all files relating to assembly in the output directory. There is one directory per gene that had any reads mapped to it. This may change in future and most files will be deleted unless the user requests for them to be left on disk. The files likely to be of most use are:
* `assembly.fa` - a FASTA file of the assembly of the gene
* `assembly.reads_mapped.bam` - a sorted indexed BAM file of reads mapped to the assembly
* `reads_1.fq`, `reads_2.fq` - FASTA files of the reads and their mates that mapped to the reference gene
* `gene.reads_mapped.bam` - sorted indexed BAM file of reads mapped to the reference gene.

# Flag

During assembly, various things can happen. The possibilities are encoded into a flag (column 2 of the report). To get the meaning of a flag, for example 27, run:

    ariba flag 27

The output is:

    Meaning of flag 27
    [X] gene_assembled
    [X] gene_assembled_into_one_contig
    [ ] gene_region_assembled_twice
    [X] complete_orf
    [X] unique_contig
    [ ] scaffold_graph_bad
    [ ] assembly_fail
    [ ] variants_suggest_collapsed_repeat

Flag 27 is an ideal result - the gene was assembled into one unique contig with a complete open reading frame.
