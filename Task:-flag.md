# Task: flag

This taskreports the meaning of a flag.

During assembly, various things can happen. The possibilities are encoded
into a flag (column 3 of the report). To get the meaning of a flag,
for example 27, run:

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
    [ ] hit_both_strands
    [ ] has_nonsynonymous_variants

Flag 27 is an ideal result - the gene was assembled into one unique contig with a complete open reading frame.
