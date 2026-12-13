# Exploring the desktop app at random

For [checking the desktop app with random actions and properties](https://github.com/endqwerty/ebook-manager/issues/149).
It serves the project rule that [users never see a crash](../../AGENTS.md#crashes-users-never-see-one)
and the requirements that every action works from the keyboard and that the
shelf shows books by their spines ([LIB-28 and LIB-29](../requirements/01-library.md)).

## Problem

The smoke and scale checks in `apps/desktop/tests/` follow paths someone wrote
down. The bugs that slipped past them came from orders nobody wrote down:

- Escape from a search that the read thread had opened but the shelf had not
  shown yet, while scrolled to books that had not loaded, left the arrow keys
  dead ([#138](https://github.com/endqwerty/ebook-manager/issues/138)).
- Destroying the library window while a book opened freed a pixmap that was
  never made, and an X error ended the app
  ([#140](https://github.com/endqwerty/ebook-manager/issues/140)).
- On GTK 4.24 the Menu key opens nothing on a spine focused after imports
  ([#150](https://github.com/endqwerty/ebook-manager/issues/150)).

Each needed two or three things to happen in a particular order. A person
writing tests rarely thinks of that order. A program trying many orders
will.

## Goals

- Take long runs of seeded random actions against the real app, the way a
  person with a keyboard and mouse would, and check after every action that
  nothing has gone wrong.
- Name what "wrong" means as properties a script can check, each with the
  evidence it reads.
- Save every failure so it can be read and run again: the seed, the actions
  with their timings, a screenshot and the app's output.
- Find #138 on the commit before its fix within the run's time limit. That is
  the acceptance check for the first version.
- Run on a schedule in CI and on demand on a developer's machine, without
  crash notices on the desktop.

## Non-goals

- Replacing the scripted checks. They stay the gate for every pull request.
- Checking that results are right in detail, such as sort order or metadata.
  The scripted checks and unit tests own that. The explorer checks things
  that must hold whatever the reader did.
- The macOS app. The same idea applies, but it needs its own driver
  (Accessibility and XCUITest), and is a later issue.
- Exploring the reader's page contents. The reader is a web view, and its
  page is covered by `apps/desktop/tests/view.rs`. The explorer treats the
  reader window as one more window with keys and buttons.
- Shrinking a failure to its shortest sequence in the first version. See
  [Later](#later).

## How a run works

`apps/desktop/tests/explore.py` builds on `smoke.py`, which already starts the
app under a private X server and a private D-Bus session, reads the screen
through AT-SPI and acts with `xdotool`. A run:

1. Makes a library in a fresh `mktemp -d` home: a generated catalogue of
   about 5,000 books from the `fixture` binary, plus a handful of real EPUBs
   copied in by import. They include one that cannot be opened, one with a
   locked scheme and one with a long chapter, so the reader paths are
   reachable.
2. Starts the app with the test switches that widen timing gaps.
   `EBOOK_BROWSE_OPEN_DELAY_MS` already holds each opened view. The first
   version adds `EBOOK_BROWSE_PAGE_DELAY_MS` beside it in
   `apps/desktop/src/browse/worker.rs`, to hold each page the same way. A run
   picks each delay from its seed: none, short or long, so the gaps that hid
   #138 are open often, but not always.
3. Repeats until the step or time limit: reads what is on screen, picks an
   action that fits it, acts, waits for the app to go idle or 2 seconds, and
   checks the properties.
4. Stops at the first property that fails, saves the record, and ends the app.

### Choosing an action

The driver reads which windows are open (library, reader, import report,
dialogs, file chooser) and which has focus, then picks from the actions that
make sense there. Weights are fixed in the script, so a seed always gives the
same choices for the same screens.

| Where | Actions |
|---|---|
| Library | Arrow keys, Home, End, Page Up and Down, Return, Escape, Menu, Ctrl+A, Ctrl+Shift+A, Ctrl+1 to Ctrl+4 (views), Ctrl+F and typed words, the wheel over the books, a click on a book or on empty space, Ctrl+D (export), Ctrl+Shift+O (import a folder), resize the window |
| Reader | Arrow keys, Page Up and Down, Space, Home, End, the contents, text settings, Back to library, the close button |
| Dialog or menu | Its buttons, Escape, Return, Tab |
| File chooser | A prepared folder of EPUBs, an empty folder, cancel |
| Anywhere, rarely | Destroy the focused window from outside with `xdotool windowclose`, as a window manager would |

Typed words come from the generated titles, so a search sometimes matches
nothing, sometimes one book and sometimes thousands. When an action ends the
app on purpose (destroying the library window), the run checks that it ended
cleanly and starts it again on the same library.

### Properties

Each is checked after every action. "The app" means the desktop process and
the helper and web processes it started.

| Property | Evidence |
|---|---|
| No crash | `coredumpctl list` gains no record for an app process, and the app did not end by a signal |
| Ends only when asked | The app is running, or it exited 0 after the run closed or destroyed the library window |
| No X error and no GTK critical | Nothing new in the app's output matches the patterns in `smoke.check_diagnostics`, with its allow-list |
| Keys reach the books | When the library window is active and nothing else in it has focus, a book has keyboard focus within 2 seconds, or the view says it has no books |
| Focus is visible | The focused book's bounds lie inside the scrolled area, after the app goes idle |
| The count matches | The count label agrees with the library's catalogue for the current search, read from SQLite with a read-only connection |
| Nothing left behind | No reader web process outlives its reader window by more than 10 seconds, and no helper outlives the app |

A property that cannot be read, because AT-SPI times out or the screen is
mid-change, is read again until the 2-second idle limit, then counts as a
failure of "the app goes idle". That keeps a slow read from passing silently.

### Records

A failure writes a folder named by run and seed:

- `actions.jsonl`: one line per action with its name, arguments, the window it
  was sent to, and the time since the run began.
- `screen.png`: a screenshot of the private display after the failing action.
- `app-stderr.log`: the app's output.
- `failure.json`: the property, its evidence and the last 20 actions.

`explore.py --replay <folder>` starts a fresh library with the same seed and
delays, and sends the same actions at the same times. A timing bug may not
come back on replay, so the replay reports whether the property failed again.
The record is evidence either way.

## Where it runs

- **On a developer's machine:** `apps/desktop/tests/explore.py <binary>
  <fixture> --minutes 10 --seed <n>`, always inside the private session. Per
  the crash rule, it counts `coredumpctl` lines before and after, and a run
  that adds one stops and says so. The explorer destroys windows on purpose,
  so a desktop that would show crash notices for the app never sees its
  windows: they live on the private display.
- **In CI:** a new workflow, `explore.yml`, runs daily on `main` and on
  demand, on GitHub's Ubuntu runner, for 20 minutes, with the seed taken from
  the run number. It uploads failure records as a private artifact kept 7
  days. It does not run on pull requests: its result depends on the seed, and
  a pull request's gate should not.

### Reporting

Mainworthy's exploration intake accepts Bombadil's browser searches only. The
explorer reports the way Mainworthy's own Bombadil job does: a JUnit file
with one test case per property, failed when that property failed. It goes
to a separate Mainworthy project, so a red exploration does not hold the
`ebook-manager` gate. When the project's URL, name and token are not set, the
step reports nothing and says so. Creating that project and its pipeline
token needs an instance admin. That is the one step this design leaves to the
operator.

## What could show this is wrong

- **The acceptance check.** On `1d42b0a`, the last `main` before the #138
  fix, ten 10-minute runs with seeds 1 to 10 should find "keys reach the
  books" failing at least once. If none do, the action weights or the delays
  are wrong, and they are tuned before anything else is built on them.
- **Noise.** If more than one run in ten on current `main` fails a property
  that a person then finds is not a bug, the property's evidence is too weak
  and is fixed before the daily job is turned on. A noisy explorer gets
  ignored.
- **Cost.** If a 20-minute run reaches fewer than 1,000 actions on the CI
  runner, the idle wait is too long and the explorer covers too little to be
  worth a daily job.

## Later

- Shrinking: replay shorter prefixes and drop actions one at a time while the
  property still fails, as delta debugging does, to hand a person the
  shortest record.
- The macOS app, through its own driver.
- Property tests for the Rust core with `proptest`, such as recovery after an
  interrupted publication and browse ranks after random edits. They are
  cheaper than the explorer and can run on every pull request.
- Reporting through Mainworthy's exploration intake, if it gains a format for
  desktop walks.
