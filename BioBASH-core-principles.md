One of the main aims of BioBASH development is to have a consistent interface for all scripts/functions, so apart from the use of [Reserved Flags](https://github.com/ampinzonv/BB2/wiki/Reserved-flags)  for all interfaces, the following are some "core" principles that should be taken into account when developing a BioBASH function/script.

##  Automatic processing of multiple/single FASTA file. 
If a script is able to process a single FASTA file it should also be able to process a multiple FASTA file without explicitly
defining so. In other words, a user should be able to input/stream a multiple or single fasta file and obtain results accordingly.

##  Receive data from STDIN
All functions/scripts in BioBASH should support data entry from a file or STDIn (as in Unix Pipes), this will allow any function/script
to be used in isolation or as part of a pipe.

##  Output to STDOUT or a File
By default all BioBASH functions/scripts should output to STDOUT (the screen actually). But always the -o/--output option, [as defined in Reserved Flags](https://github.com/ampinzonv/BB2/wiki/Reserved-flags), should be able for outputting to a user defined destination.

