# Conditional Blocks (@if/@unless)

Howzit supports conditional blocks using `@if` and `@unless` directives. This allows you to conditionally include or exclude content, tasks, and directives based on variable values, environment variables, metadata, or special conditions.

## Syntax

Conditional blocks use `@if` or `@unless` on their own line, followed by a condition, then the content to conditionally include, and ending with `@end`:

```
@if CONDITION
content here
@end

@unless CONDITION
content here
@end
```

The condition is evaluated, and if true (for `@if`) or false (for `@unless`), the content between the directive and `@end` is included. Otherwise, it is excluded.

## Nested Blocks

Conditional blocks can be nested. The first `@end` applies to the last `@if` or `@unless`:

```
@if outer_condition
Outer content
@if inner_condition
Inner content
@end
More outer content
@end
```

No indentation is required for nested blocks.

## @elsif and @else

You can use `@elsif` to add alternative conditions and `@else` for a fallback:

```
@if condition1
First branch content
@elsif condition2
Second branch content
@else
Fallback content
@end
```

Only the first matching branch is included. If `condition1` is true, only "First branch content" is included. If `condition1` is false but `condition2` is true, only "Second branch content" is included. If both are false, "Fallback content" is included.

You can chain multiple `@elsif` statements:

```
@if env == "production"
Production setup
@elsif env == "staging"
Staging setup
@elsif env == "development"
Development setup
@else
Default setup
@end
```

`@elsif` and `@else` can be used with both `@if` and `@unless` blocks.

## Directives inside conditional branches

When you run a topic with `-r`, Howzit walks directives in order and respects which `@if` / `@unless` / `@elsif` / `@else` branch is active. **`@set_var`**, **`@log_level`**, **`@run`**, **`@include`**, **`@copy`**, **`@open`**, and fenced ```run``` blocks are tied to the branch they appear under. Only directives on the branch that is taken run. For example, if the `@if` condition is true, `@set_var` lines in the `@else` block do not execute, so a variable set in the `@if` branch is not overwritten by a later `@set_var` in `@else`.

## Condition Syntax

### Negation

You can negate a condition using `not` or `!`:

```
@if not git dirty
Clean repository content
@end

@unless ! "test" == "test"
This won't be included
@end
```

### Empty and non-empty tests (-z / -n)

Howzit supports shell-style tests for whether a value is empty or non-empty (like `test -z` and `test -n` in Bash):

- `-z NAME` -- true if `NAME` is undefined, missing, or only whitespace
- `-n NAME` -- true if `NAME` is defined and contains at least one non-whitespace character

`NAME` is resolved the same way as everywhere else: topic named arguments from the title (for example `## Topic (option)`), `${NAME}`, variables from `@set_var` or scripts, metadata keys, and environment variables.

Optional topic parameter example:

```
## Deploy (option)

@if -z option
@set_var(mode, "default")
@else
@set_var(mode, ${option})
@end
```

When you run the topic with `-r`, only the `@set_var` on the branch that matches runs; the other branch is skipped (see **Directives inside conditional branches**).

You can write the variable with `${}` if you prefer: `@if -z ${option}`.

Negation applies as usual:

```
@if not -z branch
Branch is set and non-empty
@end

@if ! -n VERSION
VERSION is missing or blank
@end
```

**Note:** A bare variable check such as `@if option` is true only when the variable exists and is non-empty. Use `-z` and `-n` when you want to branch explicitly on empty vs non-empty, including when the variable might be unset.

### String Comparisons

