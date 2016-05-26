# Task: reportfilter

ARIBA outputs all the information it found in the file `report.all.tsv`, when
using the task [[`run`|Task:-run]].
There is more information in this file than you will likely want to see.
The `reportfilter` task filters this file by removing lines that are
unlinkely to be of interest. For example, a cluster may have only a few
reads because of some spurious read mapping, which means the assembly
fails. Such a report line would be removed.

During `ariba run`, the file `report.all.tsv` has `reportfilter` run on it
using the default settings to make the file `report.tsv`. This is probably
what you want, however, you can filter it using different options if you
wish.

For example, to increase required the minimum percent identity between the
assembly and the reference gene to 95 instead of the default of 90, run

    ariba reportfilter --min_pc_id 95 report.all.tsv out.tsv

See

    ariba reportfilter --help

for all the options.
