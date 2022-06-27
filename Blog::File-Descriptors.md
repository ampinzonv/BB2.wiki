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
As we saw one can re-direct STDIN or STDERR using the ">". Some times it is also handy to re-direct the STDIN, this is done 
with the "|" (pipe) sign. So if I write:

`COMMAND1 | COMMAND2`

What I am doing is re-directing the output of COMMAND to STDIN which is the shell, so COMMAND2 will use the terminal as input.
This is basically the characteristic of BASH I want to use so BB scripts can be used in pipelines!
Finally after weeks of struggling a good soul in Stackoverflow gave me a partial solution to [my problem](https://stackoverflow.com/questions/72749953/stop-reading-from-stdout-if-stream-is-empty-in-bash).

Basically this was the solution:

<pre>
1 if [[ -t 0 ]]; then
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
input from usr or something similar). Examples 3 and 4 show that it switches and now the STDIN is not the terminal but the STDOUT (in the case 3) and XXX in the case 4.

Now with that context, let's see the first line:

`if [[ -t 0 ]]`

Here we are using the "-t" _test operator_, this operator is used with a file descriptor (0, for STDIN; 1, for STDOUT) **to test if STDIN or STDOUT in a given script is a terminal**. 
So what we are validating here is validating where is the STDIN located. BY DEFAULT if nothing has changed and the STDIN has not been re-directed the STDIN is the terminal, which someone means that

if the terminal is STDIN at the moment.  Basically a terminal can be STDIN when we are using a "Pipe"
to send the STDOUT from a command as input to the script that is running in the terminal at this moment.
So the "if" above will return 0 (true) if the STDIN is the terminal or 1 (false) if don't (note that the "0" from the return is a completely different entity from the "0"  of the file descriptor, just in case you are confused.)

The fourth line:

`stream=$(cat -- "$@")`

Is supposed to capture wether what comes from STDIN or as argument.
[According to Bash Hackers wiki](https://wiki.bash-hackers.org/commands/builtin/set), The "--" behavior is: "_If no arguments follow, the positional parameters are unset. With arguments, the positional parameters are set, even if the strings begin with a - (dash) like an option._"

From this point on, I think I am able to create a general function that evaluates where the input is coming from. Which leads me to rethink
[which should be the behavior of BB scripts in general in terms of its input](https://github.com/ampinzonv/biobash2/wiki/Blog::BB-input-behavior).







## References
* [All about redirections](https://catonmat.net/bash-one-liners-explained-part-three#:~:text=When%20bash%20starts%20it%20opens,them%20and%20read%20from%20them.)
* [BASH redirection fun](https://copyconstruct.medium.com/bash-redirection-fun-with-descriptors-e799ec5a3c16)
* [Bash Hackers redirecion](https://wiki.bash-hackers.org/howto/redirection_tutorial)
* [Interactive and non-interactive shells](https://tldp.org/LDP/abs/html/intandnonint.html)