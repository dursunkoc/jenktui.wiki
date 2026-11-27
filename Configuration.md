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

The app saves `branch_filter` back to this file when you edit the patterns inside the app, so avoid keeping comments you care about on that line.

To get a notification for every result, set `notify = "all"`. To silence the bell and the desktop notification, set `notify = "off"`.

**Credentials are never written to any file.** There is no password or token setting.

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

## Environment

| Variable | Effect |
|---|---|
| `JENKTUI_CONFIG_DIR` | Directory holding both files instead of `~/.config/jenktui`. |
| `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` | Honoured when connecting to Jenkins. |
| `NO_COLOR` | Any non-empty value turns colour off. `CLICOLOR=0` does too, unless `CLICOLOR_FORCE` is set to something other than `0`. Bold and reverse video stay, and status is still shown by labels and glyphs (`FAILED`, `✕`), so nothing depends on colour alone. Output that is not a terminal is always plain. |
