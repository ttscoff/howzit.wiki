Howzit supports bidirectional communication with scripts. When Howzit runs a script (via `@run()` or code blocks), scripts can send messages back to Howzit and set variables that can be used in conditional topics or reports.

## How It Works

When Howzit executes a script, it creates a temporary communication file and sets the `HOWZIT_COMM_FILE` environment variable to point to it. Scripts can write to this file to communicate with Howzit. After the script finishes, Howzit reads the communication file, processes any messages or variables, and then automatically cleans up the file.

## Communication Format

Scripts can write two types of messages to the communication file:

### Log Messages

Send log messages to Howzit's console logger:

```
LOG:level:message
```

**Levels:**
- `info` - Informational messages
- `warn` - Warning messages
- `error` - Error messages
- `debug` - Debug messages (shown only if log level is set to debug)

**Example:**
```bash
echo "LOG:info:Processing 42 items..." >> "$HOWZIT_COMM_FILE"
echo "LOG:warn:Low disk space detected" >> "$HOWZIT_COMM_FILE"
echo "LOG:error:Failed to connect to server" >> "$HOWZIT_COMM_FILE"
```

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

### Example 1: Setting Build Information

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

### Example 2: Conditional Reporting

```bash
#!/bin/bash
# Check test results
if ./run-tests.sh; then
    echo "VAR:TEST_STATUS=passed" >> "$HOWZIT_COMM_FILE"
    echo "LOG:info:All tests passed" >> "$HOWZIT_COMM_FILE"
else
    echo "VAR:TEST_STATUS=failed" >> "$HOWZIT_COMM_FILE"
    echo "LOG:error:Tests failed" >> "$HOWZIT_COMM_FILE"
    exit 1
fi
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
   - Variables are **NOT** exported as environment variables to other scripts automatically (scripts can export them themselves if needed)

4. **Variable Names**: Variable names must match the pattern `[A-Z0-9_]+` (uppercase letters, numbers, and underscores).

5. **File Cleanup**: Howzit automatically cleans up the communication file after processing, so you don't need to delete it manually.

6. **Error Handling**: If the communication file cannot be read or processed, Howzit will log a warning but continue execution.

## Integration with Variable Substitution

Variables set via script communication work exactly like variables from topic metadata or named arguments, but with important timing restrictions. They can be used in:

- Task titles in subsequent tasks: `@run(echo "Version: ${BUILD_VERSION}") Show version`
- Code block titles in subsequent tasks: `` ```run Show ${FILE_COUNT} files``` ``
- Topic content: Any text with `${VAR}` syntax
- Task actions in subsequent tasks: Commands can reference `${VAR}` variables
- Conditional blocks: Variables can be used in `@if`/`@unless` conditional blocks (see [[Conditional-Blocks]])

**Important**: Variables set by a script are only available in tasks that run **after** that script completes. They cannot be used in:
- The command line of the script that sets them (variable substitution happens before the script runs)
- The same script's environment (variables are not automatically exported as environment variables)

Variables are merged into `Howzit.named_arguments`, so later variables override earlier ones with the same name.

### Example: Using Script Variables in Subsequent Tasks

```markdown
## Build

@run(./get-version.sh) Get Version
@run(./build.sh --version=${BUILD_VERSION}) Build with version
```

In this example, `get-version.sh` sets `BUILD_VERSION`, which is then available for use in the second `@run` command.

See [[Variables]] for more information on variable substitution and [[@commands]] for details on running scripts.

