# Task: summary

This summarises the results from one or more runs of ARIBA.

The usage is

    ariba summary out in.report.1.tsv in.report.2.tsv ...

where `in.report.1.tsv`, `in.report.2.tsv ...` is a list of report
files made by separate runs of ARIBA.

It makes three output files:

* `out.csv`. This is a csv file that can be viewed in your favourite
spreadsheet program.

* `out.phandango.{csv,tre}`. These are two files that allow you
to view the results in
[Phandango](http://jameshadfield.github.io/phandango/).
They can be drag-and-dropped straight into Phandango. Note that ARIBA
makes a rough tree, using the contents of the CSV file. You may
wish to provide your own tree file to Phandango.


By default, the output is minimal. It contains one column per
cluster and one row per sample,
with a "yes" or "no" as to whether or not each
sample has a match (as described below) to that cluster.
You can exactly control what is
output, or use the option `--preset` to use one of several preset
combinations. In order of increasing number of columns, the values
that can be used with `--preset` are: minimal, cluster_small,
cluster_all, cluster_var_groups, cluster_known_vars, all, all_no_filter.


Continue reading for an explanation of all the columns that can be reported.


## Tuning the output

### Cluster columns

There can be up to six columns output per cluster:

1. **assembled**: this is one of "no", "fragmented", "yes", "yes_nonunique",
   depending on the [[flag|Task:-flag]]. It is determined as follows:

   * If either flag bits `assembly_fail` or `ref_seq_choose_fail` are
   true, or if `assembled` is not true, then it is set to "no".

   * Otherwise, if `assembled_into_one_contig` is true, and also
     it is a non-coding sequence or `complete_gene` is true, then it
     is set to "yes" or "yes_nonunique", depending on more flags.

     "yes" is used if `unique_contig` is true, and these are false:
     `variants_suggest_collapsed_repeat`, `hit_both_strands`,
     `region_assembled_twice`. Otherwise, "yes_nonunique" is used.

   * If none of the above is satisfied, then it is called "fragmented".
     
2. **match:** this is either "yes" or "no". It is set to "yes"
   if the assembled column is "yes" or "yes_nonunique", and in the
   case of a variants-only gene it must also have a known variant.
   Otherwise it is set to "no".


3. **ref_seq:** this is set to the name of the closest reference
   sequence for each sample. Set to "NA" if assembled is "no".

4. **pct_id:** this is the percent identity of the contig that
   has the largest value in the `ref_base_assembled` column
   of the report. Set to "NA" if assembled is "no".

5. **known_var:** "yes" or "no" depending on whether or not the
   sample has a known variant. Set to "NA" if assembled is "no".


6. **novel_var:** "yes" or "no" depending on whether or not the
   sample has a novel variant (ie not specified in the original
   metadata). Set to "NA" if assembled is "no".


Which of the six columns are output is controlled
using the option `--cluster_cols`. Provide a comma-separated list
of the names that you want in the output. For example:

    --cluster_cols assembled,match,known_var

would report the three columns assembled, match and known_var.


### Variant columns

There are four types of variant columns that can be reported.
Whether or not they are shown is controlled using the option
`--var_cols`, in a similar way to `--cluster_cols`. Provide
a comma-separated list of any of the following four values:

1. **groups:** if some of variants were assigned to groups
   when prepareref was run, then this option will output
   one column per variant group.


2. **grouped:** show each variant that was assigned to a group.

3. **ungrouped:** show each known (ie present in the input metadata)
   variants that was not assigned to a group.

4. **novel:** show each variant that does not match any known
   variant.


For example:

    --var_cols groups,ungrouped

would report the variant groups, plus the individual known variants
that were not assigned to groups.


### Column and row filtering

By default, any row or column that only contains "no" or "NA" is
removed. This filtering can be changed using the options
`--col_filter n` and `--row_filter n`.


## Presets

Preset combinations of the columns to output are available using
the `--preset` option. The default is `--preset minimal`.
Using `--preset` will override the options
`--cluster_cols`, `--var_cols`, `--col_filter`, and `--row_filter`.


The cluster columns are set follows depending on the preset:


| Preset               | Value of `--cluster_cols`                              |
|----------------------|--------------------------------------------------------|
| `minimal`            | `match`                                                |
| `cluster_small`      | `assembled,match,ref_seq,known_var`                  |
| `cluster_all`        | `assembled,match,ref_seq,pct_id,known_var,novel_var` |
| `cluster_var_groups` | `assembled,match,ref_seq,pct_id,known_var,novel_var` |
| `cluster_known_vars` | `assembled,match,ref_seq,pct_id,known_var,novel_var` |
| `all`                | `assembled,match,ref_seq,pct_id,known_var,novel_var` |
| `all_no_filter`      | `assembled,match,ref_seq,pct_id,known_var,novel_var` |


The variant columns are set as follows depending on the preset:

| Preset               | Value of `--var_cols`                                  |
|----------------------|--------------------------------------------------------|
| `minimal`            | None                                                   |
| `cluster_small`      | None                                                   |
| `cluster_all`        | None                                                   |
| `cluster_var_groups` | `groups`                                               |
| `cluster_known_vars` | `groups,grouped,ungrouped`                             |
| `all`                | `groups,grouped,ungrouped,novel`                       |
| `all_no_filter`      | `groups,grouped,ungrouped,novel`                       |


and the row/column filtering options used are:

| Preset               | `row_filter` | `col_filter` |
|----------------------|--------------|--------------|
| `minimal`            |     `y`      |    `y`       |
| `cluster_small`      |     `y`      |    `y`       |
| `cluster_all`        |     `y`      |    `y`       |
| `cluster_var_groups` |     `y`      |    `y`       |
| `cluster_known_vars` |     `y`      |    `y`       |
| `all`                |     `y`      |    `y`       |
| `all_no_filter`      |     `n`      |    `n`       |
