# @quinlanjager/pi-pr-context

A pi package that:

- discovers the current GitHub pull request via `gh pr view`
- shows a compact footer status like `PR #121`
- injects minimal pull request identification into the agent prompt
- provides `/pr-refresh`

## Requirements

- `gh` installed and authenticated
- a git repository with a pull request for the current branch

## Install

```bash
pi install npm:@quinlanjager/pi-pr-context
```

## Local development

```bash
pi -e /absolute/path/to/pi-pr-context
```

## Commands

- `/pr-refresh` — refresh PR metadata from GitHub
