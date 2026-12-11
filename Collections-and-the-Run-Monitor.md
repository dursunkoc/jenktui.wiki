# Collections and the Run Monitor

## Job Catalog

The **Job Catalog** lists every buildable job under your parent job, with folders expanded, as one flat list. Names are shown relative to your parent job: with `parent_job = "team"`, `team/app/build` appears as `app/build`, with folders separated by a grey `›` (`app › build`). A job outside the parent keeps its full name. Each job shows a badge for its last build. Multibranch projects appear as one job per branch. Lists have three aligned columns titled **Pipeline**, **Branch** and **Status**; branch names are decoded (`feature/login`, not `feature%2Flogin`). The Run Monitor and trigger screens show a branch as `digital-ui › feature/login`.

When a parent job is set, the Collections screens and the Run Monitor name it in their titles, for example `Collections · team` and `Run Monitor · team · Ops`.

Use it to browse and filter. Collections are where you act on jobs.

## Collections

A **Collection** is a named, ordered group of jobs you pick from the catalog. Collections nest like folders, to any depth: a folder holds jobs, sub-folders or both, and a job can be in several folders. The top level holds only folders. A folder's **path** is its names joined with `/` (`backend/develop`); names are unique among siblings (letter case ignored) and cannot contain `/`.

The Collections screen is one tree. Folders show a `▸` when closed and a `▾` when open, with how many folders and jobs they hold; under an open folder come its sub-folders, then its own jobs with their last status (`MISSING` for a job that is gone from Jenkins). The rows are columns under `Name`, `Branch` and `Status` titles that stay put as folders open and close: the folder counts sit in the Branch column, a job's branch there too, and the status badge in the Status column. Every folder starts closed, and the screen remembers what you opened until you quit. `Enter` goes into a folder so the screen shows only what it holds, under a breadcrumb title; `Esc` steps back out one level. `/` filters: matching folders and jobs are shown with the folders that lead to them.

A folder's Run Monitor and Trigger cover its whole subtree (its jobs and those of every folder below it, each once), and `jenktui backend/develop` opens that folder's monitor right after login. Builds you trigger from jobs that no single folder holds together go to a "Selection" monitor.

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

The picker works like the catalog: filter, tick with `Space`, press `Enter` to save. When you edit an existing Collection, its current members are already ticked.

### Missing jobs

If a job in a Collection no longer exists in Jenkins, because it was renamed or deleted, it stays in the Collection with a **missing** badge. It is skipped when you trigger, and jenktui never removes it silently. Press `x` on it to remove it.

## Triggering

Press `t` in a Collection.

**One job**

- A job without parameters asks for a one-key confirmation.
- A parameterized job shows a form prefilled with the job's defaults, then a summary to confirm.

**Several jobs**

jenktui asks for the parameters in this order, so you never type the same value twice:

1. **Shared parameters.** If every selected job has a parameter with the same name and type, such as `BRANCH`, you enter it once and it applies to all of them. A choice parameter only counts as shared if the jobs offer the same choices.
2. **Each job's own parameters.** The rest, one job at a time. Here you can also change a shared value for just that job.
3. **Summary.** A list of exactly what each job will receive. Passwords show as `••••`.
4. **Confirm.** All jobs are triggered. If one fails to start, the others still go ahead.

Which value does a job get? Your per-job change wins. If you made none, the shared value is used. If you left that empty too, the job's own default is used.

If the selected jobs have different defaults for a shared parameter, the field shows `(differs)`. Leave it empty and each job keeps its own default.

A job whose parameters cannot be loaded is left out of the trigger, and a banner tells you why.

Passwords are never saved to disk or shown in error messages.

### Presets

A preset is a named set of parameter values for a job, such as "staging deploy" or "hotfix", so you do not retype them.

