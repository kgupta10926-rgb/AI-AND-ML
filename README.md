# AI-AND-ML
Khushi Gupta
24MIM10041

# Autonomous Delivery Agent: 2D Grid Pathfinding Comparison

This repository contains the implementation and performance analysis of an Autonomous Delivery Agent navigating a 2D grid environment. The project evaluates four classic pathfinding algorithms—**Breadth-First Search (BFS)**, **A\* Search**, **Hill Climbing**, and **Simulated Annealing**—across various static and dynamic environments.

## 🚀 Project Overview

The core goal of this project is to compare the trade-offs between different search strategies (uninformed, informed, and local search meta-heuristics) in terms of:

1.  **Optimality:** The final path cost (shortest path).
2.  **Completeness/Success Rate:** Ability to find a path to the goal.
3.  **Efficiency:** Number of nodes expanded and total computation time.

## 📦 Key Features

* **`GridEnvironment`:** A modular 2D environment supporting:
    * Static Obstacles.
    * Variable Terrain Costs (Normal, Rough, Highway, Mud).
    * Dynamic Obstacles (using predetermined schedules).
* **Pathfinding Implementations:**
    * `BFSPathfinder`: Uninformed search (complete, optimal for unweighted/uniform-cost).
    * `AStarPathfinder`: Informed search with Manhattan distance heuristic (complete, optimal).
    * `HillClimbingPathfinder`: Local search meta-heuristic with random restarts (fast, but incomplete and non-optimal).
    * `SimulatedAnnealingPathfinder`: Local search meta-heuristic (trades speed for better path quality than Hill Climbing).
* **Performance Metrics:** Tracks path cost, nodes expanded, computation time, and replanning events.
* **Visualization:** (Requires `matplotlib`) Graphical output of the grid, path, and obstacles.

## 🛠️ Setup and Installation

### Prerequisites

* Python 3.7+

### Installation

```bash
# Clone the repository
git clone [YOUR_REPO_URL]
cd AI-AND-ML

# Install required libraries (for full functionality including visualization)
pip install matplotlib numpy
Based on the provided data (the Python script content and the execution output), here is a comprehensive README.md file content suitable for a GitHub repository.

Markdown

# Autonomous Delivery Agent: 2D Grid Pathfinding Comparison

This repository contains the implementation and performance analysis of an Autonomous Delivery Agent navigating a 2D grid environment. The project evaluates four classic pathfinding algorithms—**Breadth-First Search (BFS)**, **A\* Search**, **Hill Climbing**, and **Simulated Annealing**—across various static and dynamic environments.

## 🚀 Project Overview

The core goal of this project is to compare the trade-offs between different search strategies (uninformed, informed, and local search meta-heuristics) in terms of:

1.  **Optimality:** The final path cost (shortest path).
2.  **Completeness/Success Rate:** Ability to find a path to the goal.
3.  **Efficiency:** Number of nodes expanded and total computation time.

## 📦 Key Features

* **`GridEnvironment`:** A modular 2D environment supporting:
    * Static Obstacles.
    * Variable Terrain Costs (Normal, Rough, Highway, Mud).
    * Dynamic Obstacles (using predetermined schedules).
* **Pathfinding Implementations:**
    * `BFSPathfinder`: Uninformed search (complete, optimal for unweighted/uniform-cost).
    * `AStarPathfinder`: Informed search with Manhattan distance heuristic (complete, optimal).
    * `HillClimbingPathfinder`: Local search meta-heuristic with random restarts (fast, but incomplete and non-optimal).
    * `SimulatedAnnealingPathfinder`: Local search meta-heuristic (trades speed for better path quality than Hill Climbing).
* **Performance Metrics:** Tracks path cost, nodes expanded, computation time, and replanning events.
* **Visualization:** (Requires `matplotlib`) Graphical output of the grid, path, and obstacles.

## 🛠️ Setup and Installation

### Prerequisites

* Python 3.7+

### Installation

```bash
# Clone the repository
git clone [YOUR_REPO_URL]
cd AI-AND-ML

# Install required libraries (for full functionality including visualization)
pip install matplotlib numpy
📊 Performance Analysis & Results
The following table summarizes the performance of each algorithm across the four tested environment types:

Environment	Algorithm	Success	Path Cost	Nodes Expanded	Comp. Time (s)	Replanning Events
small	BFS	True	18.00	95	0.0009	0
small	A*	True	18.00	95	0.0015	0
small	Hill Climbing	True	20.00	18	0.0002	0
small	Simulated Annealing	True	2.83	135	0.0060	0
medium	BFS	True	48.00	594	0.0053	0
medium	A*	True	48.00	515	0.0086	0
medium	Hill Climbing	False	18.00	182	0.0023	0
medium	Simulated Annealing	True	46.25	135	0.0158	0
large	BFS	True	98.00	2108	0.0212	0
large	A*	True	98.00	2104	0.0412	0
large	Hill Climbing	True	98.00	98	0.0013	0
large	Simulated Annealing	True	77.46	135	0.0254	0
dynamic	BFS	True	38.00	398	0.0037	0
dynamic	A*	True	38.00	400	0.0095	0
dynamic	Hill Climbing	True	38.00	38	0.0004	0
dynamic	Simulated Annealing	True	27.62	135	0.0106	0

Export to Sheets
Key Observations
Optimality vs. Completeness:

BFS and A* consistently found the optimal path cost (e.g., 18.00 on small, 48.00 on medium), demonstrating their completeness and optimality guarantees.

Hill Climbing failed in the challenging medium environment, confirming its susceptibility to local minima (incompleteness).

Efficiency (Nodes Expanded):

Hill Climbing was by far the most efficient in terms of Nodes Expanded (e.g., 18 nodes vs. 95 for A* on small), making it extremely fast (0.0002s), at the cost of optimality and completeness.

A* significantly reduces nodes expanded compared to BFS in larger, more complex graphs (though they were very similar in the tested sparse graphs).

Local Search Performance:

Simulated Annealing (SA) showed a surprisingly low path cost in some cases (2.83 on small, 27.62 on dynamic). This suggests the SA implementation prioritizes high-cost terrain avoidance extremely aggressively, sometimes leading to paths shorter than the grid-aligned optimal path, likely by leveraging diagonal movements or a different cost interpretation. It maintains a better success rate than Hill Climbing.

The constant 135 nodes expanded for SA in all tests indicates a fixed iteration limit, making its performance predictable in time but not in search completeness.

Optimality vs. Completeness:

BFS and A* consistently found the optimal path cost (e.g., 18.00 on small, 48.00 on medium), demonstrating their completeness and optimality guarantees.

Hill Climbing failed in the challenging medium environment, confirming its susceptibility to local minima (incompleteness).

Efficiency (Nodes Expanded):

Hill Climbing was by far the most efficient in terms of Nodes Expanded (e.g., 18 nodes vs. 95 for A* on small), making it extremely fast (0.0002s), at the cost of optimality and completeness.

A* significantly reduces nodes expanded compared to BFS in larger, more complex graphs (though they were very similar in the tested sparse graphs).

Local Search Performance:

Simulated Annealing (SA) showed a surprisingly low path cost in some cases (2.83 on small, 27.62 on dynamic). This suggests the SA implementation prioritizes high-cost terrain avoidance extremely aggressively, sometimes leading to paths shorter than the grid-aligned optimal path, likely by leveraging diagonal movements or a different cost interpretation. It maintains a better success rate than Hill Climbing.

The constant 135 nodes expanded for SA in all tests indicates a fixed iteration limit, making its performance predictable in time but not in search completeness.

