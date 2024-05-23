

![](https://github.com/ampinzonv/BB2/blob/main/web/bb_small.png)

BioBASH is a layer of code on top of several bioinformatics tools. Most of this tools have been developed by third parties, some others are developed by us. The image above depicts the general architecture of BB.
From bottom to top, we have the Operating System, which in theory could be any UNIX-like OS, that supports BASH, but in reality this is not a straight forward equation and not all UNIX-Like OS even under the exact version of BASH behave the same and this is why since v0.2.1 we only support POSIX Linux versions (which are pretty much the vast majority of Linux "flavors") and stopped supporting OSX.

## TPT Layer
In blue we have the TPT layer (Third PArty Tools Layer), which consists on pre-packaged versions of Seqkit, BBMAP etc. that come with the standard installation of BioBASH and that are used by the BB library for the implementation of its functions. Actually the user do not have to worry about installing these tools or being familiar with their function, this is precisely what BB takes care of. More over the final user not even notice these tools exist in the BB installation, because he/she always interacts with the Applications layer. (yellow in the image).

## BB Library Layer/API 
The BioBASH library is pretty much the "core" of BioBASH. This layer consists on all the code we have generated to interface the TPT layer, as well as the code we created from scratch to implement some functionality not found anywhere else (meaning in any of the tools in the TPT layer). 
Basically in this layer we have 10 modules (sections or "Files"), that hold the functions necessary for BB to operate. For instance in this layer we have the "File" **module** (which physically is a file that can be found in this route: "BB repository"/lib/Bio/BBfile.sh). 
This File holds several functions created by us for file manipulation, such as _file_is_fasta_, _file_is_fastq_ or _get_assembly_consensus_.
Please note that this functions are intended to be incorporated into "functional" scripts that implement the function(s) and therefore make them usable (as we do in the BB applications layer). This is why this layer is also considered BioBASH's API.

It is worth noticing that the BB Library is supported by some other libraries that conform the layer called TPL (Third Party Libraries).

## TPL layer
Although the core of BioBASH development is located in the BB Library/API layer, it depends on some external libraries that support its functioning. These are: Process_optargs, SHML and bash-utility.

### bb_utility
This library is a stripped "fork" from [Bash Utility](https://github.com/labbots/bash-utility) that has been updated here and there to better reflect BioBash specific needs. All credits for this library is granted to [Labbots](https://github.com/labbots) though.

### SHML
[SHML](https://github.com/odb/shml)is a library we use in BB mainly for formatting the outputs. It provides a easy way to deal with coloring and text style among other things. Somehow it can be considered as a "CSS" for BASH.

### Process Optargs
[Process Optargs](https://sr.ht/~tpapastylianou/process_optargs/) handles all the necessary tasks related to command line options, such as validating types, evaluating if certain variable requires an option and so on. 

## BB Application Layer
This layer comprises all the "executables"/scripts that operate real tasks in the "real" world. When performing an BB installation, this scripts are installed in the final user system and are the scripts, that based in all the other layers, are finally usable and perform tasks over the user data.

