# Keyboard Reference

The footer of every screen shows the main keys that work there. Where it ends in `? all keys`, press `?` to open a panel with every key, grouped; `Esc` or `?` closes it. In a text field `?` is typed as text.

## Everywhere

| Key | Action |
|---|---|
| `↑` / `↓` or `k` / `j` | Move |
| `Enter` | Select or confirm |
| `Esc` | Go back one step |
| `q` | Quit |
| `Ctrl+C` | Quit from anywhere |
| `Ctrl+P` | [Jump](#jump-ctrlp) to a Collection or a job from any screen after login |

## Main menu

`↑` / `↓`, `Enter` to open **Collections**, **Job Catalog**, **Overview** or **Presets**, `q` to quit.

## Overview

| Key | Action |
|---|---|
| `↑` / `↓` or `k` / `j` | Pick a Collection |
| `Enter` | Open its Run Monitor |
| `R` | Refresh now |
| `Esc` | Back |

## Jump (Ctrl+P)

`Ctrl+P` opens a list of your Collections (`◆ name`), your presets (`job ▸ preset`) and the catalog's jobs. The filter box has focus at once, so type to narrow the list.

| Key | Action |
|---|---|
| `↑` / `↓` | Move |
| `Enter` | On a Collection, open its Run Monitor. On a preset (`job ▸ preset`), open that job's Trigger summary with its values. On a job, open the Job Catalog filtered to it |
| `Esc` | Clear the filter, then go back |

It does nothing while a screen is waiting for a reply (loading, triggering), and not over the palette itself.

## Lists (catalog, Collections, picker)

| Key | Action |
|---|---|
| `/` | Filter by text. `*`, `_` and `\` are special, see [Filtering](Filtering) |
| `Enter` / `↓` | From the filter box, move into the list |
| `Esc` | In the filter box, clear the filter |
| `↑` on the first row | Back to the filter box |
| `s` | Cycle the status filter |
| `Space` | Select or deselect the highlighted job |
| `a` | Select everything currently visible |
| `n` | Clear the selection |

The highlighted row is drawn inverted. Selected rows are bold and coloured, and marked `[x]`.

## Job Catalog and picker

| Key | Action |
|---|---|
| `b` | Branch Filter on or off |
| `B` | Edit the Branch Filter patterns |
| `o` | Open the highlighted job in the browser (catalog only) |
| `r` | Retry, after a failed load (catalog) |

## Collections (tree)

| Key | On a folder | On a job |
|---|---|---|
| `←`/`→` (`h`/`l`) | `→` opens it (again: first child), `←` closes it (again: its parent) | `←` goes to its folder |
| `Enter` | go into it: the screen shows only what is in it (`Esc` steps out) | nothing |
| `Space` | select every job under it (again clears) | select |
| `n` / `N` | new empty folder inside it / at the top level | new empty folder in its folder / at the top level |
| `e` | edit its own jobs in the picker | edit its folder's jobs |
| `r` | rename | (names come from Jenkins) |
| `d` | delete with its contents (asks, with counts) | remove from this folder (asks) |
| `M` / `C` | move the selected jobs, else move this folder / copy the selected jobs | move / copy the selected jobs, else this job |
| `Shift+↑/↓` | reorder among its sibling folders | reorder among the folder's jobs |
| `t` | trigger the selected jobs, else its whole subtree | trigger the selected jobs, else this job |
| `m` | Run Monitor of the folder (whole subtree) | Run Monitor of its folder |
| `o` | | open in the browser |
| `/`, `R`, `Esc` | filter, refresh statuses, clear filter then back | |

## Parameter forms

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Next or previous field |
| `Enter` | Next, or submit on the last field |
| `Esc` | Back one step |
| `y` / `n` | Confirm or cancel at the final summary |

With several jobs, the summary also takes:

| Key | Action |
|---|---|
| `↑` / `↓`, `PgUp` / `PgDn` | Pick a job, scroll |
| `e` | Edit the highlighted job's parameters (`Enter` on the last field applies, `Esc` cancels) |
| `Enter` | Same as `y` |

## Trigger

Preset step (shown when a job has saved presets):

| Key | Action |
|---|---|
| `↑` / `↓` (`k` / `j`) | Move |
| `Enter` | Choose the preset, or `No preset` |
| `0` | Choose `No preset` |
| `1` - `9` | Choose the numbered preset at once |
| `r` | Rename the highlighted preset: edit the name, `Enter` renames, `Esc` cancels |
| `d` | Delete the highlighted preset, then `y` or `n` |
| `Esc` | Back |

Summary (one or several jobs):

| Key | Action |
|---|---|
| `s` | Save the values as a preset: type a name (the applied preset's name is filled in), `Enter` saves, `Esc` cancels |

## Presets

Menu, `Presets`: a tree of preset names, each opening onto its jobs.

| Key | Action |
|---|---|
| `↑` / `↓` | Pick a row |
| `→` / `l`, `←` / `h` | Open or close a preset (`←` on a job goes to its preset) |
| `Enter` | Open or close a preset |
| `/` | Filter on preset and job name |
| `t` | Trigger: the job, or all the jobs of the preset, with the preset applied (summary first) |
| `e` | Edit the job's values in its parameter form (`Enter` on the last field saves, `Esc` cancels) |
| `r` | Rename: the preset for all its jobs, or on a job row only that job's preset |
| `d` | Remove the job from the preset, or delete the preset on a preset row, or the selected jobs; then `y` or `n` |
| `Space` | Select a job, or a whole preset; `c` clears the selection |
| `Esc` | Clear a filter, then back |
| `q` | Quit |

## Run Monitor

| Key | Action |
|---|---|
| `↑` / `↓` | Move between jobs |
| `→` / `←` | Open or close the Stage Graph of the highlighted job (a running build, or one that failed, was unstable or aborted; marked `+` / `-` in front of its name) |
| `Enter` | Show or hide details for the highlighted job (in details, `↑` / `↓` move between its stages). On a failed build the marker starts on the first failed stage |
| `s` | Show or hide successful jobs |
| `f` | Jump to the next failed or unstable job, wrapping round |
| `R` | Refresh everything now |
| `X` | Abort the running build, or cancel the queued one (asks `y` / `n`) |
| `r` | Rerun the highlighted build with its parameters |
| `o` | Open the build in the browser (the job, if it has no build yet) |
| `y` | Copy that URL |
| `Esc` | From details, back to the list. From the list, back to the previous screen |
| `q` | Quit |

`→`, `←`, `s`, `f` and `R` are ignored while details are open. `X` and `r` show in the footer only when they apply: `X` on a running build or a queued item, `r` on a running or finished build.

In the details:

| Key | Action |
|---|---|
| `l` | Log of the highlighted stage or step. On a failed build it opens at the end |
| `L` | Console log of the whole build |
| `t` | Test report (finished builds; says `no test report for this build` when there is none) |
| `X` / `r` / `o` / `y` | As in the list. `X` applies to a running or queued build only |

### Confirm prompt

`y` confirms, `n` or `Esc` cancels.

### Test report

| Key | Action |
|---|---|
| `↑` / `↓` | Move between failed tests (in a trace, scroll) |
| `Enter` | Show the highlighted test's error and stack trace |
| `Esc` | From a trace, back to the list. From the list, back to the details |
| `q` | Quit jenktui, as everywhere |

### Console log

| Key | Action |
|---|---|
| `↑` / `↓` | Scroll one line (scrolling up pauses following) |
| `PgUp` / `PgDn` | Scroll a page |
| `g` | Top of the log |
| `G` | Jump to the end and follow new output |
| `:` | Go to a line number |
| `/` | Find text (`*` any text, `_` one character); `n` / `N` next and previous match |
| `e` / `E` | Next and previous error line (the footer shows `error 3/7`) |
| `w` | Wrap long lines on or off |
| `S` | Save the log to a file |
| `y` | Copy the current line |
| `o` | Open the build in the browser |
| `Esc` | Back to the details |
| `q` | Quit |

In the find and go-to boxes every key is typed as text, `?` included. The log has no `?` panel.
