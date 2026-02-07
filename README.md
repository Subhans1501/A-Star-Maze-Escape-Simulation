# # A* Search Algorithm: Maze Escape Simulation
### # Intelligent Pathfinding in Dynamic Environments

This project implements an autonomous navigation agent designed to guide a scientist through a complex $15\times15$ research facility maze. It utilizes the **A* Search Algorithm** to calculate optimal paths while adapting to dynamic environmental changes such as randomized obstacles and high-cost trap zones.

---

# # Key Features
* **Heuristic-Driven Search**: Employs Manhattan or Euclidean distance to estimate path costs and ensure efficiency.
* **Dynamic Cost Evaluation**: Features variable movement costs; normal cells cost 1, while "Trap Zones" dynamically increase cost between 10-20.
* **Real-time Replanning**: If the environment changes mid-path (e.g., a new lock or trap), the agent immediately triggers an $A^*$ recalculation from its current coordinates.
* **Performance Analytics**: Tracks Optimal Path length, Total Path Cost, and Time/Space Complexity for every escape task.

---

# # Technical Toolbox
* **Language**: Python (Jupyter Notebook).
* **Logic**: A* Search, Heuristic Optimization, Dynamic Grid Generation.
* **Environment**: FAST School of Computing Simulation.

---

# # Developer Information
* **Developer**: Muhammad Subhan Shahid
* **Affiliation**: FAST-NUCES