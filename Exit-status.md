Exit statuses fall between 0 and 255. A non-zero exit status indicates failure.

- 0: success
- 126: command is found but is not executable
- 127: command is not found

When a command terminates on a fatal signal whose number is N, Bash uses the value 128+N as the exit status.

https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html