## Perceiving Permissions 
### Changing File Ownership
* The first character of each line represents the file type. d indicates directory, - represents normal file
* The next nine characters are the actual access permissions of the file or directory, split into 3 characters denoting the permissions that the user who owns the file (termed the "owner") has to the file, 3 characters denoting the permissions that the group that owns the file (termed the "group") has to the file, and 3 characters denoting the permissions that all other access (e.g., by other users and other groups) has to the file
* We can change ownership of files via chown command. Typically chown can only be invoked by root user
  - chown [username] [file]

### Groups and Files
* You can check what groups you are part of with the id command
* group ownership can be changed with the chgrp (change group) command, typically requires root access

### Changing Permissions 
* r - user/group/other can read the file (or list the directory)
* w - user/group/other can modify the files (or create/delete files in the directory)
* x - user/group/other can execute the file as a program (or can enter the directory, e.g., using `cd`)
* file permissions can be changed by chmod (change mode) command
  - chmod [OPTIONS] MODE FILE
  - u+r adds read access to the user's permissions
  - g+wx adds write and execute access to the group's permissions
  - o-w removes write access for other users
  - a-rwx removes all permissions for the user, group, and world
  - u=rw sets read and write permissions for the user, and wipes the execute permission

### SUID bit
* The "Set User ID" (SUID) permission bit allows the user to run a program as the owner of that program's file
* The s part in place of the executable bit means that the program is executable with SUID
* u+s replaces the execute permission with SUID
