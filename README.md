# Edison Puzzle Solver

A gear-and-number puzzle in the spirit of the classic Calibron-style dial puzzles.
Each gear carries a ring of numbers, and the number sitting under the brass pointer
is the one that counts. Rotate the gears until their values add up to the target
exactly — or press **Solve it for me** and watch a backtracking search find a
combination and walk the gears to it, one click at a time.

Every puzzle is generated around a known solution, so a solution always exists
unless you lock a gear on the wrong number — in which case the solver will tell
you the puzzle has become unsolvable.

## Features

- **Three difficulties** — Easy (4 gears, 6 numbers each), Medium (5 gears,
  7 numbers each), and Hard (6 gears, 8 numbers each), with wider, larger
  number ranges as the difficulty rises. Generated puzzles are screened so
  the starting position cannot be fixed by rotating a single gear.
- **Rotate gears** with the `−` / `+` buttons under each dial. The selected
  number is highlighted at the top of the gear and repeated in its hub.
- **Lock gears** you are confident about. Locked gears cannot rotate, and the
  solver has to work around them.
- **Live scoreboard** — target, current total, difference (`+12 to go`,
  `5 over`, or `0 ✓`), and your move count, plus the running equation
  (for example `7 + 12 + 3 + 15 + 9 = 46 (target 52)`).
- **Solver** — a backtracking search with min/max pruning that finds positions
  hitting the target exactly, then animates the solution gear by gear,
  reporting how many rotations it took and how many combinations it checked.
  It can be stopped mid-animation, and it reports honestly when locked gears
  make the puzzle unsolvable.
- **Hint button** — highlights one gear and tells you which way to turn it,
  based on the solver's solution from the current position.
- **New puzzle**, **Shuffle positions** (same gears and target, fresh starting
  positions), and **Reset** (back to the starting positions, all unlocked).
- **Win state** — a banner confirms the exact hit and how many moves it took.
- **Keyboard accessible** — Tab to a gear, rotate with the arrow keys or
  `+` / `−`, and lock or unlock with `L`. Status updates are announced to
  screen readers, and animations respect `prefers-reduced-motion`.
- **Polished dark UI** that adapts from desktop down to phone widths.

## How to run locally

No build step, no dependencies, and no internet connection needed.

1. Download or clone this repository.
2. Open `index.html` in any modern web browser (double-click the file, or
   drag it into a browser window).

That is the whole setup — the page is a single self-contained file with all
styles and logic inline.

## How the solver works

The solver treats each gear's position as a choice and searches depth-first
(backtracking) for a combination whose values sum to the target:

- Locked gears contribute a fixed value and are never moved.
- For the gears still to come, the smallest and largest sums they can
  contribute are precomputed, so any branch that can no longer reach the
  target is pruned immediately.
- Each gear tries the positions closest to its current one first, so the
  first solution found tends to need few rotations.
- The reported step count is the total number of single-click rotations
  (shortest direction per gear) needed to reach the solution.

## Project structure

```
edison-puzzle-solver/
├── index.html   # the entire app: markup, styles, and logic
├── README.md    # this file
└── LICENSE      # MIT license
```

## Author

Shimran Alam

## License

MIT — see [LICENSE](LICENSE).

**Play:** https://shimrana00-ux.github.io/edison-puzzle-solver/
