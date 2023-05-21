Creating the BB API documentation is a straight forward process. 
First, it is important to remember that the documentation in markdown format is created using [shdoc](https://github.com/reconquest/shdoc). 

## Installing shdoc
shdoc requires gawk to function. So make sure gawk is installed in your OS.
Then the following command should install shdoc in your system:

``` bash
git clone --recursive https://github.com/reconquest/shdoc
cd shdoc
sudo make install
```

## Creating BioBash documentation in markdown format
Main BioBash libraries are in the `biobashroot/lib/Bio` directory.
The script makedocs.sh is the... 