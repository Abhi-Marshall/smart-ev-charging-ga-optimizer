# ⚡ EV Charging Station Placement Optimization  

Optimizing the placement of Electric Vehicle (EV) charging stations is critical for building sustainable and accessible smart cities. This project provides a **graph-based optimization framework** that uses **Genetic Algorithm (GA)**, **Simulated Annealing (SA)**, and **Dijkstra’s shortest path** to determine optimal station placement while considering:  

- 🚗 **High EV density zones**  
- 💸 **Budget constraints** (60% allocation model)  
- ⏱️ **Average waiting time**  
- 🛣️ **Traffic and route feasibility**  

The framework is implemented in **Python** using [pymoo](https://pymoo.org/) for GA, with a **Flask web app** for visualization and deployment.  

---

## ✨ Features  

- **Graph-based City Model** → nodes = potential station locations, edges = roads.  
- **Optimization Algorithms** → GA + SA refinement for station placement.  
- **Shortest Path Calculation** → Dijkstra’s algorithm ensures feasible routes to stations.  
- **Budget-aware Deployment** → dynamic allocation of 60% of estimated node budget.  
- **Scalable Pipeline** → runs experiments for different graph sizes.  
- **Web App Integration** → Flask-based interface for real-time results.  

---


---

## 🔍 Module-by-Module Explanation  

### 1. **Graph Modeling (`graph_model.py`)**  
- Represents the city as a graph (nodes = locations, edges = roads).  
- Handles EV density assignment per node.  
- Assigns costs to edges (traffic, distance, etc.).  

### 2. **Shortest Path (`dijkstra.py`)**  
- Implements **Dijkstra’s algorithm** to compute the shortest feasible route from EVs to nearest charging stations.  
- Ensures that drivers can realistically reach stations within battery constraints.  

### 3. **Budget Allocation (`budget_allocator.py`)**  
- Estimates budget per node.  
- Allocates **60% of total budget** for optimization.  
- Distributes budget dynamically based on city size and EV demand.  

### 4. **Optimization (`optimizer.py`)**  
- **Genetic Algorithm (GA)**: generates candidate solutions for station placement.  
- **Simulated Annealing (SA)**: refines GA results to avoid local minima.  
- Uses **multi-objective optimization** (e.g., minimize waiting time, minimize cost, maximize coverage).  
- Implemented with **pymoo (NSGA-II / GA)**.  

### 5. **Pipeline Experiments (`ev_nsgaII.ipynb`)**  
- Contains function `run_experiment(n)` →  
  - Builds graph of size `n`.  
  - Allocates 60% budget.  
  - Runs GA + SA optimization.  
  - Uses **√n pattern** to determine station count.  
  - Evaluates performance metrics.  

### 6. **Flask Web App (`app/`)**  
- **Endpoints**:  
  - `/optimize` → run optimization experiment.  
  - `/results` → display optimal station placement and metrics.  
- **Frontend**: Interactive map/graph visualization of city & chosen station nodes.  
- **Backend**: Runs pipeline and returns results in JSON/HTML.  

---

## 🚀 Getting Started  

### Installation  
```bash
git clone https://github.com/your-username/ev-charge-opt.git
cd ev-charge-opt


