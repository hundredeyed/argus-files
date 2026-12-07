## Purpose

`files` shows a folder and what git sees changed in it, on this machine or on any machine herdr-core reaches: a
folder's entries, a text file, a picture, the changed files with the lines added and removed, and one file's diff. A
client uses it to show the files an agent works on, wherever the agent runs, without reaching that machine itself.

## Problem

A client that shows an agent's working folder (a file tree, the changed files, a diff) would otherwise need its own
way onto the agent's machine: ssh, a mount, a second daemon. herdr-core already runs commands and reads files on every
machine it reaches; this module puts the few calls a file view needs behind five endpoints (`files.list`,
`files.status`, `files.diff`, `files.read`, `files.image`), so a remote folder is read exactly like a local one.

## Concepts

- **Machine.** `on` names a machine of herdr-core's `machine.list`; without it, the machine the Argus server runs on.
  Everything this module does runs there, through the terminals module: `ls`, read-only `git`, `wc -c` and `cat`
  (through `machine.exec`), and herdr-core's `file.read`.
- **Workspace.** `workspace` names a running hvm workspace of that machine, where an agent of the terminals module may
  run (`workspace` of its `agent.list` entry). Every command then runs inside it, through `hvm exec <workspace> --` on
  the machine, and a text file is read with `head` and `awk` there, since herdr-core's `file.read` does not reach a
  guest. Without it, the machine's own files.
- **Path.** Always absolute, on that machine (in that workspace). Answers give absolute paths too.
- **Change.** A file git sees as different from `HEAD` under the folder asked about (its subtree only): `status` is
  `M` modified, `A` added, `D` deleted, `R` renamed (with `from`), `C` copied, `U` in conflict, `?` untracked;
  `added` and `removed` are lines, left out for binary and untracked files. `root` is the repository's top folder,
  `null` outside a repository.

## Examples

A folder (folders first, dot files included, `.git` left out):

```sh
curl -s -H "Authorization: Bearer $(argus token)" -H 'Content-Type: application/json' \
  -d '{"path":"/home/me/app"}' http://127.0.0.1:7700/api/files/files.list
```

```json
{ "path": "/home/me/app", "entries": [{ "name": "src", "type": "dir" }, { "name": "package.json", "type": "file" }] }
```

What changed under it, on a machine herdr-core reaches:

```sh
curl -s -H "Authorization: Bearer $(argus token)" -H 'Content-Type: application/json' \
  -d '{"path":"/srv/app","on":"box"}' http://127.0.0.1:7700/api/files/files.status
```

```json
{
  "path": "/srv/app",
  "root": "/srv/app",
  "branch": "main",
  "changes": [
    { "path": "/srv/app/src/auth.ts", "status": "M", "added": 12, "removed": 3 },
    { "path": "/srv/app/notes.md", "status": "?" }
  ]
}
```

One file's diff against `HEAD` (an untracked file, or a file outside a repository, comes as all added):

```sh
curl -s -H "Authorization: Bearer $(argus token)" -H 'Content-Type: application/json' \
  -d '{"path":"/srv/app/src/auth.ts","on":"box"}' http://127.0.0.1:7700/api/files/files.diff
```

```json
{
  "path": "/srv/app/src/auth.ts",
  "diff": "diff --git a/src/auth.ts b/src/auth.ts\n@@ -1,3 +1,3 @@\n one\n-two\n+TWO\n",
  "truncated": false
}
```

A text file. `text` holds its first 5 000 lines at most; `lines` is how many lines the file has in all (herdr-core's
count), and `truncated` is true when that is more than 5 000:

```sh
curl -s -H "Authorization: Bearer $(argus token)" -H 'Content-Type: application/json' \
  -d '{"path":"/home/me/app/package.json"}' http://127.0.0.1:7700/api/files/files.read
```

```json
{ "path": "/home/me/app/package.json", "text": "{\n  \"name\": \"app\"\n}\n", "lines": 3, "truncated": false }
```

A picture file (png, jpeg, gif or webp, told by how its bytes begin, 8 000 000 bytes at most), for a client to show a
picture an agent made or names in its answer: its `mimeType`, its size in `bytes` and its `data` in base64.

```sh
curl -s -H "Authorization: Bearer $(argus token)" -H 'Content-Type: application/json' \
  -d '{"path":"/home/me/app/screenshot.png"}' http://127.0.0.1:7700/api/files/files.image
```

```json
{
  "path": "/home/me/app/screenshot.png",
  "mimeType": "image/png",
  "bytes": 70,
  "data": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR4nGNgYGD4DwABBAEAX+XDSwAAAABJRU5ErkJggg=="
}
```

A picture an agent in an hvm workspace made, read inside that workspace (the same answer):

```sh
curl -s -H "Authorization: Bearer $(argus token)" -H 'Content-Type: application/json' \
  -d '{"path":"/tmp/shots/1.png","workspace":"claude-447b660f"}' http://127.0.0.1:7700/api/files/files.image
```

A file that is no picture is refused (a larger one gets 413 `FILES_TOO_LARGE` the same way):

```json
{
  "statusCode": 415,
  "code": "FILES_NOT_AN_IMAGE",
  "error": "Unsupported Media Type",
  "message": "/home/me/app/notes.png is not a picture"
}
```

