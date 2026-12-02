# tdui

A fast terminal UI for [Todoist](https://todoist.com). Browse your tasks by
view (Inbox, Today, Upcoming, All, plus tabs of your own), a project, or any
Todoist filter, then complete, edit, reschedule, reprioritise, move or delete
them, or read and add comments, all from the keyboard without leaving the
terminal.

![tdui showing a project's tasks, with priorities, labels, sub-tasks and due dates](screenshots/task-list.png)

It talks to the Todoist API directly and caches everything it fetches, so
it opens instantly with your last known tasks while a fresh copy loads in
the background. It also keeps itself up to date with changes you make on
your phone or in the web app (see [Background refresh](#background-refresh)).

**[Download the latest release](https://github.com/cnxguy/tdui-releases/releases/latest)**
for macOS, Windows or Linux: a single file, nothing else to install.

This repo holds the releases only; the source isn't public yet. tdui is
free to use, and isn't affiliated with or endorsed by Doist or Todoist.

## Features

- **Quick Add** (`a`, or `tdui add …` from the shell) with Todoist's
  natural-language syntax: dates, `p1`–`p4`, `#project`, `@label`. Typing `#`
  or `@` suggests matching projects and labels.
- **Filter or search** (`/`) with any Todoist filter (`today & #Work`,
  `p1 | @waiting`) or plain words. Project and label suggestions work here too,
  including after `(`, `!`, `&`, `|` and for `##project`. Typing a saved
  filter's name suggests it, and `tab` puts its query in to build on. `↓`
  lists recent searches to run again (`enter`) or change (`tab`).
- **Your own tabs** (`,`): add saved filters, labels or projects as tabs,
  hide Upcoming or All if you don't use them, and put the tabs in the order
  that suits you.
- **Command palette** (`ctrl+k` or `:`) for actions, views, projects, labels,
  saved filters (opened with their own sort and sections, as in Todoist) and
  themes.
- **Sub-tasks** (listed in date order, undated last), comments, labels,
  deadlines, moving between projects.
- **Change several tasks at once** (`m` to select each one): complete,
  reschedule, set a deadline or priority, edit labels, move or delete them
  together.
- **Undo a completion** (`u`), or pick from the last five you completed (`U`).
- **Postpone a recurring task** (`t`): back to today (keeping its time, even
  if that's passed), to tomorrow, next week, the next occurrence, or a date
  you type. Just this one moves; the repeat stays.
- **Priority groups** (`p`) or **section headings** (`h`), remembered per view.
  Section headings name the project too in views that span projects
  (`Home › Shopping`).
- **Hide later sub-tasks** (`f`, remembered per view): an expanded task lists
  all its open sub-tasks, whatever the view's filter says. This leaves out
  those due after today, so a daily sub-task you've completed stays away until
  it's due. Overdue and undated ones stay, and the details box still lists
  them all.
- **Agenda** (`d`): the view's tasks over today (morning, afternoon, evening)
  and the next few days, to pick and change with the list's keys.
- **History** (`H`): what's been done to your tasks lately, from Todoist's
  activity log, like the web app's Activity view: added, changed (`P4 → P1`,
  `due Today → Fri`), moved, completed, deleted, and comments, each with the
  app that did it. `f` shows only tdui's. `r` puts a change back: the old
  name, description, priority, labels, due date or deadline, a move, a
  completion, or an added task or comment (deleting it). Deleted tasks can't
  come back.
- **Productivity popup** (`i`): tasks completed today and over the last 7 days,
  goals and streaks.
- **Completed tasks** (`c` in the productivity popup, or the palette): what's
  been completed over the last 7, 30 or 90 days (`w`), with a chart of each
  day and a count by project (or by label, within one project). It starts on
  the view you're in; `/` filters it by `#project`, `@label` or any Todoist
  filter. Repeating tasks count too. `↵` opens a task; `r` reopens it. A `*`
  after a name means it was completed after it was due; `o` hides them.
- **Markdown shown formatted**, as Todoist writes it: **bold**, *italic*,
  ~~struck~~, `code` and links in task names; headings, lists, quotes and
  code blocks too in descriptions and comments. Links are clickable.
- **Copy a comment** (`y`, in the comments list or viewing one): just its text,
  exactly as written, Markdown included. It uses the system clipboard and
  also asks the terminal, which is what works over SSH. Inside tmux that
  needs `set -g set-clipboard on`.
- **Themes** (`,` then `t`, or Theme in the palette): Default,
  Todoist, Dracula, Tokyo Night, GitHub, Charm and Coffee. Each one is
  previewed as you move through the list, and has light and dark versions to
  suit the terminal (Alucard for Dracula, Tokyo Night Day, GitHub Light).
- **Update check** (`,` then `v`): shows the version you're running and checks
  for a newer release.

## A closer look

**Task details** (`space`): the description and comments with their
Markdown formatted, and every task key to hand.

![The details of a task: its project, priority, due date and labels, a Markdown description with a checklist, and its comments](screenshots/task-details.png)

**Postpone a recurring task** (`t`): move just this occurrence and keep the
repeat.

![The Postpone dialog: Tomorrow, Next week or Skip to next occurrence, or type a date](screenshots/postpone.png)

**Settings** (`,`): your own tabs and their order, each with a `g` key.

![Settings: the theme, and the tabs with their g keys, a saved filter and a project among them](screenshots/settings.png)

**Themes** (`,` then `t`), previewed as you move through them.

![The theme picker: Default, Todoist, Dracula, Tokyo Night, GitHub and Charm, each with its colours](screenshots/theme-picker.png)

## Installing

Download the file for your machine from the
[latest release](https://github.com/cnxguy/tdui-releases/releases/latest). There's
nothing to install: it's a single program, so rename it `tdui` (`tdui.exe`
on Windows) and put it somewhere on your `PATH`.

| Machine                                 | File                        |
| --------------------------------------- | --------------------------- |
| Mac with Apple silicon (M1 and later)   | `tdui-go-darwin-arm64`      |
| Mac with an Intel processor             | `tdui-go-darwin-amd64`      |
| Windows PC                              | `tdui-go-windows-amd64.exe` |
| Windows on ARM (Snapdragon laptops)     | `tdui-go-windows-arm64.exe` |
| Linux PC or server                      | `tdui-go`                   |
| Raspberry Pi (64-bit OS), ARM Linux     | `tdui-go-linux-arm64`       |

Not sure which? On a Mac, Apple menu → About This Mac says *Chip: Apple M…*
or *Processor: Intel*. On Linux or a Mac, `uname -m` prints `arm64` or
`aarch64` for ARM and `x86_64` for Intel/AMD. On Windows, Settings → System
→ About → System type says *x64-based* or *ARM-based*.

The binaries aren't signed, so each system is wary of them the first time.

### macOS

A browser-downloaded file is quarantined: macOS says it "can't be opened
because Apple cannot check it for malicious software" or that it "was not
opened". Clear that, and make it runnable, in Terminal:

```
cd ~/Downloads
mv tdui-go-darwin-arm64 tdui        # or tdui-go-darwin-amd64 on Intel
xattr -d com.apple.quarantine tdui
chmod +x tdui
sudo mv tdui /usr/local/bin/
```

(Or run it once, then System Settings → Privacy & Security → *Open Anyway*.)
A file downloaded with `curl` isn't quarantined, so only needs the `chmod`:

```
curl -fLo tdui https://github.com/cnxguy/tdui-releases/releases/latest/download/tdui-go-darwin-arm64
chmod +x tdui
```

### Windows

- **SmartScreen** may say "Windows protected your PC": choose *More info*,
  then *Run anyway*. Or right-click the file → Properties → tick *Unblock* →
  OK before running it.
- **Defender** occasionally flags unsigned Go programs by mistake. If it
  quarantines tdui, restore it from Windows Security → Protection history.
- Run it in **Windows Terminal** (the default on Windows 11): the old console
  window shows the colours and box lines poorly.
- The token is kept in Windows Credential Manager.

### Linux

- Make it runnable: `chmod +x tdui`, then move it to `~/.local/bin` or
  `/usr/local/bin`.
- The token goes in the desktop keyring (GNOME Keyring or KWallet, through
  Secret Service). On a server or over SSH there usually isn't one, so tdui
  keeps it in `~/.config/tdui/token` (readable only by you), or set
  `TODOIST_API_TOKEN`.
- `o` (open a link) uses `xdg-open`, so over SSH it opens nothing: ctrl-click
  (or cmd-click) the link instead, as most terminals make links clickable.
- On a Raspberry Pi, `tdui-go-linux-arm64` needs the 64-bit Raspberry Pi OS
  (`uname -m` says `aarch64`); there's no 32-bit build.

### Terminal

Any modern terminal works: iTerm2, Terminal.app, Ghostty, kitty, WezTerm,
GNOME Terminal, Windows Terminal. tdui picks the light or dark version of the
theme from the terminal's background.

## Getting started

tdui needs your Todoist API token: in Todoist, Settings → Integrations →
Developer → API token, then *Copy API token*. Run `tdui` and paste it in
when asked. It's kept in your system's keychain (macOS Keychain, Windows
Credential Manager, or Secret Service on Linux), or in
`~/.config/tdui/token`, readable only by you, where there isn't one. It's only
ever sent to Todoist. You can also set `TODOIST_API_TOKEN` instead.

```
tdui            # run
tdui add Call Bob tomorrow 5pm p1 @phone
                # add a task with Quick Add, without opening tdui
tdui add        # the same, asking for the text
tdui --logout   # forget the stored token
tdui --version  # which version this is
tdui --license  # the licence and third-party notices
```

`tdui add` prints what Todoist made of the text (`Added: Call Bob · Tomorrow
5pm · p1 · #Work · @phone`). Quote the text, or run `tdui add` on its own and
type it, when it has a `#project`: bash (and zsh with `interactive_comments`,
and PowerShell) takes a `#` after a space as the start of a comment, so
`tdui add Buy milk #Home` would add just "Buy milk". `!` can trip up bash and
zsh too.

Press `?` in tdui for every key, or `ctrl+k` for the command palette, which
lists everything you can do. Press `,` for settings: the theme, your tabs and
the version. Your settings are kept in `settings.json`, next to the token file.

## Keys

Since v1.11.0, `q` adds a task and `Q` (shift+q) quits.

```
a / q     add a task (Quick Add: dates, p1-p4, #project, @label)
e         complete task
u / U     undo the last completion / pick from the last 5 completed
H         history: what's been done lately, in every app (f: tdui only);
          r puts a change back
t / T     set due date / clear it (recurring: postpone or skip this one)
1-4       set priority P1-P4
l         edit labels
D         set a deadline (blank or none clears it)
v         move to another project
c         comments (o opens the selected one's first link, y copies
          its text, as written; e edits it over several lines, with
          enter for a new line and ctrl+s to save)
o         open the first link in the task (its name, then description,
          then comments)
s / S     show or hide sub-tasks / add a sub-task (in the details, A
          gives them its due date, labels or priority)
P         open a sub-task's parent
ctrl+e    edit task text and description
x         delete task
space ↵   task details
m         select the task and go to the next; with tasks selected,
          e t T D 1-4 l v x change them all (esc clears the selection)

ctrl+k :  command palette (actions, views, projects, labels, saved
          filters, search)
j/k ↑/↓   move · gg/G top/bottom · ctrl+d/u half page
J/K       move the task down / up (in the Inbox and projects, and sub-tasks
          due at the same time, as they're listed in date order; in a
          task's details too, on the selected sub-task)
          In comments, details and other text, J/K or shift+↓/↑ jump a page
[ / ]     previous / next view
g then    go to a view by its underlined letter: gi Inbox, gt Today,
          gu Upcoming, ga All, and a letter for each tab of your own
,         settings: theme (t), version (v: checks for a newer one),
          and tabs: add saved filters, labels or projects, hide Upcoming
          or All, change the order
/         filter or search (esc clears it); the name of a saved filter,
          project or label, then tab, puts it in; ↓ lists recent ones
p         group by priority (on/off, remembered per view)
h         section headings (on/off, remembered per view)
f         hide sub-tasks due after today (on/off, remembered per view)
d         agenda: the view's tasks over today (morning, afternoon,
          evening) and the next few days, to pick and change with the
          list's keys; tab folds a heading (overdue starts folded), f 3
          or 7 days ahead
i         productivity: completed today and this week, goals, streaks;
          c in it lists what's been completed over 7, 30 or 90 days (w),
          filtered by #project, @label or any filter (/), with r to reopen
r         refresh
Q         quit
```

In the Quick Add and filter prompts, when suggestions are showing: `↑`/`↓`
select, `tab` or `enter` inserts the name, `esc` hides the list.

## Tabs

Inbox and Today are always there; Upcoming and All are too, unless you hide
them. Press `,` (or pick Settings in the palette) to add tabs of your own
(any saved filter, label or project) and to change the order: `J`/`K` move
the selected tab, `a` adds one, `x` removes one, `enter` saves. There's room
for seven tabs in all, so three of your own, or up to five with Upcoming and
All hidden. A hidden tab still opens from the palette, and `a` puts it back.

Each tab's `g` letter is underlined on it. The built-in tabs keep their first
letters (`gi`, `gt`, `gu`, `ga`, as in Todoist's web app). Your own tabs take
their first letter if it's free, otherwise the first letter of another word
in the name, then any other letter in it: with a "Travel" tab next to Today,
`gr` goes to Travel. (`gg` is always the top of the list.)

## Background refresh

Changes made elsewhere (on your phone, in the web app) show up without
pressing `r`:

- **While the terminal has focus**, the view is refetched every 10 minutes.
- **Coming back to the terminal** refetches it straight away if it's more
  than 2 minutes old.
- **In the background**, nothing is fetched, so a tdui left open costs
  nothing. Terminals that don't report focus count as always focused.

A refresh is quiet: no spinner, and the cursor stays on the same task. It
waits while a dialog is open, and if it fails (offline after waking the
laptop, say) the status line says "couldn't refresh" rather than showing an
error.

To change how often, or turn it off, set `refresh_minutes` in
`settings.json` (`0` turns off both the timer and the refresh on focus):

```json
{
  "refresh_minutes": 5
}
```

## Updating

Settings → Version (`,` then `v`) tells you whether there's a newer release.
Download the new file over the old one (and on macOS clear the quarantine
again, as above). Your token, settings and tabs are kept. The version is
shown at the top left, after the name, and by `tdui --version`.

## Problems and ideas

Please [open an issue](https://github.com/cnxguy/tdui-releases/issues): say
which version you're on (`tdui --version`), your system, and your terminal.
About tdui in the command palette shows the version, the build and where
tdui keeps its files.

## Licence

tdui is free to use, and to share unmodified, provided as is with no
warranty: see [LICENSE](LICENSE). It's built with open-source libraries,
including [Bubble Tea](https://github.com/charmbracelet/bubbletea) and
[Lip Gloss](https://github.com/charmbracelet/lipgloss); their notices are in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt), each release, and
`tdui --license`.

tdui isn't affiliated with, endorsed by or sponsored by Doist Inc. Todoist
is a trademark of Doist Inc.
