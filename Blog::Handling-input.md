I do not if I am taking this too far, but standarizing how BB receives and handles its input is becoming complicated.
Anyways, I think this should be the general behaviour.

A BB script should only have the following 4 ways to receive data for processing:

1. Input comes via a stream of data.
2. Input comes from a local file via the "-i" option.
3. Input comes from the Internet via a micro-service or something similar.
4. Input has to be downloaded or read from a URL.

💥 **Any positional argument passed to a script is simply OMITTED** 💥 . Meaning that all scripts have to have a "-i" option that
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

Re-thinking the issue, I think that this should be the process. Each script has to:

0. Check if anything comes wether as positional parameter or data stream (is_input_coming). If not exit.
1. If yes, check if parameters has been passed (OPTARGS).
2. If parameter has been passed , check if "-i" is present, if not set check for data stream (stream2file).

This is what stream2file should perform:

1. Capture data stream.
2. Create a tmp file.
3. Write data stream to file.
4. Return true on success and path to file. false otherwise.
