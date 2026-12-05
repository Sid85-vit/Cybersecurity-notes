Linux has a standardized file system. Some examples: 
* /usr: unix system resource. contains all system files
* /usr/bin: executable files for programs installed on computer
* /etc: system config
* /var: logs, caches, etc.

Some basic commands:
* cat: Reading files
* grep SEARCH_STRING /path/to/file
* diff file1 file2 (compares two files line by line)
* touch filename (create empty file)
* ls doesn't show hidden files (files that start with .) -> ls -a
* use find to search for files: find, find -name file_name, find / -name hacker

ls -ld /path/to/your/file:
* -is a regular file
* d is a directory
* l is a symbolic link (a file that transparently points to another file or directory)
* p is a named pipe (also known as a FIFO)
* c is a character device file (backed by a hardware that produces or receives data streams such as a microphone)
* b is a block device file (backed by a hardware that stores and loads blocks of data such as hard drives)
* s is a unix socket (essentially a local network connection encapsulated in a file)

### Links
You want two programs to access the same data but the programs expect data to be in two different locations. Use links
Two types of links: 
1. Hard link: address using multiple addresses that all lead directly to same place. contains a different file name. accesses to original file are identical
2. Soft link: when you move apartments and have the postal service automatically forward your mail from your old place to your new place. uses the original file name, when you access the symbolic link, Linux will realize that it is a symbolic link, read the original file name, and then (typically) automatically access that file

* Command: **ln -s TARGET LINK_NAME.TARGET**
* Can use File command to check file type or if it's a symlink
