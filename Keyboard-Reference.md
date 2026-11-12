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
| `r` | Retry, after a failed load (catalog) |

## Collections list

| Key | Action |
|---|---|
| `Enter` | Open |
| `n` | New |
| `e` | Edit members |
| `r` | Rename |
| `d` | Delete (confirm with `y`) |
| `m` | Run Monitor |

## Opened Collection

| Key | Action |
|---|---|
| `t` | Trigger the selected jobs, or the highlighted one |
| `m` | Run Monitor |
| `e` | Edit members |
| `x` | Remove a missing job |
| `R` | Refresh |
| `Shift+↑` / `Shift+↓` | Move the highlighted job up or down |

## Parameter forms

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Next or previous field |
| `Enter` | Next, or submit on the last field |
| `Esc` | Back one step |
| `y` / `n` | Confirm or cancel at the final summary |

## Run Monitor

| Key | Action |
|---|---|
| `↑` / `↓` | Move between jobs |
| `Enter` | Show or hide details for the highlighted job (in details, `↑` / `↓` move between its stages) |
| `s` | Show or hide successful jobs |
| `R` | Refresh everything now |
| `Esc` | From details, back to the list. From the list, back to the Collection |
| `q` | Quit |

`s` and `R` are ignored while details are open.

In the details, `l` opens the log of the highlighted stage or step and `L` the whole build's console log:

| Key | Action |
|---|---|
| `↑` / `↓` | Scroll one line (scrolling up pauses following) |
| `PgUp` / `PgDn` | Scroll a page |
| `g` | Top of the log |
| `:` | Go to a line number |
| `/` | Find text (`*` any text, `_` one character); `n` / `N` next and previous match |
| `G` | Jump to the end and follow new output |
| `Esc` | Back to the details |