- **Choose.** When a job you trigger has presets, a `Preset` step comes before the forms. The rows are numbered: `0` is `No preset (start from the defaults)` and `1`-`9` are the presets by name (later ones have no number). Press a number to choose at once, or move with `↑`/`↓` and press `Enter`. The cursor starts on the preset you used last for these jobs. Choosing a preset opens the summary with its values filled in; check them, press `e` to edit a job, or go back to see the forms holding them. `Esc` on the first form returns to the step.
- **Preview.** Under the list, the highlighted preset's values are shown, only those that differ from the job's defaults (grouped by job when you trigger several). A password shows as `(asked when triggering)`. `(no longer a parameter)` and `(no longer a choice)` mark values the job no longer accepts, and `(same as defaults)` means the preset changes nothing.
- **Several jobs.** One name can cover several jobs when you trigger them together. The step shows how many of the jobs have it (`2 of 3 jobs`); a job without it keeps its defaults. A name never groups jobs otherwise: presets with the same name on different jobs are separate.
- **Save.** On the summary press `s`, type a name (up to 40 characters; letter case is ignored) and press `Enter`. If you applied a preset, its name is already filled in, so updating it is `s`, `Enter`. While the name matches an existing preset the footer says `replaces "<name>" for <job>` (or `for N jobs`). The values of every job with parameters are saved under that name. `Esc` cancels.
- **Rename.** On the step press `r` on a preset, edit the name and press `Enter`. Only the jobs shown are renamed; a name one of them already uses is refused. Changing only the letter case is allowed.
- **Delete.** On the step press `d` on a preset, then `y` to delete it for the jobs shown or `n` to cancel.
- **Jump.** `Ctrl+P` lists every preset as `<job> ▸ <preset>`, after the Collections and before the jobs. Choosing one opens that job's summary with the values filled in; the run goes to the Selection Run Monitor. `Esc` goes back to the form, and again to where you were.
- **Presets screen.** Menu, `Presets` is a tree like Collections: each preset name is a row (`N jobs`, the same name on several jobs is one row) that opens with `→` onto its jobs. A job row shows the preset's values under the list, the same preview as the step. `t` triggers (summary first): on a job, that job with the preset applied; on a preset, all its jobs together. `e` edits one job's values in its parameter form (`Enter` on the last field saves, `Esc` cancels; passwords are never shown or saved). `r` renames: on a preset for all its jobs, on a job only that job's preset. `d` removes a job from the preset, or deletes the whole preset on a preset row; removing the last job removes the preset. You cannot add a job to a preset. `Space` selects jobs (or a whole preset) for one delete, `/` filters on preset and job name. Jobs that no longer exist are marked `MISSING` and can only be removed.
- **Passwords** are never saved. After you apply a preset the summary reminds you to enter them (`e` with several jobs, or go back with `n`/`Esc` with one).
- **Values that no longer fit.** A parameter the job no longer has is ignored. A choice that is no longer offered keeps the job's default, and the summary says so.
- **Rerun** from the Run Monitor does not offer presets; it uses the build's own values.

