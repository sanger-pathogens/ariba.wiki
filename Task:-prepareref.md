# Task: prepareref

This prepares reference data for use with the task `run`.
The input can be either provided by the user, or downloaded
using the task [[`getref`|Task:-getref]].

## Using downloaded data

Assuming `ariba getref` was run with the output files prefix
`getref.out`, then run `prepareref` like this:

    ariba prepareref --ref_prefix getref.out prepareref.out

to make a new directory called `prepareref.out`, which can be 
used as input to the task [[`run`|Task:-run]].



## User-provided data

To do: add description of file formats.
