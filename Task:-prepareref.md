# Task: prepareref

This prepares reference data for use with the task `run`.
The input can be either provided by the user, or downloaded
using the task [[`getref`|Task:-getref]].

`prepareref` will do the following:

1. Sanity check the input fasta file(s) and (if present) metadata
file. Inconsistent/bad data will be removed and reported
in log files.

2. Run cd-hit on the sequences that pass stage 1.

3. Run bowtie2-build on the cluster representatives from cd-hit.

The output directory it makes is then used as input to
the task `run`.


## Using downloaded data

Assuming `ariba getref` was run with the output files prefix
`getref_out`, then run `prepareref` like this:

    ariba prepareref -f getref_out.fa -m getref_out.tsv prepareref.out

to make a new directory called `prepareref.out`, which can be 
used as input to the task [[`run`|Task:-run]].



## User-provided data

The usage is:

    ariba prepareref --presabs file.fa --varonly file2.fa \
       --noncoding file3.fa  --metadata metadata.tsv out_dir

where the meaning of the input files is described below.


### Reference sequences

There are three types of reference sequences that can be used,
provided in three separate FASTA files. At least one must be
provided.

1. Presence/absence genes, using the option `--presabs`.
ARIBA will look for these genes in the
input reads and report any that it finds.

2. Variants only genes, using the option `--varonly`.
These should have variant details specified
in the metadata file (see below). ARIBA reports whenever it finds
the given variants in these genes. If you supply a variants only
gene, but no variant, then the gene will be removed during
sanity checks.

3. Non-coding sequences, using the option `--noncoding`.
These are arbitrary sequences that
do not have to be coding. Any gene-related analysis is skipped
for these sequences (eg looking for non-synonymous amino acid changes).

At least one of these files must be supplied so
that `preparef` is given at least one sequence to work with.

The sequence names must be unique across all three files (or however many
files are used).


### Metadata

There is an optional metadata file. This must be tab-delimited and
consists of five columns:

1. Sequence name. This must match the name used in the FASTA file.

2. Variant type. Must be one of "p" for protein, "n" for
nucleotide, or "." if this line is not describing a variant.
Currently only SNPs are supported. "p" should be used for
presence/absence genes and for variants-only genes. "n" should
be used for non-coding sequences.

3. Variant change, of the form \<wild type\>\<position\>\<variant type\>,
for example K10L.
Should be "." if column two is also ".". The reference sequence must
have either the wild type or variant type at the given position, otherwise
the variant will be removed during sanity checks.

4. Variants can be put into groups. This is the group name for this
variant. To not put it into a group, use ".". This can be useful when
summarising across several runs. Suppose there are two alleles for a gene,
both of which confer the same resistance if they have a particular SNP.
Putting those SNPs in the same group allows ARIBA to track them as
a group and simply report whether each sample has any variant from the group
at the summary stage.

5. Free text that can be used to describe the sequence and/or the
variant. Put a "." if you do not want to provide a description.

More than one line can be used for each reference sequence, for
when there are multiple variants or descriptions.

Here are some example lines:

* To just describe the sequence, but no variant:

    ```sequence1    .    .    .    this is a description of sequence1```

  ie columns 2, 3 and 4 just have dots.


* A nucleotide variant:

    ```sequence2    n    A42G   group1    description of variant```

  ie the wild type is an A at position 42 and we are interested
  if there is a G at that position. We have put the variant into
  a group called "group1".

* An amino acid variant

    ```sequence3   p    I10L  .    .```

  ie the wild type is an I at position 10 of the amino acid
  sequence. We are interested in when a mutation causes it
  to change to an L. In this example, no description and
  no group have been given.


## Reference sequence and cluster names

When the ARIBA pipeline is run, it must give each cluster a
name. It takes everything up to the first dot (.) of the
name of the representative sequence for that cluster, as
chosen by cd-hit. It then adds ".n", ".p", or ".v" for
non-coding, presence/absence and non-coding sequences.
For example, if the representative is
called "abc.123", and is a non-coding sequence,
then the cluster will be called "abc.n".
If this would lead to non-unique names, then .1, .2, .3
etc is appended to the cluster names.