Presets belong to a job, not to a folder, and are stored in [presets.toml](Configuration#presetstoml). Each use is remembered there so the step can start on your last one.

## Run Monitor

Each Collection has its own **Run Monitor**, opened with `m`. It shows the **latest build of every job** in the Collection, not only the builds you just triggered.

You can also reach it from outside the Collection:

- `jenktui <collection>` opens that Collection's Run Monitor right after you log in, skipping the menu. The name's letter case does not matter, and flags such as `--version` go before it. An unknown name shows the menu with a notice. `Esc` in the monitor goes back to the menu.
- `Ctrl+P` on any screen after login opens a jump list. `Enter` on a Collection opens its Run Monitor.

### The list

- **Successful jobs are hidden** when you open it, so you see what needs attention: failed, unstable, aborted, running, queued, never built, and missing jobs. Press `s` to show or hide the successful ones. The header says how many are hidden and how many remain.
- **Pipeline jobs** that are running, and finished builds that did not succeed (failed, unstable, aborted), can show a **Stage Graph** (below) under their row. A `+` in front of the job name marks such a job. Press `→` to open its graph (the marker turns to `-`) and `←` to close it. Every job starts closed, several can be open at once, and a new build of the same job starts closed again. A closed running build shows a muted summary in the Note column, `Test · 2 of 5` (the running stage, and the position of the first running top-level stage among all of them); an open one shows its graph instead. The summary is skipped while a poll error is shown. A failed build's stages are fetched the first time you open it. When a running build finishes successfully its marker and graph go away (successful builds keep no stages); a failed one stays open. Queued builds, successful builds and jobs without stage information have no marker. The `+`/`-` is plain text on purpose: the `▸` at the start of the row is the cursor.
- **Columns:** each row is `Status`, `Pipeline`, `Build`, `Duration`, `Age`, `History` and `Note`, under a grey title row, and the columns start at the same place on every row. Build, Duration and Age are right-aligned; a cell with nothing to show (a queued build has no number, a build that never started has no age) stays blank. The note, which can be long, is last. When the terminal is narrow the note is cut with `…` first, then the history dots are hidden, then the pipeline name shrinks.
- **Progress:** a running build shows its elapsed time against Jenkins' estimate, `1m36s / ~4m`, and `4m12s (over)` once it overruns. Without an estimate you see the elapsed time only.
- **Started ago:** a finished build shows when it started: `just now`, `2m ago`, `3h ago`, `yesterday`, `5d ago`.
- **History dots:** the History column shows the job's last five results, newest on the right. `●` success, `✕` failure, `◐` unstable, `○` aborted or not built, `◌` running. The glyphs differ, so the dots read without colour.
- **Next failure:** `f` moves the cursor to the next failed or unstable job.
- **Refresh:** statuses update automatically, running or queued jobs every 3 seconds and the rest every 30 seconds. Press `R` to refresh everything now. The header shows a spinner for the first load and for `R`, not for the automatic polls.
- **After a trigger,** the monitor opens with the new builds added. They stay visible while queued or running and drop out of the list if they finish successfully (press `s` to see them).
- **Leaving** with `Esc` keeps its state for the session, and builds keep running on Jenkins. Reopen it with `m`.

Monitor state is not saved when you quit jenktui.

### The Stage Graph

An opened build's stages are drawn vertically, one node per stage with a line between them, in the style of Blue Ocean:

```
▸ ● RUNNING  shop/api   #412  1m36s / ~4m
    ●─ Provision        12s
    │
    ◉─ Test             1m02s
    ├─ ✔ unit           20s
    ├─ ⟳ integration    42s
    │  ✔ setup          14s
    │  ⟳ run            28s
    └─ ✔ lint           12s
    │
    ○─ Deploy
```

- **Nodes and colours:** `●` finished and successful (green), `◉` running (blue), `○` waiting (grey), `✘` failed (red), `●` unstable (yellow), `⏸` paused for input (yellow, with "waiting for input" beside it), `⊘` aborted or skipped (grey), `?` unknown. The line between two stages takes the colour of the stage above it, so the finished part reads green. Nothing is animated, and without colour (`NO_COLOR`) the shapes alone tell the states apart.
- **Parallel branches** are listed under their stage, one per line (`├─`, the last `└─`) with a state icon: `✔ ⟳ ○ ✘ ⏸ ⊘ ⚠`. They are never drawn side by side, so the graph fits any terminal. Stages in a row inside one branch (a chain) are listed under the branch, one level deeper, and stages nested inside a stage (declarative sequential stages) are listed under it the same way.
- **Many branches:** a parallel stage with more than 6 branches shows every running, failed, unstable and paused branch, and folds the successful ones into one line, `✔ 8 more succeeded`. Aborted and waiting branches stay visible. The details view never folds.
- **Durations** sit in a right-aligned column: the final time for a finished stage, the elapsed time for a running one, nothing for a waiting one. On a narrow terminal the durations are dropped before any name is cut.
- **Tall graphs:** if the graph does not fit, the lines between stages are dropped first, then the list scrolls by line, keeping the row under the cursor in view (and, when it is open, following its first running line). There is no scroll key.
- **Details** (`Enter`) draws the same graph. `↑`/`↓` move over stages, branches, nested stages and chain rows (not the connecting lines), `l` opens the log of the highlighted one. When the graph does not fit the screen the connecting lines are dropped first (one line per stage), then it scrolls around the marker, with a grey `↑ 3 more` or `↓ 7 more` line at an edge that hides stages.

#### Parallel branches need a plugin

Jenkins' own stage data does not say which stages run in parallel. jenktui asks, in order, the **Pipeline Graph View** plugin, then the **Blue Ocean** plugin, and uses the first that answers (it remembers the answer until you quit). With neither plugin installed the stages are a flat list and jenktui never guesses at parallelism. Install Pipeline Graph View on the Jenkins server to get branches.

### Details

Press `Enter` on a job for the build's details. They show:

- why the build started (for example `Started by user alice`, as Jenkins words it) and up to five commits (`a1b2c3d author: message`, then `… and N more commits`);
- for a finished build with a test report, `3 failed · 812 passed · 4 skipped`;
- the stages with their durations, as the Stage Graph. On a failed build the marker starts on the first failed stage (its first failed parallel branch, if it has them), on an unstable build on the first unstable one, until you move it.

`↑`/`↓` move between stages, branches and steps. `Esc` returns to the list.

**Test report.** Press `t` to list the failed tests (`class.name`, prefixed with `[cell]` for a matrix build). `Enter` shows the highlighted test's error and stack trace; `Esc` steps back. A build without a report says so.

**Logs.** `l` opens the log of the highlighted stage or step (a stage shows its steps' output together); on a failed build it opens scrolled to the end. `L` opens the whole build's **console log**. The log is a modal with line numbers. It follows new output while the build runs; scrolling up pauses following and `G` resumes it.

- `:` jumps to a line number. `/` finds text with the same wildcards as the filter (`*` any text, `_` one character, `\*` and `\_` literal, case-insensitive) and highlights the matches; `n` and `N` go to the next and previous one.
- Error lines (`ERROR`, `FAILED`, `FAILURE`, `...Exception`, `Caused by:`, `npm ERR!`, `error:`, `Error:`, `--- FAIL:`) are drawn in the failure colour. `e` and `E` jump to the next and previous one, and the footer shows `error 3/7` (counted over the last 10,000 lines kept in the view).
- `w` wraps long lines onto further rows. Line numbers stay on the first row.
- `S` saves the log to `<job>-<n>.log` in the directory you started jenktui in. A whole-build log is fetched again in full, not just the 10,000 lines in the view; a stage or step log saves what is shown. A `/` in the job name becomes `_`, the file is readable by you only, an existing file is never overwritten (a `-1`, `-2` is added), and the footer shows the path.
- `Esc` returns to the details.

### Abort and rerun

- **Abort.** `X` on a running build, or on a queued item, asks `Abort api/deploy #57?`. `y` stops it (a queued item is cancelled), `n` or `Esc` leaves it. The monitor then refreshes at once. If Jenkins refuses, the monitor says why, for example `not allowed to abort`.
- **Rerun.** `r` on a running or finished build opens the trigger form with that build's parameters filled in. Password parameters cannot be read back, so you are asked for them again. A parameter the job no longer defines is dropped, and a new one keeps its default. A job without parameters just asks `y` / `n`. Confirming adds the new build to the same monitor; `Esc` returns to it unchanged.

### Open and copy

`o` opens the highlighted build in your browser, or the job if it has no build yet. `y` copies the same URL. In the console log, `o` opens the build and `y` copies the current line (the current match, error or go-to target if there is one). The URL is built from your `jenkins_url`. The result shows briefly in the header, or in the log's footer.

`y` uses the system clipboard tool (`pbcopy`, `wl-copy`, `xclip`, `clip.exe`). If none works it asks the terminal to set the clipboard (OSC 52, or tmux's own buffer inside tmux) and says `sent to terminal clipboard`, because the terminal may still ignore it. See [Troubleshooting](Troubleshooting#copy-and-open).

### Notifications

When a build that the monitor saw queued or running finishes, it rings the terminal bell and sends a desktop notification such as `FAILED api/deploy #57` (`SUCCESS`, `UNSTABLE` or `ABORTED` otherwise). By default only failed and unstable builds notify; the `notify` setting in [Configuration](Configuration) changes that.

- Builds that were already finished when the monitor loaded do not notify, and each build notifies once.
- Notifications fire only while that monitor is on screen. Leaving it, or covering it with the Ctrl+P jump list or a rerun form, stops its polling. A build that finishes while the monitor is left or covered never notifies. Keep jenktui open on the monitor, for example in a tmux pane or a spare window.
- macOS uses `osascript`, Linux uses `notify-send`. Windows gets the bell only.

## Overview

**Overview** on the main menu lists every Collection with how many of its jobs failed or are unstable, are running or are queued, plus any `missing` or `unreadable`, one aligned column per status (`8 jobs`, `3 failed`, `1 running`). A status that is zero everywhere gets no column, and a zero count is left blank. It refreshes every 30 seconds and with `R`. `Enter` opens that Collection's Run Monitor, `Esc` goes back.
