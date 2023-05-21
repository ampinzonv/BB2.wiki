
# Pre-requisites for building documentation
The documentation in markdown format is created using [shdoc](https://github.com/reconquest/shdoc). 
The directory structure for publishing is created using [mkdocs](https://www.mkdocs.org/)

The following are the procedures used to install these pre-requisites.

## Installing shdoc
shdoc requires gawk to function. So make sure gawk is installed in your OS.
Then the following command should install shdoc in your system:

``` bash
git clone --recursive https://github.com/reconquest/shdoc
cd shdoc
sudo make install
```
## Installing mkdocs
``` bash
pip3 install mkdocs
```

# Creating documentation for BioBash
## Creating documentation site directory structure
This is something that usually is needed to be done just once, it is to create the directory
structure to hold the documentation.

We use [mkdocs](https://www.mkdocs.org/) to achieve this:
``` bash
mkdocs new builddocs
```
That creates the structure that contains a **mkdocs.yml** file and a **Doc** directory, where all
the markdown files, previously created go.
(We manually modified this mkdocs.yml. file to reflect BioBash documentation structure).

## Creating BioBash documentation in markdown format
Using shdoc:

``` bash
shdoc < BBfile.sh > BBfile.md
```
All *.md files created in this step are then moved to `builddocs/docs` directory.


## Build the documentation and a static site for publishing

The following command builds a static site (called "site" by default):

We use [mkdocs](https://www.mkdocs.org/) to achieve this:
``` bash
mkdocs build
```
That command takes all *.md files in `Docs` directory and creates the `site` directory that is the one
we finally publish online.


# This is an automatic process in BioBash

The `builddocs` directory in the repository contains a script called: `makedocs.sh` which take cares of all this steps.

