# Pac-Man Search Lab

A Python academic project for CSAI 301 on search and optimization. It uses original grid mazes to compare how different algorithms collect food, trade solution quality for search effort, and respond to moving opponents.

![Explored cells and final paths for Greedy Best-First and A* on the large maze](results/phase2/figures/explored_informed_large.png)

## Results at a glance

The large maze has **8,576 reachable states**. The cheapest route costs **28**. A* with maze distance and a minimum spanning tree finds it in **108 expansions**, compared with **2,841** for Uniform-Cost Search.

| Method | Large-maze cost | Nodes expanded |
|---|---:|---:|
| Breadth-First Search | 38 | 4,458 |
| Depth-First Search | 116 | 82 |
| Uniform-Cost Search | 28 | 2,841 |
| Iterative Deepening Search | 38 | 157,635 |
| Greedy Best-First, farthest Manhattan | 31 | 2,478 |
| Greedy Best-First, nearest maze distance + MST | 34 | 26 |
| A*, farthest Manhattan | 28 | 1,051 |
| A*, nearest maze distance + MST | 28 | 108 |

Hill Climbing, Simulated Annealing, and a Genetic Algorithm were each tested with 30 fixed seeds per layout. On the large maze, Hill Climbing hit the optimum on 16 of 30 runs. Simulated Annealing, the Genetic Algorithm, and the random-sampling baseline hit it on 30 of 30 runs. Matching the baseline on the official mazes motivated a [larger-maze experiment](results/phase2/scaling_methods.csv).

## Run locally

Use Python 3.10 or later. The CLI and tests use the standard library.

```bash
python main.py -l large -a ucs astar --heuristic h2 --show-path
python main.py -l medium -a hc sa ga --seed 7
python main.py --layout-file example_maze.txt -a astar
python -m unittest discover -s tests -v
```

The experiment runners generate CSVs, figures, and optional GIFs. Use separate output directories to keep the checked-in experiment snapshots available for comparison.

```bash
python -m pip install -r requirements.txt
python run_phase1.py --quick --out reproduced/phase1
python run_phase2.py --quick --out reproduced/phase2
python run_bonus.py --quick --out reproduced/bonus
```

Omit `--quick` to run the full experiments. Full Phase II evaluation uses seeds 0–29, with a separate set of 300 tuning seeds for each setting. Costs, paths, and node counts are deterministic for the recorded runs. Runtime and peak Python allocations depend on the environment.

## Model and algorithms

- **State-space search.** A state contains Pac-Man's grid position and the remaining food bitmask. Four orthogonal moves avoid walls and stationary ghosts. Entering a cell costs 1, or 5 when the cell borders a ghost. BFS and IDS minimize steps, while UCS minimizes weighted cost.
- **Heuristics.** h1 is the Manhattan distance to the farthest pellet. h2 is the shortest maze distance to the nearest pellet plus a minimum spanning tree over the remaining pellets. Both are admissible and consistent for this model, as checked over each official layout's reachable states and transitions.
- **Local search.** A candidate prioritizes the pellets. Weighted shortest-path legs decode the order into real moves, with incidental food removed as it is eaten. The evaluation uses total route cost. Hill Climbing and Simulated Annealing use swap neighbors and the Genetic Algorithm uses tournament selection, order crossover, and swap mutation.

## Adversarial search

The same layouts support a turn-based game with moving ghosts. Pac-Man maximizes cumulative score and the ghosts minimize it. The depth-limited evaluator uses food progress and ghost proximity. Alpha-Beta preserves the backed-up Minimax value at the chosen horizon, and move ordering can change the number of visited nodes.

```bash
python main.py -l large -a bonus --depth 3
python main.py -l large -a minimax --depth 3 --play --ghost-policy adversarial
```

On the large maze at depth 3, all three variants select RIGHT with value **−43.83**. Plain Minimax visits **425** nodes, Alpha-Beta visits **97**, and ordered Alpha-Beta visits **87**. In a [full game with plain Minimax](results/bonus/plain_minimax_demo.txt), Pac-Man clears **8/8 pellets in 26 moves** and scores **634** against the depth-2 adversarial ghost.

| Path | Contents |
|---|---|
| `pacman_search/` | Maze model, algorithms, experiment helpers, and visualization |
| `tests/` | 94 tests covering search, heuristics, seeded optimization, and adversarial play |
| `results/phase1/` | Uninformed search metrics, solutions, and state counts |
| `results/phase2/` | Informed comparison, seed-level data, tuning, and scaling |
| `results/bonus/` | Root-decision benchmarks, game outcomes, and game trees |

## References

- Stuart Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach*, 4th ed., chapters 3–5. [Book and chapter index](https://aima.eecs.berkeley.edu/)
- Python Software Foundation. [Python standard library](https://docs.python.org/3/library/)
- John D. Hunter, *Matplotlib: A 2D Graphics Environment*, 2007. [IEEE](https://doi.org/10.1109/MCSE.2007.55)