- `==` - Exact equality
- `=~ /regex/` - Regular expression match
- `*=` - Contains substring
- `^=` - Starts with prefix
- `$=` - Ends with suffix
- `**=` - Fuzzy match (matches if the search string's characters appear in order within the target string)

Examples:

```
@if "test" == "test"
Content here
@end

@if ${branch} =~ /^release-/
Release branch content
@end

@if ${path} *= "src"
Source directory content
@end

@if ${file} ^= "test_"
Test file content
@end

@if ${file} $= ".rb"
Ruby file content
@end

@if ${my_var} **= "ffy"
Matches if my_var contains "fluffy" (fuzzy match: characters appear in order)
@end
```

### Numeric Comparisons

- `==` - Equal
- `!=` - Not equal
- `>` - Greater than
- `>=` - Greater than or equal
- `<` - Less than
- `<=` - Less than or equal

Examples:

```
@if 5 > 3
Content here
@end

@if $BUILD_NUMBER >= 100
High build number content
@end

@if ${version} != "1.0"
Not version 1.0 content
@end
```

## Value Sources

### Positional Arguments

Use `$1`, `$2`, etc. to reference positional arguments:

```
@if $1 == "deploy"
Deployment content
@end
```

### Named Arguments

Reference named arguments directly by name:

```
## Build (environment:production)
@if environment == "production"
Production build content
@end
```

### Metadata Keys

Reference metadata keys defined at the top of the build notes file:

```
@if build_type == "release"
Release build content
@end
```

### Environment Variables

Reference environment variables directly:

```
@if CI == "true"
CI environment content
@end
```

### Variables Set with @set_var

You can set variables using the `@set_var` directive, which makes them available for use in subsequent conditional blocks:

```
@set_var(STATUS, "success")
@if ${STATUS} == "success"
@run(echo "Build succeeded")
@end
```

Variables set with `@set_var` can also use command substitution to set values from command output:

```
@set_var(VERSION, `rake vver`)
@if ${VERSION} =~ /^1\./
@run(echo "Version 1.x detected")
@end
```

See [[@commands]] for complete details on the `@set_var` directive.

### Special Conditions

#### Git Status

- `git dirty` - Repository has uncommitted changes
- `git clean` - Repository has no uncommitted changes

```
@if git dirty
You have uncommitted changes
@end

@unless git clean
Repository is not clean
@end
```

#### File and Directory Existence

- `file exists <path>` - Check if a file exists
- `dir exists <path>` - Check if a directory exists

```
@if file exists config.json
Configuration file exists
@end

@unless dir exists build
Build directory does not exist
@end
```

#### Topic Existence

- `topic exists <name>` - Check if a topic exists in the build notes

This is useful for templates that need to adapt based on what topics are available:

```
@if topic exists "Deploy"
Deployment topic is available
@end
```

#### File Contents

- `file contents <path> <operator> <value>` - Reads the contents of a file and performs string comparison

You can check file contents using any string comparison operator:

```
@if file contents VERSION.txt ^= 0.
Version starts with 0.
@end

@if file contents CHANGELOG.md *= "Breaking"
Changelog contains breaking changes
@end

@if file contents config.json =~ /"version":\s*"1\./
Config version matches pattern
@end
```

The file path can be a literal path or a variable (from metadata, named arguments, or environment variables).

#### Working Directory

- `cwd` or `working directory` - Returns the current working directory path

You can use `cwd` in string comparisons to check the current directory path:

```
@if cwd =~ /Code\/howzit/
Working in howzit directory
@end

@if cwd *= "project"
Working in a directory containing "project"
@end

@if cwd ^= "/Users"
Working in a user directory
@end

@if cwd $= "/src"
Working in a src directory
@end

@if cwd == "/specific/path"
Exact path match
@end
```

You can also use it as a simple existence check (always true since the current directory always exists):

```
@if cwd
Current working directory check
@end
```

## Simple Existence Checks

If you just reference a variable name without an operator, it checks if the variable exists and is not empty:

```
@if deploy_flag
Deployment is enabled
@end

@unless skip_tests
Run tests
@end
```

## Examples

### Basic Usage

```
## Build

@if environment == "production"
@run(./deploy-prod.sh) Deploy to Production
@end

@unless $SKIP_TESTS == "1"
@run(./test.sh) Run Tests
@end
```

### With Code Blocks

```
## Build Script

@if build_type == "release"
```run Build Release
#!/bin/bash
./build.sh --release
```
@end

@unless $QUICK_BUILD == "1"
```run Full Build
#!/bin/bash
./build.sh --full
```
@end
```

### Nested Conditions

```
## Deployment

@if environment == "production"
Production deployment
@if git clean
Deploy from clean repository
@run(./deploy.sh)
@end
@end
```

### Using @elsif and @else

```
## Build

@if env == "production"
@run(./build-prod.sh) Production Build
@elsif env == "staging"
@run(./build-staging.sh) Staging Build
@else
@run(./build-dev.sh) Development Build
@end
```

```
## Deploy

@if git dirty
@run(./commit-changes.sh) Commit changes first
@elsif environment == "production"
@run(./deploy-prod.sh) Deploy to Production
@else
@run(./deploy-dev.sh) Deploy to Development
@end
```

### Using Metadata

```
## Project Setup

template: base
environment: development

## Setup

@if environment == "production"
@run(./setup-prod.sh) Production Setup
@end

@unless environment == "development"
@run(./setup.sh) Standard Setup
@end
```

### File Existence Checks

```
## Configuration

@if file exists .env
@run(./load-env.sh) Load Environment
@end

@unless dir exists node_modules
@run(npm install) Install Dependencies
@end
```

### Topic Existence (for Templates)

```
## Template: Ruby Project

@if topic exists "Deploy"
@include(Deploy)
@end

@unless topic exists "Test"
## Test

@run(./test.sh) Run Tests
@end
@end
```

### Git Status

```
## Pre-commit Checks

@if git dirty
@run(./check-changes.sh) Check Changes
@end

@unless git clean
You have uncommitted changes. Commit or stash them first.
@end
```

### Working Directory Checks

```
## Project-Specific Tasks

@if cwd =~ /Code\/howzit/
@run(./howzit-specific-task.sh) Howzit Task
@end

@if cwd *= "project"
@run(./project-setup.sh) Project Setup
@end

@unless cwd ^= "/tmp"
@run(./not-temp-task.sh) Not in temp directory
@end
```

## Notes

- Conditions are evaluated when topics are processed, so content that doesn't meet conditions won't appear in output or be executed
- The `@if`/`@unless` and `@end` lines themselves are never included in the output
- Nested blocks work correctly - the first `@end` closes the most recent `@if`/`@unless`
- Variable names are case-sensitive for topic variables and environment variables
- Metadata keys are case-insensitive (always converted to lowercase)
- Quoted strings in conditions are treated as literal values
- Unquoted values are looked up as variables (arguments, metadata, environment variables)

## See Also

- [[Variables]] - Variable substitution and usage
- [[@commands]] - @set_var directive for setting variables
- [[Script-to-Howzit-Communication]] - Script-set variables for conditional logic

