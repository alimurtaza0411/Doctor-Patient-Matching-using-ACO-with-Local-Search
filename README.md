# Doctor-Patient Matching with Ant Colony Optimisation and Local Search

A C++ implementation of an improved Ant Colony Optimisation (ACO) algorithm for the **Doctor-Patient Combined Matching Problem (DPCMP)**. Patients are pre-grouped by similar symptoms, and each candidate group has a satisfaction score. The task is to choose groups so that every patient is treated exactly once and total satisfaction is as high as possible. This is a weighted set-partitioning problem, which is NP-hard.

## How it works
- **Graph:** candidate groups are nodes, and an edge joins two groups that share no patient.
- **Construction:** ants only pick groups whose patients are all still untreated, so every solution is feasible. The rules are Ant Colony System rules (alpha 1, beta 2, rho 0.2, q0 0.99) with local pheromone updates.
- **Local search ("random restructure"):** drop the last few groups of a solution, rebuild them, and keep the result if satisfaction improves.
- **Fair comparison:** the baseline is random feasible construction, and every method gets the same 10-second CPU budget per run.

## Results
On the included instance (120 candidate groups over 40 patients; exact optimum 24,867.28, computed by dynamic programming), the average gap to the optimum was:

| Method | Gap to optimum |
|---|---|
| Random construction | 0.88% |
| ACO | 0.26% |
| ACO + local search | 0.14% |

![Satisfaction per run](./plot1.png)

![Satisfaction comparison](./plot2.png)

## Files
- `AntColonyOptimizationLS.cpp`: the solver
- `Input.txt`: problem instance
- `Project Report.pdf`: full report

## Run
```bash
g++ -O2 AntColonyOptimizationLS.cpp -o aco
./aco < Input.txt
```

## Contributors
1. Abhinav Bharali
2. Alimurtaza Merchant
3. Naveen Shenoy
4. Pratham Nayak
