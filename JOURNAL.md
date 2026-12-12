# Advent of Code 2026: working log

> Should I use AI to solve Advent of Code puzzles? No. If you send a friend to the gym on your behalf, would you
> expect to get stronger? Advent of Code puzzles are designed to be interesting for humans to solve - no consideration
> is made for whether AI can or cannot solve a puzzle. If you want practice prompting an AI, there are almost
> certainly better exercises elsewhere designed with that in mind.
>
> — [Advent of Code FAQ](https://adventofcode.com/2026/about#faq_ai)

The solutions are written with the help of Claude Code, and the larger aim is to explore the notlob tooling. Read the
solutions as agentic-conscious project development, not as personal progress.

## Setup
- Project scaffolded with `notlob init` (Python binding).
- Work is on `main` only.
- Created this `JOURNAL.md` to log decisions as we go.

## Day 01
- **Naming:** Counter keys are `k`. I first used `id_` to avoid shadowing the built-in
  `id`, then changed it to `k` because that's what a Counter key is.
- **Products:** `math.prod` over a generator replaces indexing into intermediate lists,
  and single-use variables are inlined.

## Day 02
- **Shared functions:** Part 1 and part 2 both needed the same calculation, so it moved
  out of the parts into one shared function rather than being copied into each.
- **New section:** That function got its own `##Distance` subheading, so it reads as a
  shared helper rather than part of part 1. The part labels were prose only before, so
  they now have subheadings too.
- **Shared walk:** the step-through logic was repeated across the parts, so it moved
  into one shared function under its own `##Travel` section.
- **Counters:** a Counter's subtraction drops exhausted entries on its own, so the
  manual decrement and delete were removed.

## Day 03
- **Naming:** the two points in a pair are `p1` and `p2`, instead of `p` and `q`.
- **Shared search:** both parts run one search and differ by a single argument, so the
  smallest change was a flag rather than a second function.
- **Return value:** the shared helper returns the count directly, since nothing needs
  the individual squares, which removes a step from both parts.

## Day 04
- **Shared search:** both parts use one minimum-period search, so the parts differ only
  in how the input is read.
- **Early exit:** the search stops at the first conflicting colour instead of scanning
  every position, which keeps it fast on the longer input.
- **Slot matching:** `match` handles empty slots with a `None` case and conflicts with a
  guarded case, replacing an `if`/`elif`.

## Day 05
- **Argument order:** `press(button, value)` puts the operation first, like Python's
  `map(func, iterable)`.
- **Branch order:** digits go last, as the catch-all, since `int()` fails on operator
  forms.
- **Shared search:** part 1 is the same search stopped after three rounds, so one fix
  covers both.
- **Bounds:** `int | None` replaces `float` infinity, since presses and limit are whole
  numbers.
- **Names:** `value`, `button` and `result` name the loop's roles, and `nxt` became
  `next_frontier`, since it holds the next round's frontier rather than just "the next
  thing".

## Day 06
- **Shared search:** Day 5 and Day 6 both needed the same breadth-first search, so it
  moved into its own module rather than being copied into both days.
- **Similar shapes:** the grid placement looked like Day 3's cell mapping, but notlob
  shares code by concept, not by shape. The inputs differ, so it stays in Day 6.
- **Names:** `from_adjacent` replaces `from_other`, since it measures from the adjacent
  corner.

## Halfway review
- **Answers:** every day's recorded answers sit in one ignored file, and each day's
  tests compare against them. Day 1 needed a parser because its solver takes numbers
  rather than text.
- **Results:** a check returns one boolean per part, so a failure says which part is
  wrong.
- **Properties:** where a rule should hold for any input, a property states it instead
  of an example. Day 2's distance always lands between 1 and 6, Day 4's barcode bounds
  always hold, Day 3's two counting modes never disagree in the wrong direction, and the
  shared search never loses a state as the limit grows.
- **Links:** prose links to its own sections and to the shared search, so the links
  survive rendering.

## Day 07
- **Method:** the statements form one linear system, solved exactly over fractions,
  since propagating known positions stalls on unknowns.
- **Shared solve:** both axes share coefficients, so one elimination handles both, with
  a pair on the right-hand side.
- **Parsing:** `match` on each line's words replaced the regexes, since the words read
  like the statements and an unknown line now raises.
- **Names:** `name`, `pivot` and `remaining` say what they hold, and `var` is gone.

## Day 08
- **Tracing:** each position is traced back to the seed rather than building the string.
- **Step count:** a closed form finds the step, with one correction, instead of a search
  loop.
- **Settings:** a named tuple replaces the three loose values.
- **Seed rule:** a seed needs at least two letters. The code refuses shorter ones, and a
  property checks it.
- **Essays:** every day opens with a short essay before its first section, as AGENTS.md
  asks.
- **Width:** 120 columns for code and prose.

## Day 09
- **Cells and directions:** a shared `NamedTuple` `Cell` in `cells.lob`, also used by day 3, and an `IntEnum` whose
  values are bits, so a set of directions is one integer mask.
- **Input checks:** tiles fixed in the input are checked against each other first, since propagation only tests open
  tiles.
- **Search:** guess the tile with the fewest options first, and drop a guess as soon as it closes a loop early or cuts
  off a trace.
- **Speed:** the hot loops use plain tuples, since building a `Cell` per neighbour dominated the run time. Contracting
  fixed chains and propagating from a worklist cut the search from about 20 seconds to about 2. A subagent tuned for
  performance reviewed the search and proposed the chain contraction, and I checked its result before applying it.
- **Properties:** deduction consistency, masks, connectivity, walks and repair idempotence are each property-tested.

## Day 10
- **Shared helpers:** grid reading, distances and A* moved into `cells.lob` and `search.lob`. The `bfs` module is now
  `Search`, with breadth-first and A* sections, and the references in days 5, 6 and 10 follow it.
- **Positions:** positions stay `Cell`s. Only the precomputed move tables use lookups, so the search loop never builds
  a position.
- **Dead ends:** a pair with no route to both robots sheltered is treated as infinite. The property test found the crash
  this fixed.
- **Speed:** a subagent tuned for performance profiled the search and proposed the pair bound and the per-robot tables.
  I checked its result before applying it.

## Day 11
- **Instructions as data:** a regex with named groups parses each line once into a named step with an optional
  guard, so the machine is plain data.
- **Light refactors:** folds became `reduce`, single-use helpers were inlined, and literal `if` chains became `match`
  where that reads more clearly.

## Day 12
- **Hierarchical block method:** a flat search would have to build the full expanded map, which is far too large at
  eight expansions. Each room is reduced to distances between its doorways, one level at a time.
- **Shared search:** block distances use the same A* search as Day 10, with a cost function, so there is one search
  implementation.
- **Brute force as the check:** a flat search on small random rooms is the reference the block method must match.
- **Method from a subagent:** a subagent tuned for solving found the hierarchical method. Its answer was checked by
  re-running its script and against brute force.

## Full review
- **Fresh reviewer:** a general-purpose reviewer read the full diff against the project rules. It found one real
  bug: on a fresh clone, a skipped day reported the wrong Part 2 result. Fixed.
- **Prose and names:** its other findings were prose that overstated the search, a magic index in the parser, and
  abbreviated names. All fixed.
- **Refactoring rules:** folds became `reduce`, single-use helpers were inlined, literal `if` chains became `match`,
  and long conditions became guards.
- **Types:** named tuples and enums at the higher levels, plain tuples only in hot loops and lookup tables, and one
  shared `Direction` enum.
- **Names:** spelled out everywhere except hot loops.
- **Shared code:** grid, distance and search helpers live in shared modules, so each day uses one implementation.
- **Properties:** they sit beside the code they test, and their generators must produce cases that can fail for the
  right reason.
- **Subagents:** a subagent tuned for performance and one tuned for solving were used on the hard steps. Each answer
  was re-checked before it was trusted, and the fresh reviewer was briefed on the decisions that mattered.
- **Layout:** the notlob project root is `src/`, so commands run there. Days sit in `advent26/` with titles such as
  `#Advent26 Day01`, so the folder stays visible in each title. Shared helpers sit in `shared/` and are referenced as
  `#Shared Cells`, `#Shared Search` and `#Shared Checks`, so reuse reads as reuse.
