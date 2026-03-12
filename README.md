# Divide-and-Conquer Algorithm Comparison

## Overview
This project compares two divide-and-conquer sorting algorithms:

- **Merge Sort**
- **Quick Sort**

The program tests both algorithms on three types of input data:

1. Sorted data  
2. Reverse-sorted data  
3. Random data  

It measures:

- **Execution time**
- **Peak memory usage**

The results are saved in a CSV file for easy analysis.

---

## Files
- `divide_and_conquer_comparison.py` — main Python script
- `sorting_results.csv` — output file containing experiment results

---

## How It Works
The script:

1. Generates datasets of different sizes
2. Runs Merge Sort and Quick Sort on each dataset
3. Measures time and memory usage
4. Stores the results in `sorting_results.csv`
5. Prints the results in the terminal

---

## Special Note
Quick Sort uses the **last element as the pivot**.  
This is intentional so that the program can clearly show the **worst-case behavior** of Quick Sort on already sorted and reverse-sorted inputs.

---

## Requirements
Make sure you have Python 3 installed.

The script uses only standard Python libraries:

- `random`
- `time`
- `tracemalloc`
- `csv`
- `sys`
- `pathlib`

So no extra installation is needed.

---

## How to Run
Run the script from the terminal:

```bash
python divide_and_conquer_comparison.py
