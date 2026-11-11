# Filtering

jenktui has three filters. They work in the Job Catalog and in the Collection picker, and they combine.

## Text filter

Press `/` in any list and type. A job matches if the text appears **anywhere in its full path**, ignoring case, including the parent job's part even though it is not shown. `app` finds `team/app/build`.

These characters have a special meaning:

| Type | Matches | Example |
|---|---|---|
| `*` | any run of characters, including none | `team*build` matches `team/app/build` |
| `_` | exactly one character | `my_job` matches `my_job` and `myXjob` |
| `\*` `\_` `\\` | a literal `*`, `_` or `\` | `my\_job` matches only `my_job` |

Everything else is literal, so characters like `(` and `.` need no escaping. Job names containing `_` are common. If you want only the underscore, escape it as `\_`.

While the filter box has the cursor, every key you type goes into it, including spaces.

- `↓` or `Enter` moves into the list. The filter stays applied, and `Space` now selects jobs.
- `↑` on the first row goes back to the filter box so you can edit it.
- `Esc` inside the filter box clears the text.

## Status filter

Press `s` in the list to cycle through the statuses present: **failed**, **running**, **queued**, **success**, **unknown**, **missing**, then off. A tag in the filter row shows the active status. It combines with the text filter, for example failed jobs under `team*`.

Jobs that have never built count as **unknown**. Collection members that no longer exist count as **missing**. In the filter box, `s` is just a letter, so move into the list first.

Selections are kept when filters change. `a` selects everything currently visible, so `s` to *failed* and then `a` selects every failed job.

## Branch Filter

A Multibranch project has one job for every Git branch, which can bury the few branches you care about. The **Branch Filter** keeps only the branches that match a list of patterns you choose.

```toml
branch_filter = ["main", "release/*"]
```

This keeps the `main` branch and every branch that starts with `release/`, and hides the rest.

**How a pattern matches**

| Pattern | Matches | Does not match |
|---|---|---|
| `main` | `main` | `Main`, `main2` |
| `release/*` | `release/1.2`, `release/1.2/hotfix` | `releases/1.2` |
| `feature/*` | `feature/login` | `bugfix/login` |
| `v?` | `v1`, `vX` | `v10` |
| `[a-c]*` | `alpha`, `bugfix`, `chore` | `develop` |

Patterns are **case-sensitive** and are matched against the branch name as you know it (`feature/x`), not the encoded form Jenkins uses in URLs (`feature%2Fx`).

**What it affects**

- Only branches of Multibranch projects. Folders, ordinary jobs and standalone pipelines are never filtered.
- An empty list means "show every branch".
- A project with no matching branch shows a dim row, `project (no matching branches)`, so you know something is hidden.
- It changes only what you browse and pick. Branches already in a Collection stay there.

In the catalog and the picker:

| Key | Action |
|---|---|
| `b` | Switch the Branch Filter on or off for this session |
| `B` | Edit the patterns: `a` adds one, `d` deletes the highlighted one, `Enter` or `Esc` closes |

Closing the editor after a change saves the patterns to `config.toml`. The on and off state is not saved; it starts on whenever patterns exist.
