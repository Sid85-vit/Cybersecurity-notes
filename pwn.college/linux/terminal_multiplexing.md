### Launching a screen
* screen is a program that creates virtual terminals inside your terminal. It's somewhat like having multiple browser tabs, but for your command line
  - hacker@dojo:~$ screen

### Detaching and Attaching
* You detach by pressing Ctrl-A, followed by d (for detach). This leaves your session running in the background while you return to your normal terminal.
* To reattach, you can use the -r argument to screen:
  - hacker@dojo:~$ screen -r

### Finding sessions
* Can list them by:
  - screen -ls
* The identifiers of the sessions are the PID of each respective screen process, a dot, and the name of the screen session. To attach to a specific one, you use its name or its PID by giving it as an argument to screen -r.

### Switching Windows
* These windows are handled with different keyboard shortcuts, all starting with Ctrl-A:
  - Ctrl-A c - Create a new window
  - Ctrl-A n - Next window
  - Ctrl-A p - Previous window
  - Ctrl-A 0 through Ctrl-A 9 - Jump directly to window 0-9
  - Ctrl-A " - bring up a selection menu of all of the windows
 
### Detaching and Attaching (tmux)
* tmux (terminal multiplexer) is screen's younger, more modern cousin. It does all the same things but with some different key bindings.
* Instead of Ctrl-A, tmux uses Ctrl-B as its command prefix.
* tmux ls - List sessions
* tmux attach or tmux a - Reattach to session
* Ctrl-B w - See a nice window picker
