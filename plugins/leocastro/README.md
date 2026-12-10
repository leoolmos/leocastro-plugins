# leocastro

A simple Claude Code plugin by Leo Castro. It is the first plugin of the `leocastro` marketplace and
holds a single skill, used to check that the plugin was installed correctly.

## What it does

`/leocastro:hello` answers with one short line, in the language you are writing in, confirming that
the plugin is installed and working. It runs no tools, reads no files and needs no setup or keys.

## Install

```
claude plugin marketplace add leoolmos/leocastro-plugins
claude plugin install leocastro@leocastro
```

Then run `/leocastro:hello` in Claude Code.
