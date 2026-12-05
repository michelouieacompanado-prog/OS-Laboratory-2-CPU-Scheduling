<div align="center">

# OS-Laboratory-2-CPU-Scheduling

### Operating Systems Lab 2: CPU Scheduling Algorithms

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Environment](https://img.shields.io/badge/Environment-GitHub%20Codespaces-181717?logo=github&logoColor=white)
![Course](https://img.shields.io/badge/Course-BCA151%20Operating%20Systems%20Lab-8B0000)
![Algorithms](https://img.shields.io/badge/Algorithms-5-blue)
![Topic](https://img.shields.io/badge/Topic-CPU%20Scheduling-orange)
![Dependencies](https://img.shields.io/badge/Dependencies-None-lightgrey)
![Status](https://img.shields.io/badge/Status-Completed-success)

**BCA151 Operating Systems Lab · MSU-Iligan Institute of Technology**
College of Computer Studies, Department of Computer Applications

</div>

---

A CPU scheduling simulator written in Python 3 and developed in GitHub Codespaces. It implements five scheduling algorithms, prints a text Gantt chart for each, and computes completion time (CT), turnaround time (TAT), waiting time (WT), and response time (RT).

## Table of Contents
1. [Algorithms Implemented](#algorithms-implemented)
2. [Requirements](#requirements)
3. [How to Run](#how-to-run)
4. [Changing the Experiment Settings](#changing-the-experiment-settings)
5. [Formulas](#formulas)
6. [Datasets](#datasets)
7. [Sample Results](#sample-results)
8. [Repository Contents](#repository-contents)
9. [Author](#author)

---

## Algorithms Implemented

| # | Algorithm | Type | Notes |
|---|---|---|---|
| 1 | First-Come, First-Served (FCFS) | Non-preemptive | Arrival order; process ID breaks ties |
| 2 | Shortest Job First (SJF) | Non-preemptive | Shortest burst time first |
| 3 | Priority Scheduling | Non-preemptive | Smaller number = higher priority |
| 4 | Round Robin (RR) | Preemptive | Time quantum of 2 ms (configurable) |
| 5 | Shortest Remaining Time First (SRTF) | Preemptive | Uses a separate dataset with different arrival times |

## Requirements

- Python 3 (no extra packages needed)
- GitHub Codespaces or any terminal with Python 3

## How to Run

```bash
python3 cpu_scheduling.py
```

If `python3` is not available, try:

```bash
python cpu_scheduling.py
```

For each algorithm, the program prints the Gantt chart, a table of per-process metrics (AT, BT, PR, CT, TAT, WT, RT), and the average WT, TAT, and RT.

## Changing the Experiment Settings

- **Round Robin quantum:** edit the last section of `cpu_scheduling.py`, for example:
  ```python
  ps, g = round_robin(PROCESSES, quantum=4)
  ```
- **Process data:** edit the `PROCESSES` list (used by FCFS, SJF, Priority, and Round Robin) or the `SRTF_PROCESSES` list (used by SRTF) near the top of the file.

## Formulas

| Metric | Formula |
|---|---|
| Turnaround Time (TAT) | CT − AT |
| Waiting Time (WT) | TAT − BT |
| Response Time (RT) | First CPU start − AT |
| Average metric | Sum of metric values ÷ number of processes |

## Datasets

**Original dataset** (FCFS, SJF, Priority, Round Robin):

| Process | AT | BT | Priority |
|---|---|---|---|
| P1 | 0 | 8 | 2 |
| P2 | 0 | 4 | 1 |
| P3 | 0 | 2 | 4 |
| P4 | 0 | 6 | 3 |

**SRTF dataset:**

| Process | AT | BT | Priority |
|---|---|---|---|
| P1 | 0 | 8 | 2 |
| P2 | 1 | 4 | 1 |
| P3 | 2 | 2 | 4 |
| P4 | 3 | 1 | 3 |

**Modified dataset (Step 23)**, used for the second comparison, with arrival times kept at 0:

| Process | AT | BT | Priority |
|---|---|---|---|
| P1 | 0 | 6 | 3 |
| P2 | 0 | 3 | 4 |
| P3 | 0 | 7 | 1 |
| P4 | 0 | 2 | 2 |

## Sample Results

### Original dataset (Round Robin q = 2; SRTF on its own dataset)

| Algorithm | Average WT | Average TAT | Average RT |
|---|---|---|---|
| FCFS | 8.50 ms | 13.50 ms | 8.50 ms |
| Non-preemptive SJF | 5.00 ms | 10.00 ms | 5.00 ms |
| Non-preemptive Priority | 8.50 ms | 13.50 ms | 8.50 ms |
| Round Robin (q = 2) | 9.00 ms | 14.00 ms | 3.00 ms |
| SRTF (separate dataset) | 2.75 ms | 6.50 ms | 0.25 ms |

### Modified dataset (Step 23)

| Algorithm | Average WT | Average TAT | Average RT |
|---|---|---|---|
| FCFS | 7.75 ms | 12.25 ms | 7.75 ms |
| SJF | 4.50 ms | 9.00 ms | 4.50 ms |
| Priority | 7.75 ms | 12.25 ms | 7.75 ms |
| Round Robin (q = 2) | 8.50 ms | 13.00 ms | 3.00 ms |
| SRTF (separate dataset) | 2.75 ms | 6.50 ms | 0.25 ms |

### Round Robin quantum experiment (original dataset)

| Quantum | CPU allocations | Average WT | Average TAT | Average RT |
|---|---|---|---|---|
| 1 | 20 | 9.50 ms | 14.50 ms | 1.50 ms |
| 2 | 10 | 9.00 ms | 14.00 ms | 3.00 ms |
| 4 | 6 | 9.00 ms | 14.00 ms | 5.50 ms |

## Repository Contents

| File | Description |
|---|---|
| `cpu_scheduling.py` | The CPU scheduling simulator |
| `LAB_REPORT.md` | Laboratory report: Gantt charts, calculations, experiments, answers, and conclusions |
| `screenshots/` | Screenshots of the program running in Codespaces |
| `README.md` | This file |

## Author

- **Name:** Miche Louie B. Acompañado
- **Course & Year:** BSCA, 3rd Year
- **Subject:** BCA151 Operating Systems Lab, Lab Activity 2
