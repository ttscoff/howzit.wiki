Howzit supports bidirectional communication with scripts. When Howzit runs a script (via `@run()` or code blocks), scripts can send messages back to Howzit and set variables that can be used in conditional topics or reports.

## How It Works

When Howzit executes a script, it creates a temporary communication file and sets the `HOWZIT_COMM_FILE` environment variable to point to it. Scripts can write to this file to communicate with Howzit. After the script finishes, Howzit reads the communication file, processes any messages or variables, and then automatically cleans up the file.

## Helper Scripts

Howzit provides helper scripts that make it easier to communicate from your scripts. These helpers are automatically injected into run blocks (fenced code blocks with `run` language), so you can use convenient functions instead of writing to the communication file directly.

### Automatic Injection

When you use a run block (fenced code with `run`), Howzit automatically:
1. Detects the script interpreter from the hashbang (e.g., `#!/bin/bash`, `#!/usr/bin/env ruby`)
2. Injects the appropriate helper script loading statement after the hashbang
3. Makes helper functions available throughout your script

Helper scripts are installed in `~/.local/share/howzit/support/` and the `HOWZIT_SUPPORT_DIR` environment variable is set to this path.

### Available Helpers by Language

#### Bash/Zsh

Helper functions are automatically sourced:

```bash
#!/bin/bash
log info "Processing items..."
log warn "Low disk space detected"
set_var VERSION "1.2.3"
set_var STATUS "success"
```

Available functions:
- `log info "message"` - Log an informational message
- `log warn "message"` - Log a warning message
- `log error "message"` - Log an error message
- `log debug "message"` - Log a debug message
- `set_var NAME "value"` - Set a variable

#### Fish

Helper functions are automatically sourced:

```fish
#!/usr/bin/env fish
log info "Processing items..."
log warn "Low disk space detected"
set_var VERSION "1.2.3"
set_var STATUS "success"
```

Same functions as Bash/Zsh, but with Fish syntax.

#### Ruby

The `Howzit` module is automatically required:

```ruby
#!/usr/bin/env ruby
Howzit.logger.info("Processing items...")
Howzit.logger.warn("Low disk space detected")
Howzit.set_var("VERSION", "1.2.3")
Howzit.set_var("STATUS", "success")
```

Available methods:
- `Howzit.logger.info("message")` - Log an informational message
- `Howzit.logger.warn("message")` - Log a warning message
- `Howzit.logger.error("message")` - Log an error message
- `Howzit.logger.debug("message")` - Log a debug message
- `Howzit.set_var("NAME", "value")` - Set a variable

#### Python

The `howzit` module is automatically imported:

```python
#!/usr/bin/env python3
howzit.Howzit.logger.info("Processing items...")
howzit.Howzit.logger.warn("Low disk space detected")
howzit.Howzit.set_var("VERSION", "1.2.3")
howzit.Howzit.set_var("STATUS", "success")
```

Available methods:
- `howzit.Howzit.logger.info("message")` - Log an informational message
- `howzit.Howzit.logger.warn("message")` - Log a warning message
- `howzit.Howzit.logger.error("message")` - Log an error message
- `howzit.Howzit.logger.debug("message")` - Log a debug message
- `howzit.Howzit.set_var("NAME", "value")` - Set a variable

#### Other Languages

Helper scripts are also available for Perl and Node.js. See the support directory for details.

**Note**: Helper scripts are only automatically injected for run blocks. For `@run()` directives that execute external scripts, you can manually source/require the helper scripts from `$HOWZIT_SUPPORT_DIR` if desired.

## Using Helper Scripts vs. Manual Communication

You can communicate with Howzit in two ways:

1. **Using Helper Scripts** (recommended for run blocks): Use the convenient functions provided by helper scripts (see above)
2. **Manual Communication**: Write directly to the communication file using the format below

Helper scripts use the manual communication format internally, so both approaches work the same way.

## Communication Format

Scripts can write two types of messages to the communication file:

### Log Messages

Send log messages to Howzit's console logger:

```
LOG:level:message
```

