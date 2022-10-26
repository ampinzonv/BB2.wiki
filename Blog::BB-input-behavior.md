As mentioned in other blog entries, the ability of BB to be used in pipelines as any other UNIX utility is a MUST have feature.
Some progress have been made. Initially this beHAvior it's been tested in one script (bb_get_fasta_headers) and it works. 
The expected behavior is the following:

# Case uses
## Script is called without any argument:
The scripts shows the help correctly.

## Script is called with the "-i" argument alone:
`script -i`

In this case the script behaves as expected, since it outputs the error: Unknown parameter Option.


## Script is called with the "-i" argument plus a missing file:

`script -i missing_file.fasta`

In this case the script also behaves as expected since it displays the following error:

Unable to find file: missing_file.fasta


## Script is called with a "random" argument:
`script file.fasta`

In this case the scripts outputs: "Unable to find file: .", which is weird, because it should behave as if it were called without any argument. 
