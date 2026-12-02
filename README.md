# Vehicle Routing Problem Using Genetic Algorithm

## Project Overview

This project solves the **Vehicle Routing Problem (VRP)** using a Genetic Algorithm. The objective is to find efficient routes for multiple vehicles to visit a set of locations while minimizing the total travel distance and balancing the distance traveled by each vehicle.

The project uses randomly generated locations and a fixed depot. The Genetic Algorithm searches for an optimized routing solution and visualizes the vehicle routes using Matplotlib.

## Objectives

- Minimize the total distance traveled by all vehicles.
- Distribute locations among multiple vehicles.
- Balance the distance traveled by each vehicle.
- Generate optimized vehicle routes using a Genetic Algorithm.
- Visualize the routes and locations graphically.

## Technologies Used

- Python
- NumPy
- Matplotlib
- DEAP (Distributed Evolutionary Algorithms in Python)
- Google Colab / Jupyter Notebook

## Features

- Random generation of locations.
- Fixed depot location.
- Multiple vehicle route planning.
- Genetic Algorithm optimization.
- Fitness evaluation based on total distance and route balance.
- Graphical visualization of optimized routes.

## Algorithm Used

The project uses a **Genetic Algorithm**, an optimization technique inspired by natural selection.

The algorithm includes:

1. **Population Initialization** – Creates an initial population of possible routing solutions.
2. **Fitness Evaluation** – Calculates total distance and the balance penalty for each solution.
3. **Selection** – Selects individuals using tournament selection.
4. **Crossover** – Combines solutions using partially matched crossover.
5. **Mutation** – Randomly shuffles route indices to explore new solutions.
6. **Optimization** – Repeats the process across generations to find a better routing solution.
7. **Visualization** – Displays the best vehicle routes.

## Project Configuration

- Number of locations: 20
- Number of vehicles: 3
- Depot coordinates: (50, 50)
- Location coordinates: Randomly generated between 0 and 100
- Population size: 300
- Number of generations: 300

## Installation

Install the required libraries:

```bash
pip install numpy matplotlib deap
```

## How to Run

1. Open the project notebook in Google Colab or Jupyter Notebook.
2. Install the required libraries.
3. Run the notebook cells in order.
4. Execute the Genetic Algorithm.
5. View the optimized vehicle routes in the generated graph.

## Output

The project generates a graphical representation of the vehicle routes.

- Blue points represent customer locations.
- The red square represents the depot.
- Lines represent the routes followed by the vehicles.

## Applications

- Delivery route optimization
- Transportation and logistics
- Supply chain management
- Fleet management
- Distribution planning

## Conclusion

This project demonstrates how a Genetic Algorithm can be applied to the Vehicle Routing Problem. It provides an approach to minimizing total travel distance and balancing vehicle routes while displaying the optimized solution graphically.
