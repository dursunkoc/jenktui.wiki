# Troubleshooting

## Login and connection

**`authentication failed (check username and API token)`**
Jenkins rejected the username or password/token (HTTP 401). Use your Jenkins user ID with either your password or an API token created under your user's **Configure** page. Create a new token if unsure.

**`TLS verification failed`**
jenktui does not trust Jenkins' certificate. If Jenkins uses an internal certificate authority, set `ca_cert = "/path/to/ca.pem"` in `config.toml`. `insecure_skip_verify = true` also works but removes the protection TLS gives you.

**`cannot reach Jenkins`**
A network failure, or the wrong `jenkins_url`. Check the URL opens in a browser from the same machine, and your proxy settings (`HTTPS_PROXY`, `NO_PROXY`).

**`terminal too small, need at least 60x16`**
Enlarge the terminal window.

**The config file is rejected on start**
`jenkins_url` must be a full `http://` or `https://` URL. The error names the file and the problem. You can delete `config.toml` to be asked again.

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
Stages come from the Pipeline Stage View API. Freestyle jobs, and Jenkins servers without that plugin, show only a status badge.

**A run says `left queue`**
The build left the queue and jenktui could not tell which build was yours. Check the job in Jenkins, and press `R` to refresh.

**The Run Monitor is empty**
When opened with `m`, successful jobs are hidden. If every job succeeded, it says so. Press `s` to show them.

**My Run Monitor was empty after restarting jenktui**
Monitor state lives only for the session. Open it again with `m` and it reloads each job's latest build.

## Reporting a problem

Open an issue at https://github.com/dursunkoc/jenktui/issues with the exact message shown and what you were doing. Do not paste your API token, and remove internal URLs if you need to.
