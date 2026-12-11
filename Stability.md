# Stability

From 1.0.0 jenktui follows semantic versioning for what you depend on.

## Stable (minor releases only add)

- The documented `config.toml` keys and what they mean (`jenkins_url`, `parent_job`, `username`, `ca_cert`, `insecure_skip_verify`, `branch_filter`, `notify`, `update_check`, `token_command`). Keys jenktui does not know are ignored when it reads the file.
- The `collections.toml` and `presets.toml` formats, including the URL-encoded branch names in job keys (`app/feature%2Fx`).
- `token_command`: the string and array forms, the one-line output rule, the 2-minute limit.
- The command line, `jenktui [--version] [collection]`, and its exit codes: `0` normal, `1` failure to start or run, `2` bad usage.
- The keys in the [Keyboard Reference](Keyboard-Reference): a key keeps its action; new keys may be added.
- jenktui never stores your password or token.

A file written by any 1.x release is read by every later 1.x release. A breaking change waits for 2.0 and comes with a migration note.

## Not promised

Screen layout, columns, wording, colours and glyphs, the internal code (jenktui is an application, not a library), and the `update-check` file in the config directory.

jenktui rewrites `config.toml` only for Remember me and the Branch Filter panel, and `collections.toml` and `presets.toml` as you use the app. When it rewrites a file, comments and unknown keys in it are not kept.

The full text is in the repository: [docs/STABILITY.md](https://github.com/dursunkoc/jenktui/blob/main/docs/STABILITY.md).

## Known limitations

The Stage Graph (parallel branches, `→` to expand) has not been checked against a real Jenkins yet, and parallel branches need the Pipeline Graph View or Blue Ocean plugin. Run Monitor state is not kept across restarts, notifications fire only while the monitor is on screen, and the console log keeps 10,000 lines. The full list is in the [README](https://github.com/dursunkoc/jenktui#known-limitations).
