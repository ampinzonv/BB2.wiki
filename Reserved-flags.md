In order to keep consistency through all BioBASH functions and calls, the following flags are "reserved" and shall not be used in other context or with other meaning. So ALWAYS the following flags, will describe the same in all scripts:

* **-i/--input**: The main input to run the script or call a function. This can be a path to a file or a directory.
* **-o/--output**: By default BioBASH output is STDOUT. But this flag will always be used in case a output has to be set (as in the case of multiple_fasta_to_single function) or in the case the user desires to re direct STDOUT to a file (which could also be achieved using ">").
* **-j/--jobs**: Used to describe the number of CPU cores to use.