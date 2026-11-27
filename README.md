# argus-files

The `files` module of [Argus](https://github.com/hundredeyed/argus), a tiny server for AI, built like vim. Version
0.1.0; it works with Argus ^0.2.0 and needs [terminals](https://github.com/hundredeyed/argus-terminals).

Files and their git changes, here or on any machine herdr-core reaches: a folder's entries, a file, what git sees changed, and a change's diff.

## Install

```sh
argus install hundredeyed/argus-terminals     # it needs terminals
argus install hundredeyed/argus-files
argus restart
```

`argus install` takes the newest version that this Argus and the modules installed beside it work with; `@<version>`
pins one, `@^0.1` keeps to a range. `argus update` moves it on later, never to a version that breaks a module.
`argus skill files` describes every endpoint; [MODULE.md](MODULE.md) describes the module in full.

## Develop

A module is developed inside the Argus core, where `argus install` puts it:

```sh
git clone git@github.com:hundredeyed/argus.git && cd argus && npm install
node cli/src/main.ts install hundredeyed/argus-terminals
node cli/src/main.ts install hundredeyed/argus-files
cd modules/files && git switch main       # install checks out a release; work on main
```

In `modules/files/`, with the core's tools: `npm run verify` (format, lint, types: the core's rules), `npm test`
(the Docker stores of the core, `docker compose up -d --wait` there, for the tests that need them), and from the
core's folder `node cli/src/main.ts check files` for the module contract. The tests import the core's code and test
helpers by relative path (`../../../src/`, `../../../test/helpers.ts`), and the fake herdr-core from the terminals module beside it (`../../terminals/test/fake-hc.ts`).

## Release

Raise `version` in `package.json` (and `argus.updated`), commit, tag `v<version>` and push the tag:
`argus update` takes it wherever the modules that need this one allow.
