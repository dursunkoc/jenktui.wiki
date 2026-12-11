# jenktui

A rich terminal UI for Jenkins. Browse every job under a parent folder, group jobs into named **Collections**, trigger builds from them, and watch each Collection's latest builds live, with pipeline stage info.

## Quick start

```sh
go install github.com/dursunkoc/jenktui@latest
jenktui
```

On first run jenktui asks for your Jenkins URL (and an optional parent folder), then asks you to log in with your username and a password or an **API token** (a token is recommended). Your credentials are never saved; they stay in memory until you quit.

## What you can do

- **Browse** every buildable job under a folder, flattened into one filterable list.
- **Collect** the jobs you care about into named, ordered Collections.
- **Trigger** one job or many. For several jobs, parameters they share are entered once.
- **Watch** a Collection's Run Monitor: the latest build of every job, hiding the successful ones so only what needs attention is left. See progress, the last five results, causes, commits and failed tests, read logs, and get a notification when a build finishes.
- **Act** on a build: abort it, rerun it with its parameters, open it in the browser, copy its URL or a log line, save a log to a file.
- **Jump** anywhere with `Ctrl+P`, or start straight in a Collection with `jenktui <collection>`.
- **Filter** by text (with wildcards), by build status, and by branch name for Multibranch projects.

## Words used in this wiki

| Word | Meaning |
|---|---|
| **Job** | One thing Jenkins can build, such as `team/app/build`. Folders are not jobs. |
| **Job Catalog** | The list of every job under your configured folder. |
| **Collection** | A list of jobs you chose and named, for example "Release checks". |
| **Run Monitor** | A live screen showing how the latest build of each job in a Collection is going. |
| **Multibranch project** | A Jenkins project that has one job for every Git branch. |
| **API token** | A password-like key you create in Jenkins for tools. Recommended over your password: it can be revoked on its own. |

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install, first run, API token, TLS |
| [Configuration](Configuration) | `config.toml` and `collections.toml` reference |
| [Collections and the Run Monitor](Collections-and-the-Run-Monitor) | Building Collections, triggering, monitoring |
| [Filtering](Filtering) | Text wildcards, status filter, Branch Filter |
| [Keyboard Reference](Keyboard-Reference) | Every key, by screen |
| [Troubleshooting](Troubleshooting) | Common errors and what they mean |
| [Stability](Stability) | What 1.0 promises to keep, and known limitations |
| [Development](Development) | Architecture, testing, contributing |

## Scope

jenktui does not support several Jenkins servers or store credentials. See the repository's `TODO.md` for the roadmap, and [Stability](Stability) for what 1.0 promises and its known limitations.

## Links

- Repository: https://github.com/dursunkoc/jenktui
- License: MIT
