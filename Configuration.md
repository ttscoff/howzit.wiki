Some of the command line options can be set as defaults. The first time you run `howzit`, a YAML file is written to `~/.config/howzit/howzit.yaml`. You can open it in your default editor automatically by running `howzit --edit-config`. It contains the available options:

    ---
    :color: true
    :config_editor: subl
    :editor: subl
    :header_format: block
    :highlight: true
    :highlighter: mdcat
    :include_upstream: true
    :log_level: 0
    :matching: fuzzy
    :multiple_matches: choose
    :output_title: false
    :pager: auto
    :paginate: true
    :shell_variables: env
    :show_all_code: false
    :show_all_on_error: false
    :stack: false
    :wrap: 0
    :metadata:
      author: Brett Terpstra
      license: MIT

If `:color:` is false, output will not be colored, and markdown highlighting will be bypassed.

If `:color:` is true and `:highlight:` is true, the `:highlighter:` option will be used to add Markdown highlighting.

If `:paginate:` is true, the `:pager:` option will be used to determine the tool used for pagination. If it's false and you're using iTerm, "marks" will be added to topic titles allowing keyboard navigation.

`:highlighter:` and `:pager:` can be set to `auto` (default) or a command of your choice for markdown highlighting and pagination.

`:matching:` can be "partial", "beginswith", "fuzzy" or "exact" (see below).

`:shell_variables:` controls how Howzit variables reach shell run blocks (`sh`, `bash`, `zsh`, etc.). With `env` (the default), variables are passed as environment variables and `${...}` in the script is left for the shell to expand, so scripts can use their own variables and parameter expansions freely. With `substitute`, Howzit replaces `${VAR}` in the script text before running it, which was the behavior before 2.1.46. See [Shell run blocks](Variables#shell-run-blocks).

The optional `:metadata:` section lets you define *global* metadata that is applied to every build note. Keys here are treated the same as metadata defined at the top of a build notes file, but with lower precedence: values in the build note itself override config-level values. This is handy for things like a default `author`, `license`, or other project-wide fields you want available for variable substitution (`${author}`, `${license}`, etc.) without repeating them in every file.

If `:include_upstream:` is true, build note files in parent directories will be included in addition to the current directory. Priority goes from current directory to root in descending order, so the current directory is top priority, and a build notes file in / is the lowest. Higher priority topics  will not be overwritten by a duplicate topic from a lower priority note.

If `:stack:` is true (or `--stack` is used on the command line), howzit will parse all build note files from the current directory up to the root directory. The `--stack` option is negatable, so you can use `--no-stack` on the command line to disable stacking even if `:stack: true` is set in your configuration file, giving you command-line control over stack mode behavior. This is similar to `:include_upstream:` but with some key differences:

- **Topic Merging**: Topics from closer directories take precedence over topics from parent directories. Topic matching is case-insensitive and ignores variables, so `Deploy (increment:patch)` in a parent directory will not overwrite `Deploy` in the current directory, but `Deploy` in the current directory will take precedence over `Deploy` in a parent directory.

- **Metadata Merging**: Metadata from all stacked files is merged, with closer directories overriding parent values for shared keys. However, if a key is missing from a closer directory's build note but exists in a parent directory, the parent directory's value is used. The final merge order is: global config metadata (lowest precedence), stacked metadata from all directories (closer overwrites parent), and metadata passed via arguments (highest precedence).

- **Execution Directory**: When running a command from a topic found in a parent directory's build note, the command executes from that parent directory's location, then returns to the original directory when complete. This ensures scripts and commands run in their intended context. Template-based topics always run from the current project directory, not the template directory.

- **Templates**: Template topics (defined with `template:` metadata) are only loaded from the main build note (the closest file to the current directory), not from parent directories.

Stack mode is useful for organizations or projects with shared build notes at higher directory levels, allowing you to inherit common topics while maintaining project-specific overrides.

Set `:log_level:` to 0 for debug messages, or 3 to suppress superfluous info messages.

`:multiple_matches:` determines how howzit will handle cases where a search results in multiple matches. It can be set to "first" (first match in notes), "best" (shortest topic match), "all" (display all results), or "choose" (displays a menu of results). Default is "choose." When grepping for results, only "all" or "choose" are valid, if the default is something else, "choose" will be used. Can be overridden with the `--multiple TYPE` flag.

`:header_format:` changes the way topic titles are displayed. Setting it to "border" will add a horizontal rule and brackets around the title. Setting it to "block" will mark topic titles with a Unicode block instead.

### Matching

All matching is case insensitive. This setting can be overridden by the `--matching TYPE` flag on the command line.

- `:matching: partial`

    Partial is the default, search matches any part of the topic title.

    _Example:_ `howzit other` matches 'An<mark>other</mark> Topic'.

- `:matching: beginswith`

    Matches from the start of the title.

    _Example:_ `howzit another` matches '<mark>Another</mark> Topic', but neither 'other' or 'topic' will.

- `:matching: fuzzy`

    Matches anything containing the search characters in order, no matter what comes between them.

    _Example:_ `howzit asct` matches '<mark>A</mark>nother <mark>S</mark>e<mark>c</mark><mark>t</mark>ion'

- `:matching: exact`

    Case insensitive but must match the entire title.

    _Example:_ Only `howzit another topic` will match 'Another Topic'

### Pager

If set to `auto`, howzit will look for pagers in this order, using the first one it finds available:

- $GIT_PAGER
- $PAGER
- bat
- less
- more
- cat
- pager

If you're defining your own, make sure to include any flags necessary to handle the output. If you're using howzit's coloring, for example, you need to specify any options needed to display ANSI escape sequences (e.g. `less -r`).

### Highlighter

If set to `auto` howzit will look for markdown highlighters in this order, using the first it finds available:

- apex (`apex -t terminal256 --no-paginate`)
- mdcat
- mdless (`mdless --no-pager`)

The howzit gem installs mdless, so highlighting works even when apex is not on your PATH. Apex is used instead when it is installed. Setting `:highlighter:` to `apex` on its own is enough: howzit adds `-t terminal256 --no-paginate` so the output is terminal color instead of Apex's HTML default. Include your own `-t` or `--to` only if you want a different format.

If you're combining a highlighter with howzit's pagination, include any flags needed to disable the highlighter's pagination (e.g. `mdless --no-pager`).

### Configuring from the Command Line

You can get and set config options from the command line using `--config-get` and `--config-set`. If you run `--config-get` with no argument, it will display all config options. If you add a key (exact match required) you can get just the value for that key.

Using `--config-set` requires an argument in the format `key=value`. The type of the value (boolean, integer, string, symbol) will be automatically determined and converted. To change your highlighter, for example, use `howzit --config-set highlighter=mdcat`.