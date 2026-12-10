# Leo Castro's Claude plugins

The `leocastro` plugin marketplace for Claude Code.

| Plugin | What it does |
| --- | --- |
| [`leocastro`](plugins/leocastro) | `/leocastro:hello` confirms the plugin is installed |

## Install

```
claude plugin marketplace add leoolmos/leocastro-plugins
claude plugin install leocastro@leocastro
```

While this repository is private, only people who can clone it can add the marketplace.

## Check before pushing

```
claude plugin validate .
claude plugin validate --strict ./plugins/leocastro
```
