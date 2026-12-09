# Configuration

jenktui reads two files from `~/.config/jenktui/` (or from `$JENKTUI_CONFIG_DIR`). Both are TOML.

## config.toml

```toml
jenkins_url = "https://jenkins.example.com"
parent_job = ""
username = "me"
# ca_cert = "/path/to/ca.pem"
insecure_skip_verify = false
branch_filter = ["main", "release/*"]
notify = "failures"
# token_command = ["secret-tool", "lookup", "service", "jenkins"]
# update_check = false
```

| Key | Required | Meaning |
|---|---|---|
| `jenkins_url` | yes | Base URL of Jenkins. Must start with `http://` or `https://`. A trailing slash is removed. |
| `parent_job` | no | Folder whose jobs make up the Job Catalog, for example `team/app`. Empty means the Jenkins root. Leading and trailing slashes are removed. |
| `username` | no | Prefills the login screen. Saved by ticking **Remember me** at login; once set, that box is locked, and you delete the line to forget it. |
| `ca_cert` | no | Path to a PEM file with extra certificate authorities to trust. |
| `insecure_skip_verify` | no | `true` turns TLS verification off. Default `false`. |
| `branch_filter` | no | Patterns that limit which branches of Multibranch projects are shown. See [Filtering](Filtering). Empty means all branches. |
| `notify` | no | When the Run Monitor rings the bell and sends a desktop notification for a build that finishes: `"failures"` (failed and unstable builds, the default), `"all"` (every result) or `"off"`. Any other value is rejected on start. See [Notifications](Collections-and-the-Run-Monitor#notifications). |
| `token_command` | no | A command that prints your password or API token, so jenktui logs in without asking for it. A string (run through the shell: `/bin/sh -c` on macOS and Linux, `cmd.exe /d /s /c` on Windows) or an array (the program and its arguments, run directly: the portable form). A blank string, an array whose first item is blank, or any other type is rejected on start. See [Log in without typing the token](Getting-Started#log-in-without-typing-the-token). |
| `update_check` | no | `false` turns off the daily check for a newer jenktui release. Default on: on the first start of each day, a release build asks GitHub for the latest release and, when it is newer, says so on the line above the key bar and shows the upgrade command on the menu. |

The app saves `branch_filter` back to this file when you edit the patterns inside the app, so avoid keeping comments you care about on that line.

To get a notification for every result, set `notify = "all"`. To silence the bell and the desktop notification, set `notify = "off"`.

**Credentials are never written to any file.** There is no password or token setting. `token_command` holds only a command; the token stays in the store it reads from, and jenktui keeps it in memory only.

## collections.toml

The app manages this file. You can edit it by hand while jenktui is not running.

```toml
[[collection]]
name = "Release checks"
jobs = [
  "team/app/build",
  "team/app/deploy",
  "team/lib/feature%2Fpayments",
]
```

- `name` is unique, ignoring case.
- `jobs` is an ordered list of full job paths, from the root of Jenkins and not from `parent_job`.
- Branch jobs of Multibranch projects keep Jenkins' URL-encoded name, so the branch `feature/payments` is written `feature%2Fpayments`.
- A job that no longer exists stays in the list and is shown as missing.

## presets.toml

The app manages this file, next to `collections.toml`. You can edit it by hand while jenktui is not running. Passwords are never written to it.

```toml
[[preset]]
job = "team/api/deploy"
name = "staging deploy"

last_used = "2026-12-01T10:15:00Z"

[preset.values]
ENV = "staging"
DRY_RUN = "false"
```

- One `[[preset]]` table per job and name, in the order saved; new ones are added at the end.
- `job` is the full job path, written as in `collections.toml`. A preset belongs to a job, not to a folder.
- `name` is compared ignoring letter case. The same name on several jobs is applied together only when those jobs are triggered together.
- `last_used` is optional: the time (UTC) a trigger last started with this preset. The preset step starts on the most recently used one. A missing or unreadable value means never used, so files from earlier versions still load.
- `values` holds parameter name to value, all as text (`DRY_RUN = "false"`).
- A missing file means no presets. If the file cannot be parsed, the preset step is skipped, the forms and the summary show `Presets are unavailable: <error>`, and saving is refused so the file is never overwritten.

## Environment

| Variable | Effect |
|---|---|
| `JENKTUI_CONFIG_DIR` | Directory holding the config files instead of `~/.config/jenktui`. |
| `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` | Honoured when connecting to Jenkins. |
| `NO_COLOR` | Any non-empty value turns colour off. `CLICOLOR=0` does too, unless `CLICOLOR_FORCE` is set to something other than `0`. Bold and reverse video stay, and status is still shown by labels and glyphs (`FAILED`, `✕`), so nothing depends on colour alone. Output that is not a terminal is always plain. |
