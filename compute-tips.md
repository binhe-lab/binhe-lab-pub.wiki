# Linux shell & scripting
## General
- How to check the number of arguments in a shell script? [link](https://stackoverflow.com/questions/6482377/check-existence-of-input-argument-in-a-bash-shell-script)

## Remote computing
The notes below may be specific to the Sun Grid Engine used by the ARGON cluster at the University of Iowa.
- What if job state is "eqw"? [reference](https://www.ace-net.ca/wiki/FAQ#Eqw:_Job_waiting_in_error_state)
    > If qstat or showq has "Eqw" in the STATE column for one of your jobs you can use
    > ```bash
    > $ qstat -j jobid | grep error
    > ```
    > to check the reason. If you understand the reason and can get it fixed, you can clear the error state with
    > ```bash
    > $ qmod -cj jobid
    > ```