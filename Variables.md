When running commands in a topic, you can use a double dash (`--`) in the command line (surrounded by spaces) and anything after it will be interpreted as shell arguments. These can be used in commands with `$` placeholders. `$1` represents the first argument, counting up from there. Use `$@` to pass all arguments as a shell-escaped string.

For example, the topic titled "Test" could contain an @run command with placeholders:

    ## Test
    @run(./myscript.sh $@)

Then you would run it on the command line using:

    howzit -r test -- -x "arg 1" arg2

This would execute the command as `./myscript.sh -x arg\ 1 arg2`.

Placeholders can be used in both commands and run blocks. If a placeholder doesn't have an argument supplied, it's not replaced (e.g. leaves `$2` in the command).