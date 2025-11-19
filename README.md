# Airline Crew Scheduling using Backtracking

## Problem Statement

The Airline Crew Scheduling problem requires assigning flights to crew members such that:
- No crew member gets overlapping flights.
- There is at least a 1-hour rest gap between any two consecutive flights assigned to the same crew member.
- The goal is to find a valid assignment using **backtracking** and constraint satisfaction.
This is an **NP-hard** problem, meaning execution time increases exponentially as problem size grows.

## Solution Approach

- **Input:** List of flights (each with start and end times) and a list of available crew members.
- **Method:** The algorithm uses recursive backtracking to assign flights, checks constraints, and backtracks if conflicts occur.
- **Visualization:** Flight assignments are displayed as a Gantt chart per crew.
- **Complexity Plot:** Execution time versus number of flights is visualized to show how complexity increases.

## Setup and Execution

### Google Colab

1. Upload or open `crew_scheduling_notebook.ipynb` in Google Colab.
2. Run all cells in order:
 - Step 1: Define input lists and constraints.
 - Step 2: Call the scheduler and print assignments.
 - Step 3: Display the Gantt chart for crew assignments.
 - Step 4: Plot execution time vs. number of flights.

