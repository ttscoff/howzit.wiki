You can include commands that can be executed by howzit. Commands start at the beginning of a line anywhere in a topic. All commands in the topic (and any of its [subtopics](Anatomy-of-a-build-notes-file#subtopics)) will be executed when howzit is run with `-r`, in order, stopping at the first failure (see [Failures and the run report](#failures-and-the-run-report)). Commands can include any of:

- `@run(COMMAND)` or `@run(COMMAND, log_level=LEVEL)`

    The command in parenthesis will be executed as is from the current directory of the shell.

    You can optionally specify a log level for the script execution using `log_level=LEVEL` where LEVEL is one of: `debug`, `info`, `warn`, or `error`. This sets the log level only for that script execution and affects which log messages from the script are displayed.

    Examples:
    ```
    @run(./script.sh) Run script with default log level
    @run(./script.sh, log_level=debug) Run with debug logging
    @run(./build.sh, log_level=warn) Run showing only warnings and errors
    ```
- `@copy(TEXT)`

    On macOS this will copy the text within the parenthesis to the clipboard. An easy way to offer a shortcut to a longer build command while still allowing it to be edited prior to execution.
- `@open(FILE|URL)`

    Will open the file or URL using the default application for the filetype. On macOS this uses the `open` command, on Windows it uses `start`, and on Linux it uses `xdg-open`, which may require separate installation.
- `@include(TOPIC)`

    Includes all tasks from another topic, matching the name (partial match allowed) and returning first match.
- `@if CONDITION...@end` and `@unless CONDITION...@end`

    Conditional blocks allow you to conditionally include or exclude content, tasks, and directives based on conditions. Use `-z NAME` (empty or unset) and `-n NAME` (non-empty) like shell `test`; see [[Conditional-Blocks]] for details.

    Examples:
    ```
    @if environment == "production"
    @run(./deploy-prod.sh) Deploy to Production
    @end

    @unless $SKIP_TESTS == "1"
    @run(./test.sh) Run Tests
    @end
    ```

- `@log_level(LEVEL)`

    Sets the log level for all subsequent `@run` directives and run blocks in the topic. The log level controls which messages from scripts are displayed. Valid levels are: `debug`, `info`, `warn`, or `error`.

    You can use `@log_level` multiple times in a topic to change the log level before different tasks. The log level applies to script-to-howzit communication (LOG:level:message) from those scripts.

    Like `@set_var`, `@log_level` inside a conditional branch applies only when that branch runs (see [[Conditional-Blocks]], section "Directives inside conditional branches").

    Examples:
    ```
    @log_level(debug)
    @run(./verbose-script.sh) Run with all debug messages

    @log_level(warn)
    @run(./quiet-script.sh) Show only warnings and errors

    @log_level(info)
    ```run
    #!/bin/bash
    log info "This will show"
    log debug "This won't show"
    ```
    ```

    See [[Script-to-Howzit-Communication]] for details on log levels and message filtering.

- `@set_var(NAME, VALUE)`

    Sets a variable that can be used in subsequent `@if`/`@else` blocks and as `${VAR}` in `@run` directives and run blocks. The variable name must be a single word containing only alphanumeric characters, dashes, and underscores. The value can be:

    - A simple string (quoted or unquoted)
    - A command substitution using backticks: `` `command` ``
    - A command substitution using `$()` syntax: `$(command)`

    Variables set with `@set_var` work the same way as variables set using `set_var` in run blocks (see [[Script-to-Howzit-Communication]]). They affect subsequent conditional blocks and are available for variable substitution in tasks.

    Inside `@if` / `@unless` / `@elsif` / `@else`, `@set_var` runs only when that branch is active (same as `@run` and fenced run blocks). A branch that is skipped does not execute its `@set_var` lines, so variables set in `@if` are not overwritten by `@set_var` in `@else` when the `@if` condition is true. See [[Conditional-Blocks]], section "Directives inside conditional branches".

    Examples:
    ```
    @set_var(VERSION, "1.2.3")
    @set_var(STATUS, "success")
    @if ${STATUS} == "success"
    @run(echo "Version ${VERSION} is successful")
    @end

    @set_var(VERSION, `rake vver`)
    @set_var(BUILD_DATE, $(date +%Y-%m-%d))
    @run(echo "Built ${VERSION} on ${BUILD_DATE}")

    @set_var(PREV_VERSION, "1.2.2")
    @set_var(NEXT_VERSION, `echo ${PREV_VERSION} | awk -F. '{print $1"."$2"."$3+1}'`)
    ```

    When using command substitution, the command is executed and its output (with leading/trailing whitespace stripped) becomes the variable value. The command can reference other variables using `${VAR}` syntax, which will be substituted before execution.

    Variables set with `@set_var` are processed in order, so you can set a variable and use it in a later `@set_var` directive or in conditional blocks that follow.

- `@before...@end`

    A block defined between @before and @end markers will be considered prerequisite for any task the topic can run. If one or more of these blocks exist in the topic, they will be displayed before running and a yes/no dialog will request confirmation that the prerequisites have been met. The content between these markers is still included when viewing the topic, but the tags themselves do not show up in output.

    This is generally used for a checklist of tasks that must be handled manually. Any @directives inside this box will be displayed raw, and the will be executed in line with everything else, not waiting for confirmation (tasks are processed in order).
- `@after...@end`

    A block defined between @after and @end markers will be displayed after a topic is run. Use it to remind yourself of additional tasks after automated ones have been executed. The content between these markers is still included when viewing the topic, but the tags themselves do not show up in output.

    This is generally used for a checklist of tasks that must be handled manually after the automation runs. Any @directives inside this box will be displayed raw, and the will be executed in line with everything else.

### @before and @after in nested runs

When the topic you run has [subtopics](Anatomy-of-a-build-notes-file#subtopics) or uses `@include`, howzit collects the `@before` and `@after` blocks from all of them:

- All `@before` blocks are shown together in one box before anything runs, followed by a single "Have the above prerequisites been met?" prompt.
- All `@after` blocks are shown together in one box once the whole run has finished.

Blocks appear in document order: the topic's own block first, then blocks from topics it includes (in the order of the `@include` lines), then blocks from its subtopics. Variables in the blocks are filled in, including arguments passed to an included topic with `@include(Topic [arg])`. If a task fails and later subtopics are skipped, their `@after` notes are still shown. A topic that's included more than once only contributes its blocks once.

## Adding Titles

When displaying a topic, howzit can display a title instead of the contents of a directive. Any text after the closing parenthesis will be considered the task title.

```
@run(~/scripts/deploy.sh) Deploy script
```

When the topic is displayed, it will now show "Run Deploy script" instead of the path to the script. This can be overridden with the `--show-code` flag, which will instead show the contents of the directive.

For adding titles to run blocks (fenced code), see below.

## Run blocks (embedded scripts)

For longer scripts you can write shell scripts and then call them with `@run(myscript.sh)`. For those in-between cases where you need a few commands but aren't motivated to create a separate file, you can use fenced code blocks with `run` as the language.

    ```run OPTIONAL TITLE
    #!/bin/bash
    # Commands...
    ```

The contents of the block will be written to a temporary file and executed. Howzit automatically detects the interpreter from the hashbang (e.g., `#!/bin/bash`, `#!/usr/bin/env ruby`, `#!/usr/bin/env python3`) and uses the appropriate interpreter. If no hashbang is given, the script will be executed as a `sh` script.

**Helper Scripts**: When using run blocks, Howzit automatically injects helper script loading so you can use convenient functions to communicate back to Howzit. For example, in Bash/Zsh scripts you can use `log info "message"` and `set_var NAME "value"` instead of writing directly to the communication file. See [[Script-to-Howzit-Communication]] for complete details on available helper functions for all supported languages.

Example:

    ```run Just Testing
    #!/bin/bash
    log info "Starting processing..."
    echo "Just needed a few lines"
    set_var STATUS "processing"
    echo "To get through all these commands"
    echo "Almost there!"
    log info "Completed successfully"
    say "Phew, we did it."
    ```

Example with Ruby:

    ```run Get Version
    #!/usr/bin/env ruby
    version = `git describe --tags`.chomp
    Howzit.set_var("VERSION", version)
    Howzit.logger.info("Version: #{version}")
    ```

Multiple blocks can be included in a topic. @commands take priority over code blocks and will be run first if they exist in the same topic.

**Variables in shell blocks**: Shell run blocks (`sh`, `bash`, `zsh`, or no hashbang) receive Howzit variables as environment variables instead of having `${VAR}` rewritten in the script text, so your script's own variables and parameter expansions like `${VAR:-default}` work normally. See [Shell run blocks](Variables#shell-run-blocks) for details.

Scripts can communicate back to Howzit while running, sending log messages and setting variables. See [[Script-to-Howzit-Communication]] for details on helper scripts and communication methods.

## Failures and the run report

When a directive fails, howzit stops. Nothing after it runs: not the rest of the topic, not its subtopics, and not any other topics in the same run.

What counts as a failure:

- `@run(...)` fails if the command exits with a non-zero status.
- A run block fails if the script's final exit status is non-zero. A failing command in the middle of a Bash block doesn't fail the block unless the script uses `set -e`.
- `@include(...)` fails if any task in the included topic fails, and stops the topic that included it.
- `@copy` and `@open` always succeed. Optional directives you decline at the prompt are skipped, not failed.

This applies everywhere a run can continue:

- Within a topic, the remaining directives are skipped.
- In a parent topic, the remaining subtopics are skipped.
- When running multiple topics (`howzit -r build,test,deploy` or a `default:` metadata list), the remaining topics are skipped.

Use `-f` (`--force`) to keep going after failures. Every task runs, and failures are still reported.

After a run, howzit prints a report of every task: ✅ for tasks that succeeded, ❌ with the exit code for tasks that failed, and ⏭️ for tasks that were skipped because of an earlier failure. When multiple topics run, each line is prefixed with its topic name.

    ✅ Build: Compile
    ❌ Build: Package  (exit code 1)
    ⏭️ Test: Run specs (skipped)
    ⏭️ Deploy: Push (skipped)

Skipped `@include` directives are listed as the included topic's individual tasks. In topics with conditional blocks, skipped tasks inside `@if`/`@unless` blocks aren't listed, since their conditions were never evaluated.

## Requiring Confirmation

You can have howzit confirm whether to execute an @command at runtime by including a question mark to the directive, e.g. `@run?(...)`. This will present a yes/no dialog before running the directive, with a default response of "yes" if you just hit return. To make the default response "no," add an exclamation point, e.g. `@run?!(...)`.

This works for any directive, including `@include`, and run blocks, which can use `run?` as the language specifier:

    ```run? Description of block
    # Tasks to execute
    ```

See [[Variables]] for info on making your tasks dynamic.

See [[Script-to-Howzit-Communication]] for how scripts can send messages and set variables back to Howzit, including details on log levels, emoji/color indicators, and log level configuration.

See [[Conditional-Blocks]] for conditional blocks using `@if`/`@unless` directives.

See [[Templates and metadata]] for info on re-using tasks between projects.
