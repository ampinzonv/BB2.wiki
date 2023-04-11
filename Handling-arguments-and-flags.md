A common practice in BASH scripting is to use OPTARGS or OPTARG for handling flags or key/value pairs in scripts.
BioBASH uses a wonderful library developed by [Tasos Papastylianou](https://tpapastylianou.com) called [process_optargs](https://git.sr.ht/~tpapastylianou/process_optargs/) that pretty much takes care of all the mess that is to define short/long flags and validate inputs using regular OPTARG or OPTARGS.
The way we use this library in BioBASH is straight forward from the examples provided by process_optargs, with one difference (please see below).


This is an example of use taken from [process_optargs main page](https://git.sr.ht/~tpapastylianou/process_optargs/): 

``` bash
source /path/to/process_optargs
source /path/to/error
source /path/to/warning
source /path/to/is_in

function myfunction () {    # The function whose options/args we want to process

 # Initialise the necessary variables that will be checked / populated by process_optargs
   local -A OPTIONS=()
   local -a ARGS=()
   local -a VALID_FLAG_OPTIONS=( -h/--help -v --version )    # note -v and --version represent separate flags here! (e.g. '-v' could be for 'verbose')
   local -a VALID_KEYVAL_OPTIONS=( -r/--repetitions )
   local COMMAND_NAME="myfunction"

 # Perform the processing to populate the OPTIONS and ARGS arrays.
   process_optargs "$@" || exit 1

 # Validate parsed options and arguments
   if is_in '-h' "${!OPTIONS[@]}" || is_in '--help' "${!OPTIONS[@]}"
   then display_help
   fi

   if   is_in '-r'            "${!OPTIONS[@]}"; then REPS="${OPTIONS[-r]}"
   elif is_in '--repetitions' "${!OPTIONS[@]}"; then REPS="${OPTIONS[--repetitions]}"
   fi

   if   test "${#ARGS[@]}" -lt 1
   then error "myfunction requires at least one non-option arguments"
        exit 1
   fi

   # ...etc
}

# Now you can call your function with options / input arguments, e.g.:
myfunction "hello" --repetitions 5

```

As you can see process_optargs calls the following scripts in order to function:

``` bash

source /path/to/process_optargs
source /path/to/error
source /path/to/warning
source /path/to/is_in
```

The implementation of BioBASH is different in that these four scripts were put in just one script: **process_optargs** so that is the only file that needs to be included in a script/function. 

Thus a BioBASH script will look like this:

``` bash
source $BIOBASH_LIB/process_optargs.sh;


    local -A OPTIONS=()
    local -a ARGS=()
    local -a VALID_FLAG_OPTIONS=( -h/--header -s/--sequence -d/--id )
    local -a VALID_KEYVAL_OPTIONS=( -i/--input )
    local COMMAND_NAME="BBSeq::get_fasta_components"

    # Perform the processing to populate the OPTIONS and ARGS arrays.
    process_optargs "$@" || exit 1

    #----------------------------------------------------------------
    # WE NEED A FILE/STREAM TO CONTINUE
    #----------------------------------------------------------------
    pipe=$(io::is_pipe)

    # "1" means __IT IS NOT__ a pipe.
    if [ "${pipe}" -eq 1 ]; then

        if   is_in '-i'      "${!OPTIONS[@]}"; then file="${OPTIONS[-i]}"
        elif is_in '--input' "${!OPTIONS[@]}"; then file="${OPTIONS[--input]}"
        else
            feedback::sayfrom "BBSeq::get_fasta_components: Input file required." "error"
            echo
            exit  1
        fi
    else
        #$pipe == 0
        file=$(io::get_data_stream)
        
    fi
```