From another module: name `files` in its `package.json`,

```json
{ "argus": { "needs": { "modules": { "files": "^0.1.0" } } } }
```

then call it through `app.modules`:

```ts
const { files } = app.modules
const listing = await files.list('/home/me/app') // { path, entries: [{ name: 'src', type: 'dir' }, ...] }
const status = await files.status('/srv/app', 'box') // { path, root, branch, changes: [...] }
```

## API for other modules

```ts
list(path: string, on?: string, workspace?: string): Promise<Listing> // Listing is { path: string; entries: { name: string; type: 'dir' | 'file' }[] }
```

Lists the folder `path` on the machine `on` (this one without it), inside the hvm workspace `workspace` when given, as `files.list` does: folders first, then files,
each by name, dot files included, `.git` left out. It rejects with `FILES_NOT_FOUND` (404) when `ls` fails.

```ts
status(path: string, on?: string, workspace?: string): Promise<Status> // Status is { path: string; root: string | null; branch: string | null; changes: Change[] }
```

What git sees changed under `path`, as `files.status` does; `Change` is `{ path, status, from?, added?, removed? }`
with absolute paths. Outside a repository, or for a folder that is not there, it resolves with `root` and `branch`
`null` and no changes; it does not reject for that.

Both reject as the routes refuse: an `Error` with `statusCode` and `code`, `FILES_MACHINE_UNKNOWN` (404),
`FILES_UNAVAILABLE` (503), `FILES_PROTOCOL` (502) or another of the codes under Failure modes. Neither checks `path`
the way the routes do (absolute, at most 4 096 characters). Neither touches a store. The types `FilesApi`, `Listing`,
`Status` and `Change` are exported from `index.ts`, and `FilesApi` is added to `ArgusModules`, so `app.modules.files`
is typed.

## Events

None. A client that wants to follow changes asks `files.status` again, for instance when an agent ends a turn
(`agent.events` of the terminals module).

## Settings

None.

## Storage

None: nothing is kept, every answer is read from the machine when it is asked for.

## Failure modes

- A body that does not fit the schema (a relative path, an unknown key): 400 `FST_ERR_VALIDATION`.
- `files.list` of a folder that is not there, or cannot be listed: 404 `FILES_NOT_FOUND` with `ls`'s own words.
- `files.status` is not an error outside a repository or for a folder that is not there: 200 with `root` and `branch`
  `null` and `changes` empty.
- `files.diff` never answers 404 for a path: a file or folder that is not there, or a file without changes, answers
  an empty `diff`. Outside a repository it diffs the file against `/dev/null`, so the whole file comes as added.
- `files.read`: a missing file 404 `FILES_NOT_FOUND`; a file that is not text 400 `FILES_NOT_TEXT`.
- `files.image`: a file `wc -c` cannot measure (missing, a folder) 404 `FILES_NOT_FOUND`; more than 8 000 000 bytes
  413 `FILES_TOO_LARGE`, refused before it is read; not a png, jpeg, gif or webp 415 `FILES_NOT_AN_IMAGE`; a `cat`
  that fails, or whose output herdr-core marks truncated, 502 `FILES_PROTOCOL`.
- An answer from herdr-core that is not the shape expected (no object from `machine.exec`, no `text` from
  `file.read`): 502 `FILES_PROTOCOL`.
- A workspace that is not there or not running: hvm fails and its words are the message, 404 `FILES_NOT_FOUND`
  (`files.status` answers it as a folder outside a repository). A `workspace` that is no hvm name: 400.
- herdr-core's errors: an unknown machine 404 `FILES_MACHINE_UNKNOWN`; `not_found` 404 `FILES_NOT_FOUND`;
  `invalid_params` 400 `FILES_INVALID_PARAMS`; `not_text` 400 `FILES_NOT_TEXT`; herdr-core not connected 503
  `FILES_UNAVAILABLE`; any other kind (`io`, `spawn_failed`, `needs_update`, ...) 502 `FILES_<KIND>`.
- Limits: each command may run for 20 s on its machine; a diff is cut at 400 000 characters and a file at 5 000 lines
  (`truncated`). herdr-core's `file.read` also stops at 8 MB, which `truncated` does not report.
- The terminals module disabled or failed: this module does not start (it needs it).

## Security

It reads any folder and file the user who runs herdr-core can, on every machine herdr-core reaches, for any holder of
the Argus token: the same reach as the terminals module it goes through (whose `machine.exec` and `file.read` could do
it anyway). It writes nothing. It runs only `ls`, read-only `git` commands, `wc -c` and `cat`, with the path as an
argument, never through a shell, and reads text through herdr-core's `file.read`; in a workspace, the same commands
and `head` and `awk` through `hvm exec`, whose name is checked against hvm's pattern before anything runs.

## Not for

- Editing files: use the terminals module's `file.write` and `file.edit`, or ask the agent.
- Large or binary files: a file is read as text, 5 000 lines at most; only pictures (png, jpeg, gif, webp) up to
  8 000 000 bytes come whole, through `files.image`. Other binary files are refused.
- Watching a folder: there is no file watching; ask again.
