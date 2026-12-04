# Fair water allocation in rural Nepal: Lagrange-Newton vs simulated annealing

A village spring gives a fixed amount of water per day, and 20 households need more than that. How should the water be split so that shortages hurt as little as possible, and vulnerable households are protected? We wrote this as a convex optimisation problem and solved it with two very different methods, a gradient-based Lagrange-Newton solver and simulated annealing, to see how they compare.

Semester project for CO3 *Optimisation and Bio-Inspired Algorithms* (MSc Applied Computational Life Sciences, ZHAW, spring 2026), by Triantafyllia Giora, Spyridon Margomenos, Nicolas Biner and Robin Giacomelli.

![Optimal allocation per household and SA convergence](figures/allocation_and_convergence.png)

## Problem

- **Decision:** daily water volume x<sub>i</sub> for each of 20 households.
- **Objective:** minimise the weighted squared shortfall Σ w<sub>i</sub>(d<sub>i</sub> − x<sub>i</sub>)², where d<sub>i</sub> = 225 L/day is demand (Nepal's rural design standard, 45 L per person) and w<sub>i</sub> ∈ [1.0, 1.8] is a vulnerability weight.
- **Constraints:** the spring yield is used exactly, Σ a<sub>i</sub>x<sub>i</sub> = S = 3,500 L/day, where a<sub>i</sub> ∈ [1.00, 1.25] accounts for pipe losses; and each household gets between the WHO minimum (100 L/day) and its demand.

The problem is strictly convex, so it has exactly one optimum, which makes Lagrange-Newton a ground truth for checking simulated annealing.

## Methods

- **Lagrange-Newton:** `scipy.optimize.minimize(method="trust-constr")` with the analytic gradient. The KKT conditions also give a closed-form "water-filling" solution, x<sub>i</sub> = d<sub>i</sub> − λa<sub>i</sub> / 2w<sub>i</sub>: households that are expensive to serve are cut back more, and vulnerable ones stay closer to demand.
- **Simulated annealing:** a move that transfers water between two households while keeping the spring balance exact, so every state is feasible and no repair step is needed. Linear cooling, 50,000 iterations.

## Results

| | Lagrange-Newton | Simulated annealing |
|---|---|---|
| Objective f* (L²/day²) | 133,446 | 133,475 (+0.02%) |
| Largest per-household difference | – | 3.15 L/day |
| Iterations | 35 | 50,000 |
| Runtime | ~58 ms | ~835 ms |

- Both methods reach the same allocation, as strict convexity predicts. Lagrange-Newton gets there about 14 times faster.
- The Lagrange multiplier λ* ≈ −170.8 is the **shadow price of water**: one more litre per day from the spring lowers the shortage cost by about 171 units, a direct signal for whether improving the source is worth it.
- About 400 of the 3,500 L/day are lost in the pipes. Below about 2,784 L/day of supply, the first household hits the WHO minimum.
- Simulated annealing becomes the better tool once the problem stops being convex, for example with discrete tap placement or non-linear pipe losses.

![Allocation under different supply scenarios](figures/scenarios.png)

## Repository

```text
Code/          Jupyter notebook with both solvers
Report/Code/   the same solvers as plain Python scripts
Report/        LaTeX report (CO3_final.pdf), appendix and figures
Presentation/  final slides
Problem/       project brief and background papers
figures/       plots used in this README
```

## Run it

```bash
git clone https://github.com/triantafylliagiora/water-allocation-optimisation.git
cd water-allocation-optimisation/Code
pip install numpy scipy matplotlib jupyter
jupyter notebook project_script_lagrange.ipynb
```

The full write-up, with derivations and sensitivity analyses, is in [`Report/CO3_final.pdf`](Report/CO3_final.pdf).

Forked from [the-nerd-sloth/co3-semester-project](https://github.com/the-nerd-sloth/co3-semester-project). Released under the Unlicense, see `LICENSE`.
