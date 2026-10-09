Howzit relies on there being a file in the current directory with a name that starts with "build" or "howzit" and an extension of `.md`, `.txt`, or `.markdown`, e.g. `buildnotes.md` or `howzit.txt`. This note contains topics such as "Build" and "Deploy" with brief notes about each topic in Markdown (or just plain text) format.

> Tip: Add "buildprivate.md" to your global gitignore (`git config --get core.excludesfile`). In a project where you don't want to share your build notes, just name the file "buildprivate.md" instead of "buildnotes.md" and it will automatically be ignored.

If there are files that match the "build*" pattern that should not be recognized as build notes by howzit, add them to `~/.config/howzit/ignore.yaml`. This file is a simple list of patterns that should be ignored when scanning for build note files. Use `(?:i)` at the beginning of a pattern to make it case insensitive.

The topics of the notes are delineated by Markdown headings, level 2 or higher, with the heading being the title of the topic. I split all of mine apart with h2s. For example, a short one from the little website I was working on yesterday:

    # Project title

    Project summary.

    ## Build

    gulp js: compiles and minifies all js to dist/js/main.min.js

    gulp css: compass compile to dist/css/

    gulp watch

    gulp (default): [css,js]

    ## Deploy

    gulp sync: rsync /dist/ to scoffb.local

    ## Package management

    yarn

    ## Components

    - UIKit

Anything before the first header is ignored. If your topics use h2 (`##`), you can use a single h1 (`#`) line at the top to title the project.

### Subtopics

A deeper header following a topic becomes a subtopic of it. An h3 (`###`) after an h2 is a subtopic of that h2, an h4 under the h3 is a subtopic of the h3, and so on. The next header at the same level or shallower ends the parent.

    ## Deploy

    @run(./scripts/preflight.sh) Preflight checks

    ### Build assets

    @run(gulp) Build

    ### Upload

    @run(gulp sync) Sync to server

    ## Package management

- **Viewing** a parent topic (`howzit deploy`) shows the parent followed by all of its subtopics. Subtopic headers are drawn with a lighter rule so the nesting is visible.
- **Running** a parent topic (`howzit -r deploy`) runs the parent's own tasks first, then each subtopic's tasks in order, including deeper subtopics. The `@before` prerequisites from the parent and all of its subtopics are shown together in one box before anything runs, with a single confirmation prompt, and all of their `@after` notes are shown together in one box at the end (see [@before and @after](@commands#before-and-after-in-nested-runs)). If a task fails, the remaining subtopics are skipped unless you use `--force`.
- Subtopics are still topics in their own right. `howzit -r upload` runs just that subtopic.
- When showing all topics (`howzit` with no arguments), subtopics only appear under their parents instead of being repeated. `howzit -l` indents subtopics under their parents.
- `@include(Deploy)` from another topic runs the parent and all of its subtopics.

You can also define metadata before the first heading using MultiMarkdown-style key/value lines:

```text
author: Project Author
license: MIT

# Project title
```

This file-level metadata is merged on top of any global metadata defined in your `~/.config/howzit/howzit.yaml` under a `:metadata:` key. Config-level metadata acts as a set of defaults (for example, a default `author` or `license`), and per-file metadata wins if the same key is defined in both places.

See [[@commands]] for info on using Howzit as a task runner for automation.