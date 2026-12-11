# Troubleshooting

## Login and connection

**`authentication failed (check username and API token)`**
Jenkins rejected the username or password/token (HTTP 401). Use your Jenkins user ID with either your password or an API token created under your user's **Configure** page. Create a new token if unsure.

**`token_command ...`**
The command in `token_command` did not give a usable token; the login screen opens with the reason, and `Enter` on the empty token field runs it again.

| Message | Cause |
|---|---|
| `token_command failed: exit status 1` | The command exited with a non-zero status (or did not start; the message says why). Run it in a shell to see its own error. |
| `token_command timed out after 2m0s` | It ran longer than 2 minutes, for example waiting at a prompt. |
| `token_command printed nothing` | The output was empty: the secret is missing from the store. |
| `token_command printed more than one line` | The output had a line break inside it. |
| `token_command printed too much` | More than 64 KiB. |
| `token_command output is not plain text; is it UTF-16?` | Windows PowerShell 5.1 can write UTF-16; set the output encoding or use `pwsh`. |
| `The token from token_command was rejected.` | The command worked but Jenkins answered 401: the saved token is wrong or expired. Save a new one. |

The command's output is never shown or logged, not even in an error.

**`TLS verification failed`**
jenktui does not trust Jenkins' certificate. If Jenkins uses an internal certificate authority, set `ca_cert = "/path/to/ca.pem"` in `config.toml`. `insecure_skip_verify = true` also works but removes the protection TLS gives you.

**`cannot reach Jenkins`**
A network failure, or the wrong `jenkins_url`. Check the URL opens in a browser from the same machine, and your proxy settings (`HTTPS_PROXY`, `NO_PROXY`).

**`terminal too small, need at least 60x16`**
Enlarge the terminal window.

**The config file is rejected on start**
`jenkins_url` must be a full `http://` or `https://` URL. `notify` must be `"failures"`, `"all"` or `"off"` (`notify "x" must be ...`), every `branch_filter` pattern must be valid, and `token_command` must be a non-blank string or an array of strings. The error names the file and the problem. You can delete `config.toml` to be asked again.

## Triggering

**`Jenkins refused the request (403 …)`**
Your login worked, but Jenkins said no to this particular action. The text after `403` is Jenkins' own explanation. Two common ones:

- **"Job/Build permission"**: your account can see the job but is not allowed to build it. Ask a Jenkins admin to grant it.
- **"crumb"**: Jenkins has a safety check that stops web pages from triggering builds behind your back, and it rejected that check. Try again. If it keeps happening, open an issue.

This is not a login problem, so a new API token will not help.

**`job … not found`**
The job was renamed or deleted since you loaded the list. Press `R` to refresh, or remove it from the Collection.

**A job is skipped when triggering**
It is marked missing. Missing jobs are skipped and never removed silently. Press `x` on it to remove it.

## What you see

**The Job Catalog is empty or too small**
Check `parent_job` in `config.toml`. It must be the path of an existing folder, for example `team/app`, or empty for the whole server. Also check the status and text filters, and the Branch Filter (`b` switches it off).

**Some branches are missing**
The Branch Filter is on. Press `b` to switch it off, or `B` to see the patterns. Patterns are case-sensitive.

**A Multibranch project shows `(no matching branches)`**
No branch matches the Branch Filter. It is a reminder that something is hidden.

**A pipeline job shows no stages**
Stages come from the Pipeline Graph View or Blue Ocean plugin when one is installed, else from the Pipeline Stage View API. The list draws them under a job you opened with `→`, for a running build or one that did not succeed; the details show them for builds that did not succeed (successful builds' stages are not fetched). Freestyle jobs, and Jenkins servers without that plugin, show only a status badge.

**I do not see parallel branches**
Jenkins' own stage data does not mark parallel branches. jenktui reads them from the Pipeline Graph View plugin, or else Blue Ocean. Without either, the stages are a flat list. Install Pipeline Graph View on the server and restart jenktui (it remembers for the session which plugin answered, or that none did). See [the Stage Graph](Collections-and-the-Run-Monitor#the-stage-graph).

**A run says `left queue`**
The build left the queue and jenktui could not tell which build was yours. Check the job in Jenkins, and press `R` to refresh.

**The Run Monitor is empty**
When opened with `m`, successful jobs are hidden. If every job succeeded, it says so. Press `s` to show them.

**My Run Monitor was empty after restarting jenktui**
Monitor state lives only for the session. Open it again with `m` and it reloads each job's latest build.

## Copy and open

**`y` says `sent to terminal clipboard`, but nothing was copied**
No clipboard tool worked (`pbcopy` on macOS, `wl-copy` or `xclip` on Linux, `clip.exe` on Windows), so jenktui asked the terminal to set the clipboard with an OSC 52 escape sequence. It cannot tell whether the terminal agreed. Over SSH this is the normal route, and it needs a terminal that supports OSC 52 and has it enabled. Some terminals leave it off by default, and some ignore very large payloads without a message, so copying a long line may do nothing.

**Copying inside tmux does nothing**
jenktui hands the text to tmux, which passes it to the outer terminal according to its `set-clipboard` option. Make sure it is `on` or `external`, not `off` (`set -g set-clipboard on` in `~/.tmux.conf`), and that the outer terminal supports OSC 52.

**`o` says there is no graphical session**
On Linux, `o` runs `xdg-open` and needs `DISPLAY` or `WAYLAND_DISPLAY`. Over plain SSH there is none. Use `y` to copy the URL and open it on your own machine.

## Notifications

**No desktop notification on Linux**
jenktui runs `notify-send`, from libnotify (package `libnotify-bin` on Debian and Ubuntu, `libnotify` on Fedora and Arch). Install it, and run jenktui in a session with a notification daemon. The bell still rings without it. Windows gets the bell only.

**No notification at all**
- Check `notify` in `config.toml`. The default `"failures"` stays quiet for builds that succeed; `"off"` is silent.
- Notifications fire only while the Run Monitor of that Collection is on screen. Leaving it, or opening the Ctrl+P jump list or a rerun form over it, pauses it, and a build that finishes meanwhile never notifies.
- A build that was already finished when the monitor loaded does not notify. Only builds seen queued or running do.
- A terminal may mute the bell. Check its bell setting.

## Colour

**Colours are wrong or unwanted**
Set `NO_COLOR=1` to turn colour off: `NO_COLOR=1 jenktui`. Status then shows as labels and glyphs only. On a light terminal that jenktui cannot detect, colours may be the dark variants; there is no theme setting.

## Reporting a problem

Open an issue at https://github.com/dursunkoc/jenktui/issues with the exact message shown and what you were doing. Do not paste your API token, and remove internal URLs if you need to.