**Levels:**
- `info` - Informational messages (displayed with ℹ️ emoji and cyan color)
- `warn` - Warning messages (displayed with ⚠️ emoji and yellow color)
- `error` - Error messages (displayed with ❌ emoji and red color)
- `debug` - Debug messages (displayed with 🔍 emoji and dark/gray color, shown only if log level is set to debug)

**Log Level Filtering:**
Messages are filtered based on the current log level setting. Only messages with a level equal to or higher than the current log level are displayed. Log levels are ordered as: `debug` (0) < `info` (1) < `warn` (2) < `error` (3).

**Example:**
```bash
echo "LOG:info:Processing 42 items..." >> "$HOWZIT_COMM_FILE"
echo "LOG:warn:Low disk space detected" >> "$HOWZIT_COMM_FILE"
echo "LOG:error:Failed to connect to server" >> "$HOWZIT_COMM_FILE"
echo "LOG:debug:Detailed debugging information" >> "$HOWZIT_COMM_FILE"
```

**Visual Indicators:**
All log messages are automatically displayed with emoji and color coding to make it easy to identify message severity at a glance:
- 🔍 Debug messages (dark/gray)
- ℹ️ Info messages (cyan)
- ⚠️ Warning messages (yellow)
- ❌ Error messages (red)

### Variables

Set variables that can be used in variable substitution (`${VAR}`) in topics and tasks:

```
VAR:KEY=value
```

Variables are merged into Howzit's `named_arguments` and can be used immediately after the script runs in subsequent tasks or topic content.

**Example:**
```bash
echo "VAR:BUILD_VERSION=1.2.3" >> "$HOWZIT_COMM_FILE"
echo "VAR:STATUS=success" >> "$HOWZIT_COMM_FILE"
echo "VAR:FILE_COUNT=42" >> "$HOWZIT_COMM_FILE"
```

## Usage Examples

### Example 1: Setting Build Information (Using Helper Scripts)

```bash
#!/bin/bash
# Get build version and set it as a variable
VERSION=$(git describe --tags)
set_var BUILD_VERSION "$VERSION"
log info "Build version set to $VERSION"
```

Or using the manual format:

```bash
#!/bin/bash
# Get build version and set it as a variable
VERSION=$(git describe --tags)
echo "VAR:BUILD_VERSION=$VERSION" >> "$HOWZIT_COMM_FILE"
echo "LOG:info:Build version set to $VERSION" >> "$HOWZIT_COMM_FILE"
```

Then in your buildnotes.md:
```markdown
## Build

Build version: ${BUILD_VERSION}

@run(./build.sh) Build with version info
```

### Example 2: Conditional Reporting (Using Helper Scripts)

```bash
#!/bin/bash
# Check test results
if ./run-tests.sh; then
    set_var TEST_STATUS "passed"
    log info "All tests passed"
else
    set_var TEST_STATUS "failed"
    log error "Tests failed"
    exit 1
fi
```

Or using Ruby:

```ruby
#!/usr/bin/env ruby
# Check test results
if system('./run-tests.sh')
  Howzit.set_var("TEST_STATUS", "passed")
  Howzit.logger.info("All tests passed")
else
  Howzit.set_var("TEST_STATUS", "failed")
  Howzit.logger.error("Tests failed")
  exit 1
end
```

### Example 3: Progress Updates

```bash
#!/bin/bash
echo "LOG:info:Starting deployment..." >> "$HOWZIT_COMM_FILE"
# ... deployment steps ...
echo "LOG:info:Uploading files..." >> "$HOWZIT_COMM_FILE"
# ... more steps ...
echo "VAR:DEPLOY_STATUS=complete" >> "$HOWZIT_COMM_FILE"
echo "LOG:info:Deployment complete" >> "$HOWZIT_COMM_FILE"
```

### Example 4: Multiple Variables

```bash
#!/bin/bash
COUNT=$(find . -name "*.js" | wc -l)
SIZE=$(du -sh . | cut -f1)
echo "VAR:FILE_COUNT=$COUNT" >> "$HOWZIT_COMM_FILE"
echo "VAR:DIR_SIZE=$SIZE" >> "$HOWZIT_COMM_FILE"
echo "LOG:info:Found $COUNT JavaScript files ($SIZE total)" >> "$HOWZIT_COMM_FILE"
```

