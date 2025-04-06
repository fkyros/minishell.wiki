BUILTINS must be executed on the father, except if they are on a pipe

eg. `exit | exit` does not exit the shell
eg. `cd Desktop | ls` does not change the pwd to /Desktop