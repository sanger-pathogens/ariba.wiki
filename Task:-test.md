# Task: test

This runs ARIBA on a small built-in test dataset.

Run it like this:

    ariba test out

It can be run in multithreaded mode using the threads option.
For example, to use 2 threads:

    ariba test --threads 2 out

It should run to completion with these files in the newly-created
output directory `out/`:

    assembled_genes.fa.gz    report.all.tsv
    assembled_seqs.fa.gz     report.tsv
    log.clusters.gz          version_info.txt

