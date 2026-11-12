# Collections and the Run Monitor

## Job Catalog

The **Job Catalog** lists every buildable job under your parent job, with folders expanded, as one flat list. Names are shown relative to your parent job: with `parent_job = "team"`, `team/app/build` appears as `app/build`, with folders separated by a grey `›` (`app › build`). A job outside the parent keeps its full name. Each job shows a badge for its last build. Multibranch projects appear as one job per branch. Lists have three aligned columns titled **Pipeline**, **Branch** and **Status**; branch names are decoded (`feature/login`, not `feature%2Flogin`). The Run Monitor and trigger screens show a branch as `digital-ui › feature/login`.

When a parent job is set, the Collections screens and the Run Monitor name it in their titles, for example `Collections · team` and `Run Monitor · team · Ops`.

Use it to browse and filter. Collections are where you act on jobs.

## Collections

A **Collection** is a named, ordered group of jobs you pick from the catalog.

**In the Collections list**

| Key | Action |
|---|---|
| `Enter` | Open the Collection |
| `n` | New Collection |
| `e` | Edit members |
| `r` | Rename |
| `d` | Delete (asks to confirm) |
| `m` | Open its Run Monitor |

**In an opened Collection**

| Key | Action |
|---|---|
| `Space` | Select a job |
| `Shift+↑` / `Shift+↓` | Reorder |
| `t` | Trigger the selected jobs, or the highlighted job if none are selected |
| `m` | Open the Run Monitor |
| `e` | Edit members in the picker |
| `x` | Remove a missing job |
| `R` | Refresh statuses |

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

## Run Monitor

Each Collection has its own **Run Monitor**, opened with `m`. It shows the **latest build of every job** in the Collection, not only the builds you just triggered.

- **Successful jobs are hidden** when you open it, so you see what needs attention: failed, unstable, aborted, running, queued, never built, and missing jobs. Press `s` to show or hide the successful ones. The header says how many are hidden and how many remain.
- **Pipeline jobs** show their stages as a row, for example `✔ Build → ✔ Test → ⟳ Deploy`, with parallel stages grouped. Other jobs show a status badge only.
- **Details:** press `Enter` on a job for build details, including stage durations. In the details, move to a stage or step with `↑`/`↓` and press `l` to read its log (a stage shows its steps' output together, a step just its own); `L` shows the whole build's **console log**. The log opens in a modal with line numbers. It follows new output while the build runs; scrolling up pauses following and `G` resumes it. `:` jumps to a line number, and `/` finds text with the same wildcards as the filter (`*` any text, `_` one character, `\*` and `\_` literal, case-insensitive); `n` and `N` go to the next and previous match. `Esc` returns to the details. `Esc` from the details returns to the list.
- **Refresh:** statuses update automatically, running or queued jobs every 3 seconds and the rest every 30 seconds. Press `R` to refresh everything now. A spinner shows while a refresh runs.
- **After a trigger,** the monitor opens with the new builds added. They stay visible while queued or running and drop out of the list if they finish successfully (press `s` to see them).
- **Leaving** with `Esc` keeps its state for the session, and builds keep running on Jenkins. Reopen it with `m`.

Monitor state is not saved when you quit jenktui.
