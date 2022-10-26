One of the core functionalities in BB, is to handle inputs. I mean, an input for a script can come from a file or from a data stream.
In general I want BB scripts to have the abiity to be used in pipelines as it is common in Unix:

`
BB_SCRIPT1 | BB_SCRIPT2 | BB_SCRIPT3
`

In order to achieve that it is necessary that a script is able to discriminate if the input comes from a "stream" (like example above) or
from an argument such as:

`
BB_SCRIPT1 -i INPUT_FILE
`

Well, seems simple but I am having problems trying to figure out how to solve it. I think it is necessary to fully understand some things before.

## File descriptors in BASH

A "file descriptor" is like a way of saying the "source" of information from where data can come or can go.
When BASH starts, it opens three standard file descriptors (it is possible to open more though). These are:

1. STDIN (0)
1. STDOUT (1)
1. STDERR (2)

So, usually this file descriptors point to a file, BUT when BASH is started all three file descriptors **point to the terminal**, that is key.

This means that everything you write is read from terminal (STDIN) and both outputs (STDOUT and STDERR) go to the terminal too.
This is why one redirects the output from the terminal to a file like this:

`
COMMAND > file
`

Which is the same as:

`COMMAND 1> file`

If the idea is to redirect the STDERR:

`COMMAND 2> file`

In some (weird) cases one can redirect both STDOUT and STDERR to the same file:

`COMMAND &> file`

Sending STDOUT to hell:

`COMMAND > /dev/null`

## Redirecting STDIN
As we saw one can re-direct STDOUT or STDERR using the ">". Some times it is also handy to re-direct the STDIN, this is done 
with the "|" (pipe) sign. So if I write:

`COMMAND1 | COMMAND2`

What I am doing is re-directing the output of COMMAND to STDIN which is the shell, so COMMAND2 will use the terminal as input.
This is basically the characteristic of BASH I want to use so BB scripts can be used in pipelines!
Finally after weeks of struggling a good soul in Stackoverflow gave me a partial solution to [my problem](https://stackoverflow.com/questions/72749953/stop-reading-from-stdout-if-stream-is-empty-in-bash).

Basically this was the solution:

<pre>
1 if [[ $# -eq 0 && -t 0 ]]; then
2    echo "I am the help:  I just print what you say."
3 else
4    stream=$(cat -- "$@")
5 fi
</pre>

Although pretty simple, there are some concepts needed to fully understand it.

## Interactive shells
An interactive shell is a shell which accepts data from the user, reads startup files on activation. For example a .bashrc file can be considered as an interactive shell. Most scripts does, those that don't are for example startup scripts and general scripts that run by their own without any need of input or feedback from the user.

"_Non-interactive scripts can run in the background, but interactive ones hang, waiting for input that never comes_". There are several "workarounds" to make a shell behave as an interactive one without user intervention. For example using the "read" command inside the script: `read variable <file`. So it is a good idea to check if we are running an interactive shell before anything, although not sure if strictly necessary. 

This example clarifies things a little bit. The following code checks if STDIN is connected to the terminal (true).


    if [ -t 0 ]; then
    	echo "-t 0 == true"
    else
    	echo "-t 0 == false"	
    fi

 So these are the different results that come out from that example:

    1)    [andres:~]$  ./myscript2.sh 
           -t 0 == true
    2)    [andres:~]$  ./myscript2.sh myfile.txt 
          -t 0 == true
    3)    [andres:~]$  cat myfile.txt | ./myscript2.sh 
          -t 0 == false
    4)    [andres:~]$  ./myscript2.sh < myfile.txt
          -t 0 == false



Commands 1 and 2 show that by default, even when using positional parameters, the terminal is the STDIN also (as if it were expecting 
input from usr or something similar). Examples 3 and 4 show that it switches and now the STDIN is not the terminal but the STDOUT.

With this in mind, the following piece of code makes perfect sense. We are going to echo a message because none input has been
send to the script, wether as positional parameter or from the terminal itself.

<pre>
if [[ $# -eq 0 && -t 0 ]]; then
    echo "No stream or positional argument"
    exit 1
fi
</pre>
("$#", checks for the number of arguments that come with the command) 
At this point we know that nothing is coming from the terminal. But...

### What if something comes from the terminal?
In the cases where in fact there is something coming, wether via `COMMAND ARGUMENT` or `COMMAND1 | COMMAND2`. First it is necessary
to check wether the input is coming from an argument or from a pipe.

The following piece of code captures the inputed data into the "data" variable, wether it comes from a positional argument or a
stream of data in a pipe.

<pre>
#!/usr/local/bin/bash
if [[ $# -eq 0 && -t 0 ]]; then

        echo "-t 0 == true"

else
        echo "-t 0 == false"
        data=$(cat -- "$@")
        echo $data

fi
</pre>

This is the output:

<pre>
[andres:~]$  ./stream a.fasta
-t 0 == false
>28103_S1_L001 MN908947.3 NNNAAAGGTTTATACCTTCCCAGGTAACAAACCAACCAACTTTCGATCTCTTGTAGATCT
[andres:~]$  cat a.fasta | ./stream 
-t 0 == false
>28103_S1_L001 MN908947.3 NNNAAAGGTTTATACCTTCCCAGGTAACAAACCAACCAACTTTCGATCTCTTGTAGATCT
[andres:~]$ </pre>

The "data" variable is supposed to capture wether what comes from STDIN or as argument.
[According to Bash Hackers wiki](https://wiki.bash-hackers.org/commands/builtin/set), The "--" behavior is: "_If no arguments follow, the positional parameters are unset. With arguments, the positional parameters are set, even if the strings begin with a - (dash) like an option._"

The @ sign is a [special parameter](https://wiki.bash-hackers.org/syntax/shellvars#special_parameters_and_shell_variables) used by BASH to capture all the positional parameters sent to the script. When doubled quoted it takes each of those parameters and display them as separate strings, otherwise all parameters will come packed in one string separated by a Field Separator (such as space).
As we can see in both cases (positional parameters or stream) it captures the content (although no formatted, sequences above are FASTA sequences and we are missing
the line breaks).

## A Major decision here
At this point I have to make a major decision. Should I use the data as it comes in the variable (formatted first?) or should I write
 the contents of $data" into a file?

In the context of bioinformatics I think the most common task is to work over files not streams of data, in that sense it makes sense to write data to a file. But what happens in those cases where the script expects a stream of data or those cases where one captures a file and then "cat it" to work over the data? As I see it the changes can be 50/50? More over, if I want to create a general function so all scripts
can deal with this issue I think is better to create one function that evaluates the input and returns a path to a file. In the case it comes from an argument the user provided path, otherwise if comes from stream a recently created tmp file.


From this point on, I think I am able to create a general function that evaluates where the input is coming from. Which leads me to rethink
[which should be the behavior of BB scripts in general in terms of its input](https://github.com/ampinzonv/biobash2/wiki/Blog::BB-input-behavior).







## References
* [All about redirections](https://catonmat.net/bash-one-liners-explained-part-three#:~:text=When%20bash%20starts%20it%20opens,them%20and%20read%20from%20them.)
* [BASH redirection fun](https://copyconstruct.medium.com/bash-redirection-fun-with-descriptors-e799ec5a3c16)
* [Bash Hackers redirecion](https://wiki.bash-hackers.org/howto/redirection_tutorial)
* [Interactive and non-interactive shells](https://tldp.org/LDP/abs/html/intandnonint.html)