## Important Notes

1. **File Location**: The `HOWZIT_COMM_FILE` environment variable contains the path to the communication file. Always use this variable rather than hardcoding a path.

2. **Append Mode**: Use `>>` (append) when writing to the file, not `>` (overwrite), in case multiple writes are needed.

3. **Timing and Availability**:
   - Variables set by scripts are processed **after** the script completes
   - Variables are **NOT** available in `${VAR}` substitutions in the command line of the same script that sets them (variable substitution happens when the task is created, before execution)
   - Variables **ARE** available in `${VAR}` substitutions in **subsequent tasks** within the same topic
   - Subsequent shell run blocks (`sh`, `bash`, `zsh`, or no hashbang) receive them as environment variables (see [Shell run blocks](Variables#shell-run-blocks)). Scripts run with `@run(...)` and run blocks in other languages don't get them in their environment; use `${VAR}` in the command or script text instead

4. **Variable Names**: Variable names must match the pattern `[A-Z0-9_]+` (uppercase letters, numbers, and underscores).

5. **File Cleanup**: Howzit automatically cleans up the communication file after processing, so you don't need to delete it manually.

6. **Error Handling**: If the communication file cannot be read or processed, Howzit will log a warning but continue execution.

## Log Level Configuration

You can control which log messages are displayed by setting the log level. This affects all log messages from scripts, not just Howzit's internal logging.

### Environment Variable

Set the `HOWZIT_LOG_LEVEL` environment variable to control the log level globally:

```bash
export HOWZIT_LOG_LEVEL=debug  # Show all messages including debug
export HOWZIT_LOG_LEVEL=info   # Show info, warn, and error (default)
export HOWZIT_LOG_LEVEL=warn   # Show only warnings and errors
export HOWZIT_LOG_LEVEL=error  # Show only errors
```

You can also use numeric values: `0` (debug), `1` (info), `2` (warn), `3` (error).

### In @run Directives

You can set the log level for a specific script execution using the `log_level` parameter:

```markdown
@run(./script.sh, log_level=debug) Run with debug logging
@run(./build.sh, log_level=warn) Build with warnings only
```

The log level applies only to that script execution and is restored afterward.

### @log_level Directive

You can set the log level for all subsequent tasks in a topic using the `@log_level` directive:

```markdown
## My Topic

@log_level(debug)
@run(./verbose-script.sh) Run with debug logging

@log_level(warn)
@run(./quiet-script.sh) Run with warnings only

@log_level(info)
```run
#!/bin/bash
log info "This will show"
log debug "This won't show"
```
```

The `@log_level` directive affects all `@run` directives and run blocks that come after it in the topic. You can use it multiple times to change the log level throughout a topic. See [[@commands]] for more details.

## Integration with Variable Substitution

Variables set via script communication work exactly like variables from topic metadata or named arguments, but with important timing restrictions. They can be used in:

- Task titles in subsequent tasks: `@run(echo "Version: ${BUILD_VERSION}") Show version`
- Code block titles in subsequent tasks: `` ```run Show ${FILE_COUNT} files``` ``
- Topic content: Any text with `${VAR}` syntax
- Task actions in subsequent tasks: Commands can reference `${VAR}` variables
- Conditional blocks: Variables can be used in `@if`/`@unless` conditional blocks (see [[Conditional-Blocks]])

**Important**: Variables set by a script are only available in tasks that run **after** that script completes. They cannot be used in:
- The command line of the script that sets them (variable substitution happens before the script runs)
- The same script's environment (a script can't read back a variable it just set with `set_var`, though later shell run blocks will see it as an environment variable)

Variables are merged into `Howzit.named_arguments`, so later variables override earlier ones with the same name.

### Example: Using Script Variables in Subsequent Tasks

```markdown
## Build

@run(./get-version.sh) Get Version
@run(./build.sh --version=${BUILD_VERSION}) Build with version
```

In this example, `get-version.sh` sets `BUILD_VERSION`, which is then available for use in the second `@run` command.

See [[Variables]] for more information on variable substitution and [[@commands]] for details on running scripts.

