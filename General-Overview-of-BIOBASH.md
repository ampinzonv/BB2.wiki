

![](https://github.com/ampinzonv/BB2/blob/main/web/bb_small.png)

BioBASH is a layer of code on top of several bioinformatics tools. Most of this tools have benn developed by third parties, some others are developed by us. The image above depicts the general architecture of BB.
From bottom to top, we have the Operating System, which in theory could be any UNIX-like OS, that supports BASH, but in reality this is not a straight forward equation and not all UNIX-Like OS even under the exact version of BASH behave the same and this is why since v0.2.1 we only support POSIX Linux versions (which are pretty much the vast majority of Linux "flavors") and stopped supporting OSX.

## TPT Layer
In blue we have the TPT layer (Third PArty Tools Layer), which consists on pre-packaged versions of Seqkit, BBMAP etc. that come with the standard installation of BioBASH and that are used by the BB library in the implementation of its functions. Actually the user do not have to worry about installing these tools 


## bb_utility
This library is a stripped "fork" from [Bash Utility](https://github.com/labbots/bash-utility) that has been updated here and there to better reflect BioBash specific needs. All credits for this library is granted to [Labbots](https://github.com/labbots) though.

## Bio
This is THE BioBash library itself. It contains the following modules to handle diferent aspects of Bioinformatics workflow:
1. Align
2. Annotation
3. Data Bases
4. File managenment
5. Graphics
6. Indexing
7. Sequence manipulation
8. Variants handling
9. Lists management
10. Format

## Exec
Are a set of BioBash-based functional routines to be used right away when installing BioBash. 
