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

1. STDIN
1. STDOUT
1. STDERR



