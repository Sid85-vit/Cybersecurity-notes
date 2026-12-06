### Digesting Documentation
* man _: manual of your input
* man -k _ : find all functions that contain _ from the database (can use it to find all functions including one with flags)

### File Globbing
*  a * character in any argument, the shell will treat it as a "wildcard" and try to replace that argument with any files that match the pattern
*  a ? character in any argument, the shell will treat it as a single-character wildcard
*   [] is a wildcard for some subset of potential characters, specified within the brackets. For example, [pwn] will match the character p, w, or n, can use ! or ^ before pwn as not p, w or n

### Practicing Piping
* redirecting stdout to files, can accomplish this with the > character, example: echo hi > asdf will redirect the output of echo hi (which will be hi) to the file asdf
* can append in file using >> so that it doesn't overwrite
* for errors use 2>
* | operator: Standard output from the command to the left of the pipe will be connected to (piped into) the standard input of the command to the right of the pipe. Example - /challenge/run | grep pwn
* a >& operator, which redirects a file descriptor to another file descriptor. Read 2>&1 left-to-right as: "Send 2 into &1 (where 1 is already going)." The & is only there so Bash knows you mean stream 1, not a file literally named "1".
* grep -v _ shows lines that do not match a pattern
* Sometimes the real data and the garbage data are mixed in the same line, and we want to filter out the garbage. For that, we have sed. sed provides an easy way to substitute patterns in text with a different word. The syntax for matching and replacing is simple:
  - sed "s/oldword/newword/g"
  - s/ - substitute
  - oldword - the word to replace
  - newword - the replacement for oldword
  - /g - global (search for all occurrences of the pattern)
* tee splits a stream of data into two identical copies: one goes to a file, and the other continues to stdout (either your terminal screen or the next command in a pipe). Normally, redirecting with > forces you to choose between saving output or seeing it:
  - ls > files.txt — Saves the output to files.txt, but prints nothing on your screen.
  - ls | tee files.txt — Saves the output to files.txt and prints it to your screen at the same time.
  - Two main ways to use tee:
    1. Spying on the middle of a pipeline: When you pipe one command into another (cmd1 | cmd2), you can't see what cmd1 is actually sending. Dropping tee in the middle lets you capture a copy without breaking the pipe:
       /challenge/cmd1 | tee debug.txt | /challenge/cmd2
    2. Watching long commands while logging them:
       ./run_scan.sh | tee scan.log
* Process Substitution: <(command), the command runs and is stored in a temp file, can be used if we don't need to see or know the result and only need result for another operation
* You create a FIFO using the mkfifo command
  - You control where FIFOs are created
  - They persist until you delete them
  - Any process can write to them by path (e.g., echo hi > my_pipe)
  - You can see them with ls and examine them like files
  - Once data is read from a FIFO, it's gone (unlike files where data persists)
  
 
