# Galton

An interactive Galton board (bean machine) demonstrating how the binomial
distribution converges to the normal curve. A single, self-contained HTML
file — no build step, no dependencies.

## Usage

Open `galton-board.html` in any modern browser.

- **Drop 1** — release a single ball
- **Start / Stop** — stream the chosen number of balls / pause
- **Restart** — clear all counts
- Sliders for number of balls, rows of pegs (the binomial *n*), and drop speed

Balls bounce left or right with equal probability at each peg row. The bin a
ball lands in equals its number of right-bounces — a Binomial(*n*, ½). Counts
per bin are shown as auto-scaled bars with the theoretical curve overlaid.
