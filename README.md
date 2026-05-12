# Pathfinding Algorithms: Dijkstra & A* on Video Game Maps

Implementation of **Dijkstra's algorithm** and **A\*** to solve pathfinding problems on real video game maps, built in Python as part of a Search & Planning in AI course at the University of Alberta.

---

## Overview

Given a grid-based video game map, a start location, and a goal location, both algorithms find the optimal path. Movement costs vary by direction:
- **Cardinal moves** (N, S, E, W): cost 1.0
- **Diagonal moves**: cost 1.5

Maps are sourced from [movingai.com](https://movingai.com) — the same benchmark used in real pathfinding research.

---

## Algorithms Implemented

### Dijkstra's Algorithm
- Explores nodes in order of cumulative path cost (g-value)
- Guaranteed to find the optimal solution
- Uses a min-heap (priority queue) for the OPEN list and a hash map for CLOSED

### A* with Octile Distance Heuristic
- Extends Dijkstra by adding a heuristic h(s) to guide the search toward the goal
- Uses the **Octile distance** heuristic, which accounts for diagonal movement:

$$h(s) = 1.5 \cdot \min(\Delta x, \Delta y) + |\Delta x - \Delta y|$$

- The heuristic is **consistent** (and therefore admissible), so no node reopening is required
- Significantly fewer node expansions than Dijkstra on all test problems

---

## Results

Both algorithms were benchmarked across 30 test instances on the `brc000d` map.

| Metric | Dijkstra | A* |
|---|---|---|
| Optimality | ✅ Always optimal | ✅ Always optimal |
| Nodes expanded | More | Fewer (heuristic-guided) |
| Running time | Slower | Faster |

**A\* consistently expands far fewer nodes** than Dijkstra, with proportionally faster running times — demonstrating the practical value of an informed heuristic.

The plots below show nodes expanded (left) and running time (right) for each test instance, with Dijkstra on one axis and A* on the other. Points below the diagonal mean A* wins.

| Nodes Expanded | Running Time |
|---|---|
| ![Nodes Expanded](nodes_expanded.png) | ![Running Time](running_time.png) |

---

## Project Structure

```
├── main.py                  # Runs experiments across 30 test instances
├── requirements.txt
├── search/
│   ├── algorithms.py        # Dijkstra and A* implementations + State class
│   ├── map.py               # Map loading, successor generation, plotting
│   └── plot_results.py      # Scatter plot generation
├── dao-map/                 # Video game maps from movingai.com
├── test-instances/
│   └── testinstances.txt    # 30 start/goal pairs for benchmarking
└── heap-tutorial/
    └── heap_tutorial.ipynb  # Tutorial on Python's heapq library
```

---

## Getting Started

**Requirements:** Python 3

```bash
# (Optional) Create a virtual environment
virtualenv -p python3 venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run experiments
python3 main.py
```

Running `main.py` will:
- Execute both algorithms on all 30 test instances
- Verify solution correctness and optimality
- Generate `nodes_expanded.png` and `running_time.png`

---

## Key Concepts

- **OPEN list**: min-heap priority queue of nodes to be explored
- **CLOSED list**: hash map of already-expanded nodes (keyed by a perfect hash: `y × W + x`)
- **f-value**: `f(s) = g(s) + h(s)` — total estimated cost used by A* for ordering
- **Weighted A\* (WA\*)**: scaling the heuristic by a factor > 1 trades optimality for speed

---

## Technologies

- **Python 3**
- `heapq` — priority queue for OPEN list
- `matplotlib` — scatter plot visualization
- `movingai.com` maps — industry-standard pathfinding benchmarks
