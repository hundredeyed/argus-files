# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This is the `files` module of Argus, in a repository of its own. It is developed inside the Argus core
(`hundredeyed/argus`), as `modules/files/` there, and follows the core's CLAUDE.md: its language rules, code
style, Fastify conventions and the module contract (`docs/module-contract.md` there). The core's tools check it:
`npm run verify` and `npm test` here (see README.md). `MODULE.md` is written with the core's `argus-module-docs`
skill. A release is a tag `v<version>` matching `package.json`.

## Notes

- `files` shows folders and their git changes on any machine herdr-core reaches (`files.list`, `files.status`, `files.diff`, `files.read`, `files.image`): it runs nothing itself, only `ls`, read-only `git`, `wc -c`, `cat` and `file.read` through the terminals module's `machine.exec` and `file.read` (with `on`). With `workspace` (0.1.2), every command runs as `hvm exec <workspace> -- <argv>` on that machine, and `files.read` is `awk` (the line count) and `head` there, since `file.read` does not reach a guest: a client shows the pictures and files of an agent the terminals module runs in an hvm workspace. The test puts a fake `hvm` first on `PATH`. Its tests (`test/files.test.ts`) use the fake herdr-core, whose `machine.exec` runs the command here for real (an exec of `sleep` still never answers, for the terminals' cancel test).
