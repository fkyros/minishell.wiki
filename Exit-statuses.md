Exit statuses fall between 0 and 255. A non-zero exit status indicates failure.

- 0: success
- 1: generic error
- 126: command is found but is not executable
- 127: command is not found

When a command terminates on a fatal signal whose number is N, Bash uses the value 128+N as the exit status.
eg. on command `sleep 10`, if `Ctrl+C` is pressed, the error code returned is 128 + 2 = 130

https://tldp.org/LDP/abs/html/exitcodes.html
https://adminschoice.com/exit-error-codes-in-bash-and-linux-os/
https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html
