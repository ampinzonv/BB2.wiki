I do not if I am taking this too far, but standarizing how BB receives and handles its input is becoming complicated.
Anyways, I think this should be the general behaviour.

A BB script should only have the following 4 ways to receive data for processing:

1. Input comes from STDIN (meaning the terminal, via a stream of data).
2. Input comes from a local file via the "-i" option. ALWAYS.
3. Input comes from the Internet via a micro-service or something similar.
4. Input has to be downloaded or read from a URL.

💥 **Any positional argument passed to a script is simply OMITTED** 💥 . Meaning that all scripts have to have a "-something" option that
is going to be handled via OPTARGS. This means the following:

<pre>
cat FILE | BB_COMMAND (OK)
BB_COMMAND -i FILE    (OK)
BB_COMMAND FILE.      (wrong, will display help.)
BB_COMAND -i URL/FILE. (OK)
BB_COMMAND1 | BB_COMMAND2 (OK)
</pre>

The option 3 (data that comes from internet) is something that should be handled internally by the script.

Option 4 is key when dealing  with files that are on a FTP site. I think that is something to be aware of case by case, because I can imagine
that some executables used by BB will have this as a native option.

### A final thought
Just for the record, if something comes from a stream of data (case 1, STDIN) should we re-direct this stream to a local file or keep it in memory? What happens if the stream comes from a "cat" command of a huge FASTQ, BAM or SAM file?  We'll see...
