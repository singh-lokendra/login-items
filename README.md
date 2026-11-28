# login-items

A small CLI to list, disable and enable everything that starts when you log in to macOS: the
"Open at Login" apps and the launchd agents and daemons.

```sh
login-items list                         # every item, with its state and whether it is running
login-items status  <name|label>         # same table, for the items matching <name|label>
login-items disable <name|label>... | all
login-items enable  <name|label>... | all
login-items --version
```

```
$ login-items status example
KIND    STATE     RUNNING  NAME
agent   enabled   yes      com.example.helper
daemon  enabled   yes      com.example.service
```

`disable` and `enable` print the same table afterwards for the items they acted on.

## What it covers

| Kind     | Where                                         | Disable / enable                                          |
|----------|-----------------------------------------------|-----------------------------------------------------------|
| `app`    | System Settings > General > Login Items       | removes the login item and remembers its path to restore  |
| `uagent` | `~/Library/LaunchAgents`                      | `launchctl disable` + `bootout` / `enable` + `bootstrap`  |
| `agent`  | `/Library/LaunchAgents`                       | same, in your `gui/<uid>` domain (no sudo)                |
| `daemon` | `/Library/LaunchDaemons`                      | same, in the `system` domain (asks for sudo)              |

`launchctl disable` lasts across reboots. `bootout` and `bootstrap` stop or start the job right
away. `all` covers apps and agents only. You have to name daemons explicitly.

## Matching names

Names are matched case-insensitively against the app name (`Maccy`) or the launchd label
(`com.example.helper`). An exact match wins. Otherwise a substring that matches several items lists
them and asks before acting on all of them.

## Background Task Management

macOS also has a per-item **Allow in the Background** switch (System Settings > General > Login
Items & Extensions), and `launchctl` cannot change it. If that switch is off, launchd accepts the
job and then refuses to run it ("Service cannot be launched because of BTM policy").
`login-items enable` detects this, says so, and opens that settings pane. Turn the switch on and
run `enable` again.

## State

Disabled apps are remembered in `${XDG_CONFIG_HOME:-~/.config}/login-items/disabled-apps.tsv` so
`enable` can add them back. Agents and daemons need no state file, because launchd keeps their
disabled flag.

## Install

Put `bin/` on your `PATH`, or copy `bin/login-items` into a directory already on it. It needs only
the tools that ship with macOS (`bash`, `launchctl`, `osascript`, `PlistBuddy`). The first `list`
of apps may ask you to allow your terminal to control System Events.

With Homebrew:

```sh
brew install singh-lokendra/tap/login-items
```

## License

GPL-3.0. See [LICENSE](LICENSE).
