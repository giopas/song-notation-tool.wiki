# Chart Line Syntax

The chart line is the entire editing surface for a `render:"chart"`
section (the desktop app's editor bar, or the browser's chart-line
field for a section). It's whitespace-separated, parsed by
`grammar.py`, and every construct below round-trips: parse it, unparse
it, and you get the same line back (`grammar.unparse(grammar.parse_items(line)) == line`,
modulo whitespace).

## Symbols and frets

A bare word is a chord/note symbol:

```
B F# G E
```

Put a fret number directly in front of a symbol, no space, to record
which fret plays it:

```
5A 7D 10G
```

— fret 5 on note A, fret 7 on note D, fret 10 on note G. A leading zero
isn't allowed (`05A` is an error — write `5A`); the maximum fret is 24.

A symbol can carry a quality suffix — `m`, `maj7`, `sus4`, `/G`, and so
on are all valid: `Am`, `F#m7`, `C/G`.

## Groups and repeats

Wrap part of a line in `[ ]` and it becomes a group; put `xN` right
after the closing bracket (no space) to repeat it:

```
[5A 7D]x2
```

plays that pair twice before continuing to whatever comes next on the
line. A repeat also works standalone right after any item, block
reference, or section reference — `xN` glued on with no space.

## Annotations

A double-quoted string anywhere on the line is dropped from the
playable items and kept separately as the section's annotation (shown
in italics under the chart row):

```
G D "keep it simple" Em C
```

## Riffs (block references)

A bare identifier that isn't a chord/note symbol is a reference to a
named riff (a `block` in the document, managed in the desktop app's
Riffs strip below the song map):

```
riff1 x3
```

Editing the riff's own content updates every section that references
it — there's only one copy of the data. A riff name can't look like a
token (e.g. `A1` is rejected as a riff name, since it would be
ambiguous with fret 1 on note A — see `model.validate_block_name`).

## Section references

`=sectionname` refers back to another section instead of repeating its
content — "same as Verse 1" rather than a byte-for-byte copy:

```
=verse1 x2
=verse1 x2 all
```

`all` (only valid after a section reference) means "repeat everything
in that section," as opposed to just its chart line. The desktop app's
Duplicate-as-reference (Ctrl/Cmd+D) inserts one of these for you.

## Transpose shift

A `+N` or `-N` glued onto a block or section reference (or a group's
closing bracket, alongside its repeat) shifts that reference's
resolved chords by N semitones without touching the referenced
riff/section itself:

```
riff1+2
=verse1-1
[5A 7D]x2+3
```

## Marks

| Typed | Means |
|---|---|
| `\|:` | repeat-open barline |
| `:\|` | repeat-close barline |
| `\|1.` | 1st ending (opens a numbered bracket over the run that follows, until the next ending mark or end of line) |
| `\|2.` | 2nd ending |
| `%` | `simile` — "play like the previous bar" |
| `coda` | coda mark (renders a coda indicator; `render.has_coda()` checks for it) |
| `segno` | segno mark |
| `dc` | D.C. (da capo) |
| `ds` | D.S. (dal segno) |

## What a parse error looks like

A line that doesn't parse (an unmatched `[`, an invalid fret, a repeat
with nothing before it to repeat, `all` after something that isn't a
section reference, and so on) never clears what you typed. The error
shows inline, in place — the last *valid* render stays on screen above
it — in both the desktop editor bar and the browser's chart-line field.
