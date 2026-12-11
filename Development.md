# Development

## Build and test

```sh
git clone https://github.com/dursunkoc/jenktui.git
cd jenktui
go build -o jenktui .
gofmt -l .
go vet ./...
go test -count=1 ./...
```

CI (`.github/workflows/ci.yml`) runs the same checks plus `go test -race`.

## How it is organised

| Package | Role |
|---|---|
| `main.go` | Wires the screens together. The only place that knows the whole graph. |
| `internal/config` | `config.toml`, `collections.toml` and `presets.toml`. No secrets. |
| `internal/tokencmd` | `token_command`: parsing, running and cleaning the command's output. |
| `internal/update` | The daily update check. |
| `internal/jenkins` | Jenkins JSON API client: login check, job listing, parameters, trigger, queue, build status, pipeline stages (the Stage Graph, from Pipeline Graph View or Blue Ocean, else `wfapi`), logs, stop and cancel, test reports, build history and context (causes, commits). |
| `internal/jenkins/jenkinstest` | A fake Jenkins used by the tests. |
| `internal/branchfilter` | Glob matching for Multibranch branch names. |
| `internal/sysint` | Open a URL, copy to the clipboard, notify and ring the bell, behind injectable runners. |
| `internal/version` | The version string. |
| `internal/paramsmerge` | Finds common parameters across jobs and resolves final values. |
| `internal/ui/core` | The `Screen` interface, router, theme, keymap and loading spinner. |
| `internal/ui/widgets` | The filterable multi-select list and `Table`, the shared aligned-column helper. |
| `internal/presetview` | The preset preview shared by the screens that show one. |
| `internal/ui/overview`, `palette`, `presets` | The Overview screen, the Ctrl+P jump list and the Presets screen. |
| `internal/ui/entry`, `catalog`, `collections`, `params`, `trigger`, `monitor` | The screens. |

Built with [Bubble Tea](https://github.com/charmbracelet/bubbletea), [Bubbles](https://github.com/charmbracelet/bubbles) and [Lip Gloss](https://github.com/charmbracelet/lipgloss).

## Conventions

- **Screens never import each other.** Their dependencies arrive through constructors, so each can be tested with a fake.
- **No goroutines of our own.** Async work is a `tea.Cmd`. Screens that fetch or poll drop messages from superseded requests.
- **Tests** drive a screen's `Update` with messages against the fake Jenkins. They use no real terminal and never sleep; anything time-based takes an injectable clock.
- **No credentials on disk,** ever.
- **Docs move with behaviour:** README, glossary and the UI contract are updated in the same change.

## Good to know about Jenkins

- Jenkins protects against cross-site request forgery with a token called a crumb. From version 2.176 the crumb belongs to a web session, so the client keeps the session cookie between asking for the crumb and triggering the build.
- A queue item answers 404 shortly after its build starts.
- Pipeline stages come from the `/wfapi` endpoints and are missing for freestyle jobs. `wfapi` does not mark parallel branches, so the client asks Pipeline Graph View, then Blue Ocean, then `wfapi`.
- Branch jobs of Multibranch projects have URL-encoded names (`feature%2Fx`).
- The fake Jenkins honours the `tree=` query as real Jenkins does, but still check new queries and endpoints against a real server.

## More

The repository has fuller notes for contributors and agents:

- [`docs/HANDOFF.md`](https://github.com/dursunkoc/jenktui/blob/main/docs/HANDOFF.md): layout, settled decisions, conventions, Jenkins gotchas.
- [`docs/ui-contract.md`](https://github.com/dursunkoc/jenktui/blob/main/docs/ui-contract.md): how screens are built.
- [`GLOSSARY.md`](https://github.com/dursunkoc/jenktui/blob/main/GLOSSARY.md): the project's terms.
- [`TODO.md`](https://github.com/dursunkoc/jenktui/blob/main/TODO.md): remaining work and known gaps.
