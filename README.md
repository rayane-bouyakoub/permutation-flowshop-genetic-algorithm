# Genetic Flow Shop Scheduler

A sophisticated genetic algorithm implementation for solving the **Permutation Flow Shop Scheduling Problem (PFSP)** developed as part of the TOIA (Optimization Techniques and Artificial Intelligence) course at ESI (École nationale Supérieure d'Informatique).

## 🎯 Problem Overview

The Permutation Flow Shop Scheduling Problem involves scheduling **M jobs** on **N machines** where:
- Each job must be processed on all machines in the same order
- The objective is to minimize the **makespan** (total completion time)
- Jobs follow a permutation sequence across all machines

## 🧬 Algorithm Features

### Chromosome Encoding
- **Representation**: Permutation of job indices
- **Example**: `[3, 1, 5, 2, 4]` means Job 3 → Job 1 → Job 5 → Job 2 → Job 4

### Population Initialization
- **Hybrid approach**: α% solutions using modified NEH heuristic + (1-α)% random permutations
- **NEH Heuristic**: Constructive algorithm for high-quality initial solutions

### Selection Methods
- 🎰 **Roulette Wheel Selection**
- 👑 **Elitist Selection**
- ⚔️ **Tournament Selection**
- 📊 **Rank-based Selection**
- 🎲 **Random Selection**

### Crossover Strategies
- **One-Point Crossover**
- **Two-Point Crossover**
- **Uniform Crossover**
- **Correction Algorithm**: Ensures valid permutations by replacing duplicates with missing jobs

### Mutation Operators
- **SWAP**: Exchange two randomly selected jobs
- **INSERT**: Remove a job and reinsert at different position

## 📊 Performance Results

### Taillard Benchmark Results
| Instance Size | Best RDP* | Average RDP* |
|---------------|-----------|--------------|
| 20×5 | 0% | 0.06% |
| 20×10 | 0% | 0.45% |
| 20×20 | 0.05% | 0.35% |
| 50×5 | 0% | 0.09% |
| 50×10 | 1.25% | 2.03% |
| 100×5 | 0% | 0.12% |

*RDP: Relative Deviation Percentage from best known solution

## 🛠️ Implementation Details

### Hyperparameters
- **Population Size**: 50-100 individuals
- **Selection Size**: 20-50 individuals
- **Crossover Probability**: 0.5-0.9
- **Mutation Probability**: 0.001-0.3
- **Generations**: 50-100
- **Alpha (NEH ratio)**: 0.1-1.0

## 🏆 Key Achievements

- **Perfect Solutions**: Achieved optimal makespan (0% RDP) on multiple Taillard instances
- **Robust Performance**: Consistent results across different problem sizes
- **Automated Optimization**: Intelligent hyperparameter tuning
- **Comprehensive Testing**: Validated on standard benchmark problems

## 📄 License

This project is developed for academic purposes as part of coursework at ESI.