# CLI and Web Use

Since v0.18, the notation engine (`model.py` / `grammar.py` / `render.py`
/ `transpose.py` / `songmap.py` / `export.py`) has no Tkinter dependency,
so it can be driven from a script, a CI job, or a browser — not just the
desktop window. All three front ends read and write the same `.sng`
(plain JSON) files.

## Headless CLI — `cli.py`

No window, no Tkinter import at all.

### `convert` — one file

```bash
python3 cli.py convert -i song.sng -e pdf
python3 cli.py convert -i song.sng -e pdf -o out.pdf --orient landscape
python3 cli.py convert -i song.sng -e txt --instrument "Bass (4-string)"
```

| Flag | Meaning |
|---|---|
| `-i, --input` | path to a `.sng` file (required) |
| `-e, --export` | `txt` or `pdf` (default `pdf`) |
| `-o, --output` | output path (default: `<Artist> - <Title>.<ext>` in the current directory) |
| `--instrument` | only include this instrument's sections; repeat the flag for more than one (default: all) |
| `--orient` | `portrait` (default) or `landscape` — PDF only |

### `batch` — a whole folder

```bash
python3 cli.py batch -i songs/ -e pdf
python3 cli.py batch -i songs/ -e txt --out-dir exports/
```

Regenerates every `*.sng` in `--input-dir`. Writes alongside each `.sng`
unless `--out-dir` is given (created if it doesn't exist). Reports each
file's outcome and exits non-zero if any failed — safe to use in a CI
job or a pre-gig script.

### `lint` — sanity-check without the GUI

```bash
python3 cli.py lint -i song.sng
```

Parses every section's chart line and reports errors (or confirms they
all parse cleanly), including a re-parse round-trip check — useful for
a `.sng` file that's been hand-edited or produced by another tool.

Run `python3 cli.py --help` (and `... <command> --help`) for the
authoritative, always-up-to-date option list.

## Browser — `webserver.py`

A thin `http.server`-based local web server, standard library only —
same "zero external dependencies" rule as the rest of the project.

```bash
python3 webserver.py                  # opens a window automatically
python3 webserver.py --dir mysongs --port 9000
python3 webserver.py --browser        # force a normal browser tab
python3 webserver.py --no-open        # just start the server
python3 webserver.py --host 0.0.0.0   # reachable from other devices on the LAN
```

Running it opens a window automatically — no copying a URL into a
browser by hand. If the optional `pywebview` package is installed
(`pip install pywebview`, or `pip install -r requirements-optional.txt`),
that's a normal native app window — resizable, with its own
minimize/maximize/close buttons — just not a full browser tab (no
address bar, no tabs), the same idea as the sibling
[qlc-plus-swiss-knife-tool-script](https://github.com/giopas/qlc-plus-swiss-knife-tool-script)
project's window. A frameless (no-titlebar) version was tried first and
reverted: testing found it loses native resize-by-edge and maximize on
macOS, with nothing `pywebview` exposes to reliably bring either back —
a titlebar's own controls turned out to be the right fix, not more
code. Without `pywebview`, `webserver.py` falls straight back to
opening your default browser tab and prints the install command so you
know the option exists; either way it's the same page underneath.
`--browser` forces the browser-tab path even with `pywebview`
installed; `--no-open` skips opening anything (useful when you're only
serving other devices on the network and don't want a window on the
host machine too).

The front end also has a **"⏻ Save & Close"** button (top right) as a
convenience alongside the window's own close button — it saves the
song currently open, then calls `POST /api/quit`, which destroys the
native window (or, in a browser tab, stops the server via
`socketserver`'s own thread-safe `shutdown()` — not a self-sent signal,
which turned out not to be reliable in every environment).

Open the printed URL. The front end (`web/index.html` / `app.js` /
`style.css`) gives you:

- a song list (every `.sng` in the served directory);
- a meta form (title, artist, key, time, BPM);
- a chart-line editor per section — the same grammar as the desktop
  app's editor bar, with live parsing: type, and the fret/symbol
  preview re-renders; a parse error shows inline without clearing the
  field or the last valid render;
- add / reorder / duplicate-as-reference / delete sections;
- a collapsible "how this works" help strip;
- a "Start here" panel (New song / Open example) when nothing's open
  yet;
- a live Preview pane showing the full TXT export as it will look;
- TXT and PDF export (downloads via the browser);
- a "⏻ Save & Close" button that saves the open song and shuts the app
  down cleanly — a convenience alongside the window's own close button.

**Not yet in the browser** (desktop-only for now — see the
[[Architecture]] page and `ROADMAP.md`): editing a `render:"tab"` /
`"both"` section's measure grid, and managing the riff library
(create/rename/delete a riff, Promote-to-riff, Duplicate-as-reference
of a *riff* rather than a section). A tab-grid section still displays;
it just isn't editable from the browser yet.

### API reference

Every route lives in `webserver.py`, documented inline next to its
handler — that file is the source of truth. Summary:

| Method | Route | Does |
|---|---|---|
| `GET` | `/api/meta` | app version, section types, render modes, instrument→strings map |
| `GET` | `/api/songs` | list `.sng` files in the served directory |
| `GET` | `/api/songs/<name>` | load one song (migrated to the current schema), sections annotated with a transient `chart_line` |
| `PUT` | `/api/songs/<name>` | save a doc (creates the file if it doesn't exist) |
| `DELETE` | `/api/songs/<name>` | delete a `.sng` file |
| `POST` | `/api/songs` | create a new song — body `{name?, title, artist, key, time, bpm}` |
| `POST` | `/api/songs/example` | create/open the built-in example song |
| `POST` | `/api/parse` | parse one chart line — body `{line}` → items, unparsed line, rendered fret/symbol rows, or `{ok: false, error}` |
| `POST` | `/api/render` | render an in-memory (possibly unsaved) doc to TXT lines — body `{doc, instruments?}` |
| `GET` | `/api/songs/<name>/export.txt` \| `.pdf` | export a *saved* song (PDF takes `?orient=portrait\|landscape`) |
| `POST` | `/api/export.txt` \| `/api/export.pdf` | export an in-editor doc that may not be saved yet — body `{doc}` (PDF also takes `orient`) |
| `POST` | `/api/quit` | save nothing itself (the front end's Save & Close button saves first) — shuts the app down: destroys the native window in webview mode, otherwise stops the HTTP server |

All bodies and responses are JSON except the two export routes, which
return the file bytes directly with a `Content-Disposition` header.

### A note on exposing it beyond `localhost`

`--host 0.0.0.0` has no authentication — fine on a trusted home network
(e.g. pulling the editor up on a phone at rehearsal), but don't put it
on the open internet as-is. See `ROADMAP.md` for a planned lightweight
token.
