Run `howzit` on its own to view the current folder's buildnotes.

Include a topic name to see just that topic, or no argument to display all.

    howzit build

You can combine multiple topic searches by separating with a comma. When multiple results are returned, the `:multiple_results:` configuration determines how they're handled.

    howzit build,deploy

Use `-l` to list all topics.

    howzit -l

Use `-r` to execute any @copy, @run, or @open commands in the given topic. Options can come after the topic argument, so to run the commands from the last topic you viewed, just hit the up arrow to load the previous command and add `-r`.

    howzit build -r

Other options:

    Usage: howzit [OPTIONS] [TOPIC]

    Show build notes for the current project (buildnotes.md). Include a topic name to see just that topic, or no argument to display all.

    Options:
        -c, --create                     Create a skeleton build note in the current working directory
        -e, --edit                       Edit buildnotes file in current working directory
                    using $EDITOR
            --grep PATTERN               Display sections matching a search pattern
        -L, --list-completions           List topics for completion
        -l, --list                       List available topics
        -m, --matching TYPE              Topics matching type
                                         (partial, exact, fuzzy, beginswith)
            --multiple TYPE              Multiple result handling
                                         (first, all, choose)
        -R, --list-runnable              List topics containing @ directives (verbose)
        -r, --run                        Execute @run, @open, and/or @copy commands for given topic
        -s, --select                     Select topic from menu
        -T, --task-list                  List topics containing @ directives (completion-compatible)
        -t, --title                      Output title with build notes
        -q, --quiet                      Silence info message
            --verbose                    Show all messages
        -u, --[no-]upstream              Traverse up parent directories for additional build notes
            --show-code                  Display the content of fenced run blocks
        -w, --wrap COLUMNS               Wrap to specified width (default 80, 0 to disable)
            --edit-config                Edit configuration file using default $EDITOR
            --title-only                 Output title only
            --templates                  List available templates
            --[no-]color                 Colorize output (default on)
            --[no-]md-highlight          Highlight Markdown syntax (default on), requires mdless or mdcat
            --[no-]pager                 Paginate output (default on)
        -h, --help                       Display this screen
        -v, --version                    Display version number
            --default                    Answer all prompts with default response
