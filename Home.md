![](https://github.com/ampinzonv/BB2/blob/main/web/biobash_logo.png?raw=true) 

# Official repository of the BioBash (BB) project.

## About BioBash
This project is aimed to develope a Bioinformatics library for common tasks in the field of Computational Biology (mainly Bioinformatics) using the BASH language.
It is leaded by [Andrés M. Pinzón](https://www.researchgate.net/profile/Andres-Pinzon-13/research) , full time professor at [Bioinformatics and Systems Biology Laboratory](https://gibbslab.github.io/) , [Institute for Genetics](https://genetica.unal.edu.co/)  - [National University of Colombia](http://unal.edu.co/)  in south America. 

## Why BioBash?
Basically [this library has been around for several years in our laboratory](https://github.com/gibbslab/biobash), as a bunch of routines programmed for common bioinformatics tasks such as dealing with FASTA headers and FQ files, as well as with manipulation of lists of genes etc.

After years of using this BioBash two things became clear. **First** it was really, really useful and **second**, I found myself re-inventing the wheel  (in BASH!).
Since there are hundreds of useful and optimized bioinformatics tools, why create something like BioBash? Well there are two answers: **First**, not everything has been already done in Bioinformatics, and there is room for a couple of things. **Second**, I found myself , students and  colleagues adapting to the way different tools manipulate files or how different tools manage and define inputs and outputs, so there was a learning curve in every single tool.

## A matter of consistency and efficiency
So one of the main aims of BioBash is to have a consistent interface for common analysis in the field, without re-inventing the wheel (it is re-using as much code as possible and interfacing already existent tools) and in a common ambient for Computational Biologists (e.i. BASH). 
In this regard, on one hand BioBash is a wrapper for several pre-existent bioinformatics tools, such as clustalw, seqtk, BWA, Bowtie, NCBI-BLAST etc, with a consistent interface for all of them. On the other hand it also provides brand new routines for file manipulation and other Bioinformatics-related tasks common in the field (such as dealing with lists), and for that regard uses core utils that should come with any UNIX-Like installation (please refer to [BioBASH core principles for detailed information](https://github.com/ampinzonv/BB2/wiki/BioBASH-core-principles)).

For example, if you have a list of genes in a text file and you want to know how many of these are unique genes, and how many are over-represented in the list, one way is to use common core BASH commands such as sort and unique, to obtain that information, OR use BioBASH and forget about all the command line options needed for each program.

Another example, if you have two multiple  FASTA files, and you want to BLAST one to each other and see how they match (and perhaps plot the results), you can use NCBI-BLAST's formatdb command, create the database, and then use blastp or blastn (or any other variant), perform the alignment (with all the options necessary) and obtain your results. OR you can use BioBash and go for a cup of coffee, and let BioBash deal with routes, temporary files, re-naming, threading, plotting  etc.

So I believe BioBash can make you more efficient through a consistent interface for several computational biology tools. For this all commands in BioBash behave, respond and output  in a similar way, no matter what is happening behind scenes (please refer to [BioBASH core principles for detailed information](https://github.com/ampinzonv/BB2/wiki/BioBASH-core-principles)).

### BioBASH for developers and end-users
In practice BioBASH is first intended to be used for end users (researchers, students) as a way to speed up analysis by reducing the learning curve of BASH and the huge diversity of computational biology tools, providing the following:

1. A consistent command line interface (CLI).
2. A super simple installation procedure.
3. Ready to use BioBASH programs targeted for common Bioinformatics tasks.
5. A detailed documentation.
6. A support for most common UNIX-Like operating Systems (including OSX).

On the other hand, BioBASH can also be seen as a Computational Biology library (somehow "similar" to BioPython or BioPERL) that provides modules of functions that can be used for the development of new BioBASH programs (scripts).  Actually this library was first developed as a way to provide the end-user BioBASH programs (for more information refer to [BioBASH official documentation](https://github.com/ampinzonv/BB2/wiki)). 
 
### New kid on the block 
Although BioBASH is perhaps the most complete Bash library for Bioinformatics, this is not really a new idea in the community, several other projects under the same name has been started (and abandoned) with the same name, and some of the ideas and even part of the code of these projects was used in the [first version of this library](https://github.com/gibbslab/biobash) that we developed about 3 years ago. Nevertheless, to our knowledge amongst all those biobash projects,  the only worth mentioning is [Simon Frost's](https://github.com/sdwfrost/biobash) Biobash, really nice scripts although it was poorly documented, not structured as a useful library but more like a group of independent scripts, and was abandoned at least 5 years ago.

Nevertheless, since the whole idea of BioBASH as a pure Bash scripts for Bioinformatics was switched to a BASH interface for several bioinformatics tools published as functions or as a set of scripts for solving several bioinformatics tools, it is hard to find pieces of code from other projects hereby and if so, clarifications are made in documentation for each BB function and/or script that uses them.

## Quick notes about BioBash development
BB is supported for  other third party libraries  and coding standards worth mentioning.

### Third party libraries
A library call [SHML](https://odb.github.io/shml/) (Shell Markup Language) is used for "stylizing" shell output. All coloring, font sizes, icons, emojis etc., used in our scripts are possible thanks to SHML.

Another library used behind the scenes by BB is [Bash-Utility](https://github.com/labbots/bash-utility), which provides a series of functions and helpers for Bash programming that saves you much time and effort.

[Process_optargs](https://sr.ht/~tpapastylianou/process_optargs/) is also used through all BioBASH for managing function flags and key/values.
  


### Coding standards
A key component on any coding  project is to follow a good coding standard and do your best to implement good programming practices into your code. This makes code more accesible to anyone willing to contribute, makes debug easier (bugs are less common) and also helps to speed up the generation of documentation.

The standards followed by BB are the [Shell Style Guide](https://google.github.io/styleguide/shellguide.html)  suggested by the [Google Style Guides](https://google.github.io/styleguide/) community, as well as the ones suggested by [Jeff Lindsay at Progrium](https://github.com/progrium/bashstyle). I think these are must follow rules for everyone programming in BASH.

Code documentation is automatically generated with another amazing library called [shdoc](https://github.com/reconquest/shdoc).

### Side note
In case this can be interesting to anyone, this project has been developed both under OSX and Linux machines (depending if I am at home or at work) using VSCode as code editor, supported by the Bash IDE, Bats, indent-rainbow, shell-format and ShellCheck extensions for VSCode. Nice ones!.

## Cool stuff helped BioBash development
Several sources were used while developing BioBash (apart from the Third Party libraries above). Some of these are:

* [Pure Bash Bible](https://github.com/dylanaraps/pure-bash-bible).
* [Bioinformatics Oneliners](https://github.com/stephenturner/oneliners).
