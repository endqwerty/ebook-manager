# Exploring the desktop app at random

For [checking the desktop app with random actions and properties](https://github.com/endqwerty/ebook-manager/issues/149).
It serves the project rule that [users never see a crash](../../AGENTS.md#crashes-users-never-see-one)
and the requirements that every action works from the keyboard and that the
shelf shows books by their spines ([LIB-28 and LIB-29](../requirements/01-library.md)).

## Problem

The smoke and scale checks in `apps/desktop/tests/` follow paths someone wrote
down. Two bugs that slipped past them came from orders nobody wrote down:

- Escape from a search that the read thread had opened but the shelf had not
  shown yet, while scrolled to books that had not loaded, left the arrow keys
  dead ([#138](https://github.com/endqwerty/ebook-manager/issues/138)).
- Destroying the library window while a book opened freed a pixmap that was
  never made, and an X error ended the app
  ([#140](https://github.com/endqwerty/ebook-manager/issues/140)).

Each needed two or three things in a particular order and, for #138, inside a
gap of a fraction of a second. A program that tries many orders, and that is
told where the gaps are, finds them more often than a person writing tests.

## Goals

- Take long runs of seeded random actions against the real app, the way a
  person with a keyboard and mouse would, and check after each one that
  nothing has gone wrong.
- Name what "wrong" means as properties a script can check without false
  failures on current `main`, each with the evidence it reads.
- Save every failure so it can be read and run again.
- Find #138 when its fix is reverted, within the run's time limit. That is
  the acceptance check for the first version.
- Run on a schedule in CI, where a crash raises no notice on anyone's desktop.

## Non-goals

- Replacing the scripted checks. They stay the gate for every pull request.
- Checking that results are right in detail, such as sort order, search
  matches or the book count. The scripted checks and unit tests own that.
- Bugs that need a newer GTK than CI's Ubuntu has.
  [#150](https://github.com/endqwerty/ebook-manager/issues/150), the Menu key
  on GTK 4.24, is one: the explorer checks that Menu opens a menu, but on CI's
  GTK it will not see that bug.
- Destroying windows other than the library window. Only that case has a
  specified outcome (the app saves the place and ends with status 0).
- The macOS app, the reader's page contents (covered by
  `apps/desktop/tests/view.rs`), and shrinking a failure to its shortest
  sequence. See [Later](#later).

## Pieces

| File | What it holds |
|---|---|
| `apps/desktop/tests/explore.py` | The driver: library setup, screen reading, action choice, properties, records, `--replay` |
| `apps/desktop/tests/explore/escape-unloaded.jsonl` | A hand-written record of the #138 sequence, the first thing replayed |
| `.github/workflows/explore.yml` | The daily job |
| `apps/desktop/README.md` | A section on running and reading the explorer |

The driver builds on `smoke.py`: `private_session` and `desktop` for the
private X server and D-Bus session at 1100×800, `environment` and
`launch_app` to start the app, `walk` and `find` to read AT-SPI, `xd`, `key`
and `type_text` to act, and `expected_output` and `check_diagnostics` for the
app's output. It does not copy those files' comment style.

The app needs no new test switch. `EBOOK_BROWSE_OPEN_DELAY_MS`, added with
the #138 fix, already holds each opened view on the read thread and prints
`browse-open-delay` when it starts holding one. A page delay is left out on
purpose: pages of a replaced view already come back empty, and holding every
page on the only read thread slows every search without opening the gap #138
needs.

## A run

1. **Library.** In a fresh `mktemp -d` home, the `fixture` binary makes a
   catalogue of 5,000 books. The run then imports, through the file chooser,
   the EPUBs `smoke.py` already builds: a readable one, one that cannot be
   opened and the locked ones. Exports go to a separate empty folder, never
   the import folder.
2. **Delay.** The seed picks the open delay for the whole run: none (a third
   of runs), 600 ms, or 6,000 ms. The long one outlasts two actions, so an
   action can land inside the gap and a second one after it.
3. **Steps.** Until the step or time limit: read the screen, pick an action,
   send it, wait for the screen to settle, check the properties.
4. **A failure** writes a record. If it matches a known open bug, the run
   restarts the app on the same library and goes on. Otherwise it stops.

### Reading the screen

The driver asks `xdotool getactivewindow` which window is active and maps its
title and AT-SPI role to one of: library, search open in the library, reader,
dialog, menu, file chooser. A search is open when the library's search entry
has focus or its text is not empty.

The screen has **settled** when two full AT-SPI reads 100 ms apart give the
same focused element, the same open windows and the same names on the
visible cells, or after 2 seconds. The driver never waits for the read
thread. A run whose screen does not settle within 2 seconds three steps in a
row fails "the screen settles", because a screen that keeps changing hides
other failures.

### Choosing an action

A seeded `random.Random` picks from the actions for the current screen, with
weights that depend on that screen. The weights favour the orders that are
rare by chance:

| Screen | Actions, with heavier ones first |
|---|---|
| Search open | Escape (heavy), a wheel burst (heavy), typing more, Down, Return |
| Library | Typing a word (opens the search), a wheel burst, Ctrl+Shift+A, arrows, Home, End, Page Up and Down, Return, Menu, Ctrl+A, Ctrl+1 to Ctrl+4, a click on a book, Ctrl+D, Ctrl+Shift+O, F2, Ctrl+W, a window resize, destroying the window (rare) |
| Reader | Arrows, Page Up and Down, Space, Home, End, the contents, the text settings, Back to library, the close button |
| Dialog or menu | Its buttons, Escape, Return, Tab |
| File chooser | The import folder, the export folder, an empty folder, cancel |

A **wheel burst** is 1, 5, 40 or 80 notches sent 5 ms apart over the books.
Large bursts reach books that have not loaded. **Typed words** are ASCII
words from the fixture's titles, or a nonsense word that matches nothing, so
`xdotool` needs no key remapping.

Before the first app run, `explore.py --simulate` walks the same chooser over
abstract screens to predict how often a run of a given length meets the #138
order: shelf view, no single selected book, a search opened, a burst and
Escape inside one long delay. The weights are tuned until ten runs are
expected to meet it at least five times.

### Properties

| Property | When it is checked | Evidence |
|---|---|---|
| No crash | After every step | No new `coredumpctl` record for the app, its helper or its web processes, and the app did not end by a signal |
| Ends only when asked | After every step | The app is running, or it exited 0 right after Ctrl+W, Ctrl+Q or destroying the library window |
| No X error and no GTK critical | After every step | Nothing new in the app's output fails `smoke.check_diagnostics`. Each window destruction runs inside `expected_output` for GDK's destroyed-window warning |
| Keys reach the books | After a step that leaves the library active with the search closed, when no book cell shows focus | The driver presses Home and records it as a step. A book cell must show focus within 2 seconds, unless the view says it has no books |
| Focus is visible | After an arrow, Home, End or Page key in the grid, list or table view | The focused book's bounds lie inside the scrolled area |
| Menu opens a menu | After Menu with a book focused | A menu appears within 2 seconds |
| Nothing left behind | After every step | No reader web process outlives its reader window by more than 10 seconds, and no helper outlives the app |
| The screen settles | After every step | See [Reading the screen](#reading-the-screen) |

"Keys reach the books" presses a key rather than reading focus alone. After a
long wheel scroll, the shelf moves focus to its canvas and keeps the book it
came from, and the keys still work. #138 left the same canvas focus with no
book kept. AT-SPI shows both as no focused cell, so only a key press tells
them apart.

The book count is not a property. A view keeps the count it opened with,
refreshes at most once a second and lags further behind during an import.
Matching it would mean repeating the app's search in the driver.

### Records

A failure writes a folder named by seed and step:

- `actions.jsonl`: one line per step, with what `xdotool` was sent (keys,
  text, or a click or wheel at a point relative to the window), the window it
  went to by role and title, the screen it was chosen on, and the time since
  the library window first appeared.
- `screen.png`: a screenshot of the private display after the failing step.
- `app-stderr.log`: the app's output.
- `failure.json`: the property, its evidence, the seed, the open delay and
  the last 20 steps.

`explore.py --replay <folder or .jsonl>` builds a fresh library with the same
seed and delay and sends the same inputs at the same times after the library
window appears. A timing bug may not come back on replay, so the replay
reports whether the property failed again.

### Known bugs

`explore/known.json` lists open bugs by issue number, property and a pattern
in the evidence. A failure that matches one is recorded and counted, and the
run restarts the app and goes on, so one known bug does not end every daily
run at the same step. An entry is removed when its issue closes.

## Where it runs

**In CI.** `explore.yml` runs daily on `main` and on demand, on GitHub's
Ubuntu runner, for 20 minutes, with the seed taken from the run number. It
installs `check.yml`'s packages plus `systemd-coredump`, so crashes of every
process are recorded. It builds the app with `make install` and the fixture
with `cargo build --release --locked -p ebook-library --features fixture --bin
fixture`, as `check.yml` does. It uploads failure records as an artifact kept
7 days. The records hold only generated books, so they are safe in a public
repository. It does not run on pull requests: its result depends on the seed.

**On a developer's machine, only replays.** A crash raises a notice from the
host's core-dump handler whatever display the app drew on, and the project's
crash rule rules out loops that may crash on the desktop. So `explore.py`
runs a random search only when `CI` is set. Locally it replays one record at
a time, which counts as a single probe under that rule, and it counts
`coredumpctl` lines before and after.

### Reporting

Mainworthy's exploration intake accepts browser searches only. The job writes
a JUnit file with one test case per property, failed when the property
failed and not matched as known, and reports it with `mainworthy report`. It
does not read a gate. It reports to a separate Mainworthy project, so a red
exploration does not hold the `ebook-manager` gate, using repository
variables `MAINWORTHY_EXPLORE_URL` and `MAINWORTHY_EXPLORE_PROJECT` and secret
`MAINWORTHY_EXPLORE_TOKEN`. When any is missing, the step reports nothing and
says so. Creating that project and its pipeline token needs an instance
admin. When it is created, its expiry date goes in AGENTS.md beside the
existing token's.

## Checking the design

In order, each before the next is built:

1. **The record replays.** On current `main` with only the `focus_books`
   change from [#155](https://github.com/endqwerty/ebook-manager/pull/155)
   reverted, replaying `explore/escape-unloaded.jsonl` with a 6,000 ms delay
   fails "keys reach the books" in 3 of 3 replays. On current `main` it passes
   3 of 3. This proves the inputs, records, delay and property before any
   randomness.
2. **The simulation.** `--simulate` predicts the #138 order at least five
   times in ten 10-minute runs.
3. **The acceptance check.** On the same reverted build in CI, ten 10-minute
   runs with seeds 1 to 10 find "keys reach the books" failing at least once.
   If none do, the weights or the delay are wrong, and they are tuned before
   the daily job is turned on.
4. **Noise.** Ten runs on current `main` raise no failure that a person then
   finds is not a bug. A noisy explorer gets ignored.
5. **Cost.** A 20-minute run reaches at least 600 steps on the CI runner. If
   it reaches fewer, the settle wait is too long for the explorer to cover
   enough.

## Later

- Shrinking: replay shorter prefixes and drop steps one at a time while the
  property still fails, to hand a person the shortest record.
- Destroying the reader, dialogs and the file chooser, once their outcome is
  specified.
- An app test switch that turns fatal signals into an ordinary exit, as the
  reader helper does, so random searches can also run locally.
- The macOS app, through its own driver.
- Property tests for the Rust core with `proptest`, such as recovery after an
  interrupted publication and browse ranks after random edits. They are
  cheaper than the explorer and can run on every pull request.
