### Shell Variables
* Print out variables with echo, use $ before variable
* for variable assignment use = (NOTE: THERE SHOULD BE NO SPACES AROUND THE =)
* use export VAR if you need to share its value to other programs (export VAR=1337)
* env prints out every exported variable set in your shell
* If you want to store output of some command into a variable, use command subsitution
  - FLAG=$(cat /flag)
  - echo "$FLAG"
* always double quote variables
* for input use read VAR (if you want text like "Enter n:" use -p)
* Reading files
  - echo "test" > some_file
  - read VAR < some_file
  - echo $VAR

### Data Manipulation 
* tr translates characters it receives over standard input and prints them to standard output
  - echo OWN | tr O P
  - -d flag to delete a character
  - echo "hello_world!" | tr _ "\n" (used _ as a breaking point for new lines)
* head command is used to display the first few lines of its input, by default 10 lines but can control no. of lines by -n
* cut command allows to grab specific columns of data
  - cut -d " " -f 1 scores.txt
  - here -d is the delimiter which specifies how are columns separated (here by space)
  - -f is the field number (which column to extract)
* sort command sorts the data, by default alphabetically
  - -r: reverse order (z to a)
  - -n: numeric sort
  - -u: unique lines only (remove duplicates)
  - -R: random order

### Processes and Jobs
* List running processes using ps command
  - "Standard" Syntax: in this syntax, you can use -e to list "every" process and -f for a "full format" output, including arguments. These can be combined into a single argument -ef.
  - "BSD" Syntax: in this syntax, you can use a to list processes for all users, x to list processes that aren't running in a terminal, and u for a "user-readable" output. These can be combined into a single argument aux.
* To terminate a process we use the kill command, use PID as the argument
* Use Ctrl Z to suspend processes
* To resume processes in the foreground use fg command
* To resume processes in the background use bg command
* To start a process in the background from the start use &
* To read exit code use special ? variable (e.g.- echo $?)

### Untangling Users
* su (substitute user command), old command
* When you enter a password for su, it compares it against the stored password for that user. These passwords used to be stored in /etc/passwd, but because /etc/passwd is a globally-readable file, this is not good for passwords, these were moved to /etc/shadow.
* https://www.openwall.com/john/ for password cracking
  - john filepath
* Unlike su, which relies on password authentication, sudo checks policies to determine whether the user is authorized to run commands as root. These policies are defined in /etc/sudoers
