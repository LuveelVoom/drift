# Building drift searches

0. [Surveying a whole rule](#0-surveying-a-whole-rule)
1. [What drift does](#1-what-drift-does)
2. [Anatomy of an input file](#2-anatomy-of-an-input-file)
3. [Building one, step by step](#3-building-one-step-by-step)
4. [Reading the results](#4-reading-the-results)
5. [Recipes](#5-recipes)
6. [Troubleshooting](#6-troubleshooting)
7. [Reference](#7-reference)

**In a hurry?** `./drift survey RULE` runs a standard set of searches for you
(next section). Read on when you want a search of your own.

## 0. Surveying a whole rule

    ./drift survey B3/S135                    # 10 minutes on every core
    ./drift survey B3/S135 --minutes 30 --threads 8
    ./drift survey B3/S135 --resume --minutes 30   # carry on where it stopped

This first runs random soups for 10 seconds to find the rule's common
spaceships (`--census`; give your own with `--ship FILE` or `--ship 'RLE'`).
Then it runs these searches together:

| search | looks for |
|---|---|
| `osc` | oscillators, catalysts and signals still travelling from one spark (6 cells in 4x4) |
| `sparky` | oscillators that throw a spark into empty space |
| `drifters` | disturbances that keep moving onto fresh cells: wires, signals, drifters |
| `converter` | a spark in, another spark out, and the still life recovers |
| `SHIP-eaters`, `SHIP-converter`, `SHIP-drifter` | per spaceship: eaters, ship converters, ship → signal; the limits grow with the ship |

All the searches share the cores, and when one finishes its threads move to
the ones still running. Each search starts small and gets deeper: when one is
complete and time is left, the next level starts as `NAME-2` (2 more changed
cells, a box 1 larger each way), then `NAME-3`, and so on, each with its own
results. A level that keeps nothing is rerun in place instead (with 4 more cells
and a box 2 larger if it found nothing at all: its limits were too small for
the rule). When time is up, each unfinished search saves a checkpoint, so
`--resume` carries on with it, deeper levels included. Then `finish.py` checks
each search's results (most promising first, at most `--finish-minutes`,
default 3). Everything goes into `surveys/RULE/`:

- `SUMMARY.md`: what each search found; the oscillators by period and the
  smallest catalysts across all searches; the best patterns of each search;
- `NAME-finished.txt`: complete patterns;
- `NAME.cfg`: the config, ready to run or edit on its own.

`--list` shows the searches without running them, and `--jobs osc,sparky`
picks some of them.

## 1. What drift does

You give drift two things:
- a **still life**, usually only a small part of one;
- a **spark**: a few cells that differ from it in generation 0.

Every cell you don't specify is **unknown**. drift runs the spark forward a
generation at a time, branching on each unknown cell the next generation
depends on, with the still life kept stable. A branch ends when it outgrows
the size limits or becomes an **oscillator**, a **fizzle** (the still life
recovers) or **max gen** (still going).

Raw results fix only the cells drift needed; `tools/finish.py` (run for you)
completes, re-simulates and sorts them.

## 2. Anatomy of an input file

A config is `option = value` lines (`#` comments), with the pattern last,
after `pattern:`. This one is `examples/beehive-spark.cfg`:

```
rule = B3/S23               # any B/S, INT (e.g. B2-a3/S12) or MAP rule
max-changed = 6             # at most 6 cells may differ from the still life...
size = 4x4                  # ...and they must fit in a 4 wide x 4 high box
skip = fizzle               # don't keep: oscillator, fizzle, stable, maxgen
per-rotor = 3               # at most 3 raw results per distinct oscillator

clear = r -4 -2 -1 5        # rows -4..-1, cols -2..5: empty space

pattern:
x = 4, y = 4, rule = LifeHistory
B2AB$A2BA$B2AB$3BC!
```

Run it with `./drift examples/beehive-spark.cfg`; it takes about a second.
Any option can also go on the command line, where it overrides the file
(`--max-changed 8`).

## 3. Building one, step by step

### Step 1: draw the starting pattern

Draw it in LifeHistory (only for drawing; the search rule is set in the config):

| state | means |
|---|---|
| 0 | **unknown**: drift may build here |
| 1 | alive (in the still life) |
| 2 | known dead (empty) |
| 3 | **the spark**: alive in gen 0 only |
| 4 | dead in gen 0 only (a spark that removes a live cell) |
| 5 | alive, never allowed to change |
| 6 | dead, never allowed to change |

Three rules of thumb:
- **Undrawn cells are unknown, not dead.** Draw empty space in state 2, or add
  a `clear` region.
- **drift can only build where cells are unknown.** Leave unknown cells next
  to the spark wherever something may be built. A spark boxed in by state-2
  cells just evolves on its own, and drift warns you about this.
- **What you draw must already be stable.** drift says which cell isn't.

### Step 2: put it in a config

Put the RLE after `pattern:`, or write `pattern = my.rle`. Then set the rule
and the limits.

**Limits** (`max-changed`, `size`) decide how big the disturbance may get.
Start small and widen them if nothing is found. A bigger spark needs bigger
limits: the spark's own cells count too.

### Step 3: add regions

Region coordinates are (row, col) from the pattern's top-left cell, i.e. y
before x (the cell at x=14, y=6 is `p 6 14`); rows go down, negative values are
above or to the left. drift warns when a region misses the pattern but its
row/column swap would hit it, and when a region lies outside the search space.

![beehive-spark](img/beehive-spark.svg)

| option | effect |
|---|---|
| `clear = REGION` | the cells are dead: empty space nothing may be built in |
| `no-change = REGION` | these cells may never change |
| `no-count = REGION` | changes here don't count towards the limits (can make the search explode) |
| `no-check = REGION` | the still life needn't be stable here |
| `must-reach = REGION` | only keep results that change some cell here |

REGION is one of:
- `r R0 C0 R1 C1`: a rectangle;
- `p R C`: one cell;
- `l R0 C0 R1 C1`: a line;
- `t R0 C0 R1 C1 R2 C2`: a triangle.

Every region option can be given more than once.

### Step 4: check it

    ./drift my.cfg --dry-run                  # the settings and starting picture
    python3 tools/render.py my.cfg my.svg     # a picture with the regions coloured

In the dry-run picture:
- `o`: alive
- `.`: dead
- `,`: unknown
- `1`: spark (alive in gen 0 only)
- `0`: dead in gen 0 only

Warnings appear above the picture.

### Step 5: run it

    ./drift my.cfg

drift searches, saves `my-results.txt` and `my-results.jsonl`, then finishes
them into `my-finished.txt`.

| option | effect |
|---|---|
| `max-steps = N` | stop after about N steps; around 3·10⁸ steps per second is typical |
| `--checkpoint run.ckpt` | save progress, and on Ctrl-C (resume with `--resume run.ckpt`) |
| `--max-time SECONDS` | stop after this long; with `--checkpoint` the rest is saved for `--resume` |
| `--threads-file FILE` | read the thread count from FILE every second, so you can change it mid-run (`echo 4 > FILE`) |
| `--no-finish` | skip the finishing step |

## 4. Reading the results

**`my-finished.txt`** is the file to open. It has one pattern per distinct
result, in sections, best first:

| section | meaning |
|---|---|
| Clean oscillators | the spark starts an oscillator and the still life loses nothing. With `must-reach` regions, the oscillator's own cycle has to reach them (sparky). |
| Catalysts | the spark is absorbed and the still life recovers exactly |
| Spaceship converters | the still life recovers and only spaceships leave |
| Signals | something is still travelling with a fixed shape |
| Max-gen reactions | still running at max-gen; the still life is complete and the reaction is checked up to max-gen only, fewest active cells first |

Each pattern is **generation 0** (still life plus spark), shrunk to as few
cells as possible.

After those comes "Oscillators found in damaging reactions". When the spark
breaks part of the still life, what's left can still be a real oscillator.
This section lists each one on its own, without the spark and with the
smallest stator found, once per rotor. In B3/S23, rotors that aren't in the
known rotors list come first and are marked.

**Trivial oscillators** (rotor parts more than 2 cells apart, which can't
interact) are split, and each part is listed on its own under "Oscillators
found"; `--keep-trivial` lists them whole. Parts 2 or fewer cells apart stay
together.

**Sparky and open oscillators.** Oscillator comments give these numbers:
`open`, the share of rotor cells an outside object can get next to; `spark
depth`, how far such a rotor cell is from the stator (2+ is a free spark, 9 means
no stator); `touch cells`, the always-dead outside cells that see the rotor but
not the stator; `spark gap`, how far a detached spark (touching cells with no stator
cell) is from everything else alive in its phase, with its size in brackets.
`finish.py --sort sparky` puts the
largest gaps first, then the deepest sparks; `--sort open`
puts the most reachable rotors first (the default is `--sort period`). The numbers
are geometry only, so they work in any rule. To get this order from the
finishing step of a search, use `sort = sparky` in the config or
`drift my.cfg --sort sparky`. `--limit` is applied using the
unshrunk patterns, whose stators can differ from the shrunk ones, so raise it
if a sparky pattern might be missing.

`--sort settle` (or `sort = settle`) puts the longest reactions first: oscillators
by the generation they start cycling, catalysts by the generation the still life
is back.

**Not seeing the same rotors twice.** Add `rotor-db = life-rotors.txt` to your
configs, using one file per rule (`survey.py --rotor-db FILE` does this for a
whole survey). Oscillators with a rotor in the file aren't printed, and finish.py
adds what it lists, so later runs only finish new rotors (the search itself is
no faster). Rotors cut off by `--limit` or not completed aren't saved, so a rerun
shows the next page. One rotor with different stators counts once. Refused for
non-isotropic rules (the rotor descriptor folds reflections).

Last is "Damaging oscillators": the reactions themselves, with the spark that
broke part of the still life. `finish.py --clean-only` leaves
out both, `--max-cells N` drops big patterns, and `--all` adds oscillators
that don't reach a `must-reach` area in their own cycle. Catalysts whose reaction
area is more than 8 cells long (often a signal running along a short wire) are
listed after the others, marked with their reaction area; `--all` drops that
ordering.

**`my-results.txt`** holds drift's raw results: partial patterns, with unknown
cells left open. Useful lines:

| line | meaning |
|---|---|
| `rotor:` | the oscillating cells (Hickerson's rotor descriptor) |
| `changes:` / `sizes:` | changed cells and their bounding box, per generation; compare with your limits |
| the picture | `o` alive, `.` dead, `,` unknown, `1`/`0` the spark |

## 5. Recipes

These are tested; their configs are in `examples/` and `results/`.

### Oscillators from a spark

**Draw** one spark cell (state 3) and nothing else; drift designs the stator
too. Use `skip = fizzle, stable` and `min-period = 4`.

![spark](img/spark.svg)

In 22 s this found 180 B3/S23-a5 oscillators, p4 to p15:

![p15](img/result-p15.svg)

### Next to a known object

**Draw** the object in states 1/2, and a spark with unknown cells beside it
(`examples/beehive-spark.cfg`).

**A spark arriving from outside** (`results/tspark.cfg`): leave one known-dead
cell between the spark and the unknown area, so nothing is built touching it.

### Sparky oscillators

**Draw** a spark, then add:

    clear = r -60 -60 -1 60          # empty above row 0
    must-reach = r -60 -60 -1 60     # the reaction must reach into it

`finish.py` keeps only oscillators whose own cycle reaches that area.

![sparky](img/sparky.svg)

### Catalysts

Keep fizzles: `skip = oscillator, stable` (or just `skip = stable`). They end
up under "Catalysts", longest reaction first. Long, thin fizzles are left out,
because they are nearly always a signal running along a short wire.

### Converters

**Draw** a spark (or a glider) in empty space, then:
- keep only travelling results (`skip = oscillator, fizzle, stable`);
- set `per-rotor = 0`;
- give the escapee room (`margin = 50`);
- set `max-gen = 120`, so only clean departures survive the size limit;
- set `size` large enough for the object leaving plus the reaction,
  e.g. `14x14`.

See `results/tspark-converter.cfg` and `results/glider-converter.cfg`.

![converter](img/converter.svg)

### Wires

**Draw** a spark, then set `margin = 50`, `max-gen = 80` and
`skip = oscillator, fizzle, stable`. Then:

    python3 tools/wirecheck.py my-results.jsonl           # which tracks repeat
    python3 tools/wirebuild.py my-results.jsonl --n N --out wire.rle

`wirebuild.py` requires the signal to repeat at least 3 times, finds an
exactly periodic wire for it with SAT, and tests a single signal on a long
copy. `--out` writes a finite wire (`--periods`, default 10) with stable end
caps and a signal on it.

`push = right c/2 3` forces a direction and speed. DIR can be `se` or a vector
such as `1,2`; a speed of `0` keeps the disturbance within the slack.

![wire](img/result-wire.svg)

### Drifters (any speed, any direction)

**Draw** a spark (or a glider), then add:

    skip = stable, oscillator
    no-rechange = 8,80        # a cell can't change again 8..80 gens later
    per-rotor = 0
    margin = 40

The disturbance has to keep moving onto fresh cells, but nothing fixes its
speed or direction. Long fizzles are drifters that ran into a dead end: in
HighLife, one spark cell gives a 5c/6 diagonal signal that runs along a wire
and is eaten at the end (`../findings/B36-S23/`). A disturbance that repeats
3 times can be made into a wire with `wirebuild.py` (see Wires).

### Glider reactions

**Draw** a glider in state 3, with dead cells behind it and unknown cells
ahead (`results/glider.cfg`). The results are glider eaters (catalysts),
oscillators started by the glider, and with the converter settings,
reflectors.

For a glider that really comes from infinity, every cell within 2 of its
past path must be empty, not just the cells behind it, and `no-rechange` (if
used) must be at least 8 for a glider: a free glider changes some cells
again 4 to 7 gens later. `examples/q4i-glider-drifter.cfg` does both.

### Glider to anything (escapes)

To find reactions where the still life is rebuilt while something active is
left outside it (a glider turned into a pi, a spark heading away), make the
empty space the output goes into `no-count` and add `escape`:

    no-count = r -900 -900 900 4     # empty space left of column 5
    escape

A branch then stops, as an `escape` result, as soon as every changed cell is
in no-count space after the reaction has touched the counted area. Without
`escape` such a branch runs on and is lost when the output comes back and
breaks the limits. `finish.py` lists them under "Escapes" with what is
outside at that generation. In HighLife, a glider hitting a pond and block
with the two eaters unknown (20 changed cells in 8×8) finds the glider-to-pi
reaction in about a minute.

### Spark converters

A spark converter is a still life that takes a spark, makes one somewhere else
and restores itself. drift prints such a fizzle when `output-dist` is set, and
finish.py lists it with the other catalysts (of any size, when the config has
`output-dist`), with `output dist N (clean M) at gen G` in its comment. `dist`
counts every cell outside the still life; `clean` counts only cells a receiver
could use without touching the still life.

To search for them, clear only the side the spark comes from:

    clear = r -60 -60 60 -1
    max-box = 10x10             # abandon backgrounds that can't fit 10x10
    output-dist = 3             # drop fizzles with no output 3 cells away
    skip = oscillator, stable
    per-rotor = 0

`max-box` changes the search and loses still lifes that don't fit that W x H box
(it isn't tried rotated). `output-dist` only filters the output.

### All results in one pattern

`--sheet` (or `sheet = yes` in the config) makes finish.py also write
`my-sheet.rle`: the patterns of every listed section in one RLE, 10 per row,
11 cells apart, with a `#C` line per pattern giving its top-left corner and its
comment. It takes all results of a section, not just the first `--limit`; those
past the limit aren't shrunk. `--sheet-kinds catalyst,clean` (or `sheet-kinds =`)
picks the sections. Run on its own, `finish.py --sheet FILE` names the file.

Filters (drift options or config settings of the same name):

| setting | keeps | applies to |
|---|---|---|
| `sheet-min-period N`, `sheet-max-period N` | period N or more / at most N | oscillator sections |
| `sheet-min-spark-gap N` | spark gap N or more (as in `--sort sparky`) | oscillator sections |
| `sheet-min-dist N`, `sheet-min-clean-dist N` | output N or more cells from the spark (any / clean) | catalysts |
| `sheet-min-gens N`, `sheet-max-gens N` | reaction length (catalysts) or first cycling gen (oscillators) | catalysts, oscillators |
| `sheet-max-cells N` | at most N cells | everything |

A filter only applies to the sections listed for it. Without `sheet-kinds`, the sheet holds just
the sections the given filters apply to, so `--sheet --sheet-min-period 10` gives the oscillators
of period 10 or more, and adding `--sheet-min-dist 6` adds the catalysts reaching 6 cells. The
values are measured on the pattern in the sheet (shrunk, or unshrunk past `--limit`).

### Gutter symmetry

There's no `gutter` setting, but it can be set up. Use `symmetry = hor` (or
`vert`) and `symmetric-start`, with a pattern of odd height (odd width for `vert`)
so that the mirror line runs through a row of cells. Then keep that row dead,
giving the row number within the pattern:

    clear = r 3 -30 3 30        # the axis row of a 7-row pattern
    no-change = r 3 -30 3 30

An even height mirrors between two rows, with no gutter. Without `no-change`, a
rule with even births can turn the axis on.

### Symmetric billiard tables

`examples/billiard-rot180.cfg`: the centre is dr2's `4` cells (unknown and
unchecked), with `symmetry = rot180` and `pattern-no-count`.

## 6. Troubleshooting

| you see | it means | try |
|---|---|---|
| "Nothing was printed … furthest any got was generation 5" | the disturbance outgrew the limits almost at once | larger `max-changed` / `size`; the spark's own cells count |
| warning "every cell within 2 of the spark is known" | the spark is boxed in by drawn cells | leave unknown cells next to the spark |
| "pattern background is not stable at row R, col C" | what you drew isn't a still life | fix that cell, or leave its neighbours unknown |
| "Results were found but none passed the output filters" | they were skipped | check `skip`, `min-period`, `must-reach` |
| finished file has only "damaging oscillators" | every oscillator found breaks the still life | `skip = stable` to also keep catalysts; move the spark; loosen the limits |
| the search takes forever | the limits are too loose | `max-steps`, smaller limits, `symmetry` |
| a result doesn't run as expected | it's a raw (partial) result | use `my-finished.txt` |

## 7. Reference

**dr2 characters**, an alternative to RLE:

| char | still life | gen 0 | |
|---|---|---|---|
| `o` / `.` | alive / dead | same | |
| `1` / `0` | dead / alive | alive / dead | the spark |
| `,` `?` | unknown | unknown | |
| `O` `:` `s` | alive / dead / unknown | same | never changes |
| `3` `2` `4` | alive / dead / unknown | same | not checked for stability |

**Main options** (all of them: `./drift --help`):

| option | effect |
|---|---|
| `max-changed`, `size WxH` | size limits |
| `max-gen`, `margin` | how long a disturbance may run (500), and the room around the pattern (30) |
| `symmetry` | none, hor, vert, diag, rot90, rot180, plus, x, full (background only) |
| `symmetric-start` | with `symmetry`, also mirror the spark (gen-0 cells), so only one copy needs drawing |
| `push "DIR SPEED [SLACK]"` | force motion |
| `skip`, `min-period`, `per-rotor`, `max-results`, `only-new` | what is kept |
| `max-steps`, `threads`, `checkpoint`, `resume` | running |
| `no-finish`, `no-save`, `out` | output files |

dr2 users: see [DR2.md](DR2.md).
## 