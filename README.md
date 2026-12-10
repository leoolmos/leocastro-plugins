# Leo Castro's Claude plugins

The `leocastro` plugin marketplace for Claude Code.

| Plugin | What it does |
| --- | --- |
| [`leocastro`](plugins/leocastro) | Brazilian lookups from the public BrasilAPI: CEP, holidays, DDD and exchange rates |

## Install

```
claude plugin marketplace add leoolmos/leocastro-plugins
claude plugin install leocastro@leocastro
```

## Check before pushing

```
claude plugin validate .
claude plugin validate --strict ./plugins/leocastro
```
