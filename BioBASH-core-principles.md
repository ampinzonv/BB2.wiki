One of the main aims of BioBASH development is to provide a consistent interface for all scripts/functions making BioBASH very easy to work with, so apart from the use of [Reserved Flags](https://github.com/ampinzonv/BB2/wiki/Reserved-flags)  for all interfaces, the following are some "core" principles that should be taken into account when developing a BioBASH function/script.

##  Self-contained
BioBASH is not intended to re-invent the wheel or to "compete" with well stablished bioinformatics libraries such as BioPython, BioPerl or BioJava. Just the opposite, the whole idea of BioBASH is to make use of already well stablished computational biology software/libraries and provide a standard interface for all of them. 

Although we think this is a cool approach this can derive in a bigger problem with software dependencies. Since, literally, the whole computational biology software could be in our hands, this could bring a HUGE problem with BioBASH dependencies and the end user could face **a hell of "required software (dependency)" to run BioBASH**.

So this is perhaps one of the most important core principle of BioBASH development: **_NOT EXTRA SOFTWARE SHOULD BE REQUIRED TO RUN BIOBASH_**, and this means the following:  _**All external tools and software used by BioBASH must come pre-packaged with the BioBASH installation itself** and not extra requirement has to be asked to final user_. 

This principle, for instance,  led us to avoid the use of EMBOSS as part of BioBASH although we really, really ...really wanted to. In that regard, we had to take advantage of other tools (such as Seqkit) to achieve some of the functionality provided by EMBOSS.

### Just "core" UNIX tools required
Nevertheless a "zero" dependency policy is sometimes hard to achieve, and that is why BioBASH have some pre-requisites that one expect are already fulfilled by any [POSIX compliant OS](https://en.wikipedia.org/wiki/POSIX#POSIX-oriented_operating_systems) that provides a ( very important) BASH binary, plus (at least) the following:

* [GNU coreutils](https://www.gnu.org/software/coreutils/).
* [Grep](https://www.gnu.org/software/grep/)
* [AWK](https://www.gnu.org/software/gawk/)
* [bc](https://www.gnu.org/software/bc/)
* [sed](https://www.gnu.org/software/sed/)
* [gzip](https://www.gnu.org/software/gzip/)

In general all utilities defined by [The Single UNIX Specification](https://en.wikipedia.org/wiki/Single_UNIX_Specification), specifically the [XCU part](https://pubs.opengroup.org/onlinepubs/009695399/utilities/contents.html).

## Naming
Is there anything more obscure that a function/script called: "seq" or "convert" or "fuzz"?
The computational biology world of software is full of those examples.  BioBASH avoids that situation assuring that any script/function  has a meaningful naming, not matter how long the name is, once it fully describes what the function/script does. That is why in BioBASH the naming is so important and usually long, we will always prefer names like: `get_info_from_fasta_sequence` than `get_info` or `extract_subset_from_list` than `get_list`. Moreover we encourage developers to use more meaningful verbs apart from "get", like "substract", "extract" or "display".

But naming goes beyond that. The whole idea is that naming should be also "task oriented" not "tool oriented". A common example is the use of BLAST (NCBI-BLAST actually) to perform local sequence alignment. Although naming a function like `blast_two_Sequences`  is tempting, BioBASH prefers to make reference to the task not the tool. So our naming in this case should be something like: `find_shared_sequence_regions` or `do_local_alignment`.

## Linux/OSX enabled
All BioBASH functions/scripts (should)work on any standard [POSIX compliant OS](https://en.wikipedia.org/wiki/POSIX#POSIX-oriented_operating_systems). So in this regard BioBASH is always tested on (Ubuntu) Linux and (Monterrey, Catalina) OSX. We are aware that these two OSes do not represent the huge UNIX-like diversity of OSes, but in a small team like ours this is the best we can do for now. 

I am always curious if "does BioBASH would run in [Microsoft Windows Linux Subsystem](https://learn.microsoft.com/en-us/windows/wsl/install)"? That is a cool thing to check out.


##  Automatic processing of multiple/single FASTA file. 
If a script is able to process a single FASTA file it  also is able to process a multiple FASTA file without explicitly
defining so. In other words, a user should be able to input/stream a multiple or single fasta file and obtain results accordingly.

##  Receive data from STDIN
All functions/scripts in BioBASH support data entry from a file or STDIN (as in Unix Pipes), this will allow any function/script
to be used in isolation or as part of a pipe. Please check [how BioBASH handles arguments and flags for more information](https://github.com/ampinzonv/BB2/wiki/Handling-arguments-and-flags).

##  Output to STDOUT or a File
By default all BioBASH functions/scripts  output to STDOUT (the screen actually). But always the -o/--output option, [as defined in Reserved Flags](https://github.com/ampinzonv/BB2/wiki/Reserved-flags), should be able for outputting to a user defined destination.






