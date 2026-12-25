<div align="center">

<img src="assets/icon.svg" width="128" alt="SonarQube CLI icon" />

# SonarQube CLI

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![npm](https://img.shields.io/npm/v/%40kud%2Fsonarqube-cli?style=flat-square&color=CB3837)
![MIT](https://img.shields.io/badge/licence-MIT-22C55E?style=flat-square)

**A fast, focused CLI & TUI for SonarQube metrics, quality gates, issues and code snippets — with branch awareness and zero config friction.**

<a href="https://kud.io/projects/sonarqube-cli">Website</a> · <a href="https://kud.io/projects/sonarqube-cli/docs">Documentation</a>

</div>

## Features

SonarQube from the terminal: why the quality gate is red, metrics, issues, hotspots and rules, plus an interactive issues dashboard. Built on [`@kud/sonarqube`](https://github.com/kud/sonarqube), the headless core that holds the client, the layered config and the quality-gate model.

- **Quality gate, explained** — status, new-code period and failing conditions first, with `--fail` to break a CI step
- **Issues dashboard** — list, detail and a highlighted code snippet in one TUI, with `b` to switch branch and keep your filters
- **Everything else in reach** — metrics, measures and their history, hotspots, rules, duplications, quality profiles
- **Branch aware** — `-b` on every command that talks to SonarQube
- **Layered config** — config file, then environment, then flags, with `sonar-project.properties` as a fallback for the project key
- **Scriptable** — `--json` on every command that talks to SonarQube

## Install

```bash
npm install -g @kud/sonarqube-cli
```

Two binaries, same program: `sonarqube` and `sonarqube-dash` (kept for existing scripts). Node 22.12 or later.

## Usage

```bash
export SONARQUBE_HOST=https://sonarqube.example.com
export SONARQUBE_TOKEN=<token>
export SONARQUBE_PROJECT=my-project

sonarqube                         # open the issues dashboard
sonarqube quality-gate            # why is the gate red
sonarqube quality-gate --fail     # same, exit 1 when it is (for CI)
sonarqube issues --new-code -l 25
sonarqube issues --pull-request 12
```

Running `sonarqube` with no command opens the dashboard (issues list, detail and a highlighted code snippet; `b` switches branch and keeps your filters). Outside a terminal it prints help instead. `sonarqube issues -i` opens it with filters.

## Commands

| Command                | Purpose                                                |
| ---------------------- | ------------------------------------------------------ |
| _(none)_               | Issues dashboard (TUI)                                 |
| `quality-gate`, `gate` | Gate status, new-code period, failing conditions first |
| `metrics`, `m`         | Gate status and headline metrics                       |
| `issues`               | List issues; `-i` opens the dashboard                  |
| `issues:summary`       | Issue counts by severity, type and status              |
| `issue <key>`          | One issue (`--url`, `--open`)                          |
| `hotspots`             | Security hotspots                                      |
| `hotspot <key>`        | One hotspot (`--url`, `--open`)                        |
| `rules`, `rule <key>`  | Search rules, show one                                 |
| `measures`             | Measures for a component (`-C`)                        |
| `measures:history`     | Measure history with sparklines                        |
| `component-tree`       | Files under a component                                |
| `duplications`         | Duplicated blocks in a file (`-f`)                     |
| `quality-profiles`     | Quality profiles                                       |
| `print-config`         | Resolved configuration, token redacted                 |
| `config`               | `set key=value…`, `get`, `show`, `path`                |

Shared flags on every command that talks to SonarQube:

| Flag                  | Meaning                                   |
| --------------------- | ----------------------------------------- |
| `-H, --host <url>`    | Server URL (`-h` is always help)          |
| `-t, --token <token>` | Auth token                                |
| `-p, --project <key>` | Project key                               |
| `-b, --branch <name>` | Branch                                    |
| `-c, --config <path>` | Config file to use instead of the default |
| `-j, --json`          | JSON output                               |

### quality-gate

```
🚦 Quality gate: FAILED  my-project (main)
   New code: PREVIOUS_VERSION 1.2.0, since 2026-10-01

  ✖ new_coverage                   62.1, needs ≥ 80
  ✖ new_reliability_rating         C, needs A
  ✔ new_duplicated_lines_density   0.5, needs ≤ 3

2 failing conditions
```

Ratings show as A–E. `--fail` exits 1 when the gate status is `ERROR`; `--json` prints the same explanation as data.

### issues

| Flag                  | Values                                                          |
| --------------------- | --------------------------------------------------------------- |
| `--severities`        | `BLOCKER,CRITICAL,MAJOR,MINOR,INFO`                             |
| `--types`             | `BUG,VULNERABILITY,CODE_SMELL,SECURITY_HOTSPOT`                 |
| `--statuses`          | `OPEN,CONFIRMED,REOPENED,RESOLVED,CLOSED` (default: unresolved) |
| `--new-code`          | Only issues in the new-code period                              |
| `--pull-request <id>` | Only issues of that pull request; not with `--branch`           |
| `-l, --limit`         | Max issues (default 10)                                         |

Each issue shows its author (the part before `@`) and creation date as `YYYY-MM-DD`. `--pull-request` takes over from a branch set in the environment or the config file.

## Configuration

Layers, each overriding the last: config file, environment, flags. Without a project key anywhere, `sonar.projectKey` is read from `sonar-project.properties` in the current directory. There is no default host.

| Setting | Environment         | File key  |
| ------- | ------------------- | --------- |
| host    | `SONARQUBE_HOST`    | `host`    |
| token   | `SONARQUBE_TOKEN`   | `token`   |
| project | `SONARQUBE_PROJECT` | `project` |
| branch  | `SONARQUBE_BRANCH`  | `branch`  |

The file lives at `$XDG_CONFIG_HOME/sonarqube/config.json` (default `~/.config/sonarqube/config.json`):

```bash
sonarqube config set host=https://sonarqube.example.com token=abc project=my-project
sonarqube config show
```

## Development

```sh
git clone https://github.com/kud/sonarqube-cli.git
cd sonarqube-cli
npm install
npm run typecheck
npm test
npm run build
```

## Licence

MIT

📚 **Full documentation → [sonarqube-cli/docs](https://kud.io/projects/sonarqube-cli/docs)**
