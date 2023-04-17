In order to keep consistency through all BioBASH functions and calls, the following flags are "reserved" and shall not be used in other context or with other meaning. So ALWAYS the following flags, will describe the same in all scripts:

* `-i/--input`: The main input to run the script or call a function. This can be a path to a file or a directory.
* `-o/--output`: By default BioBASH always outputs to STDOUT. This flag can be used in extreme cases where an output has to be set (as in the case of multiple_fasta_to_single function), **in any other case** user should use standard re-direction  "`> [filename]`" for saving data to a file.
* `-j/--jobs`: Used to describe the number of CPU cores to use, **by default BioBASH uses 1 core**. Our first attempt was to use a fraction of total cores in the system (something like: `1/3(total number of cores)`, nevertheless this approach was dismissed, since in huge infrastructures this could cause more harm than benefit, because we could be trying to split a small process in several processes and make things slower (this has not been tested throughly. Needs to be done).  One could make a bet and set the default number of cores to "2", because there is a low, low probability that someone is trying to run BioBASH in a single-core processor CPU (such as the Celeron G470 or an Intel Atom), but no one knows.

So **the advice is always adjust this setting according to your real needs** using `-j/--jobs`.


## What happens when data comes from a pipe (STDIN)?
Since BioBASH is very strict on defining the `-i/--input` on any script, it is fair to ask what happens if the input comes from the STDIN and not from a file.  A typical case could be:

`cat sequence.fastq | fastq_to_fasta`

In this case there is a input, but the `-i/--input` flag makes not sense. So, all scripts/functions in BioBASH shall be prepared to handle this. 
The solution is to use the `io::is_pipe` function from the bb_utility library to evaluate if we are receiving a file or a data stream from a pipe and act accordingly.  
This has to be done just right after the common:  `process_optargs "$@" || exit 1` line in BioBASH functions and scripts used to capture passed arguments. If it is pipe we can handle the (also common) piece of code:

``` bash
if   is_in '-i'      "${!OPTIONS[@]}"; then file="${OPTIONS[-i]}"
elif is_in '--input' "${!OPTIONS[@]}"; then file="${OPTIONS[--input]}"
    else
        feedback::sayfrom "$COMMAND_NAME: Input file required." "error"
        exit  1
fi
```

This could be a possible way of handling the situation:

``` bash

process_optargs "$@" || exit 1

pipe=$(io::is_pipe)

# io::is_pipe returns 0 if it is a pipe and 1 if it is not, meaning that we will
# require a file for further processing.
if [ $pipe -eq 1 ]; then

    if   is_in '-i'      "${!OPTIONS[@]}"; then file="${OPTIONS[-i]}"
    elif is_in '--input' "${!OPTIONS[@]}"; then file="${OPTIONS[--input]}"
    else
        feedback::sayfrom "$COMMAND_NAME: Input file required." "error"
        exit  1
    fi
else
  # Data stream has to be captured. Note taht the $file variabe in this case holds a data stream and
  # not afile. We keep the same name for further consistency in the script.

  file=$(io::get_data_stream)

fi

```