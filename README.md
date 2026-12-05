# Python Fundamentals Capstone

Hands-on project completed as part of the SkilloVilla Data Analytics & Generative AI course. It uses pandas and NumPy to clean, join and summarise three small datasets (projects, employees, seniority levels).

- [Notebook](Capstone%20project%20Python%20Fundamentals%20TJ.ipynb)
- [Assignment brief](Capstone%20project%20-%20Python%20Fundamentals.pdf)

## My contribution
I wrote the notebook solving the 10 tasks set in the course brief. The brief and sample data were provided by the course.

## Setup and run
```
pip install pandas numpy notebook
jupyter notebook "Capstone project Python Fundamentals TJ.ipynb"
```
Then choose **Kernel > Restart Kernel and Run All Cells**.

No input files are needed. Task 1 builds the data inside the notebook and saves `Project_DataFrame.csv`, `Employee_DataFrame.csv` and `Seniority_DataFrame.csv`. Later tasks read from these files.

## Running-average rule
Rows are processed in order. A missing project cost is replaced with the mean of all costs above it, including any filled earlier.
- Project 5: 3,250,500
- Project 9: 2,210,312.50

## Tasks and results
 Task | What it does | Result 
1. Create and save three DataFrames | 3 CSV files |
2. Fill missing costs | 2 values filled |
3. Split name into first and last name | 2 new columns |
4. Merge into `Final` | 14 project rows |
5. 5% bonus on finished projects | 632,625 total bonus |
6. Demote employees with a failed project; remove levels above 4 | No employee removed |
7. Add Mr./Mrs. and drop gender | Done |
8. Promote employees older than 29 (1 is the highest level) | Level numbers reduced by 1, minimum 1 |
9.  Total project cost per employee | `TotalProjCost`; highest is Nina, 9,500,000 |
10. Cities containing "o" | London and Newyork rows |

## Results
The notebook completes all 10 tasks: filling missing costs, splitting names, merging the three datasets, applying bonus and designation rules, and totalling project cost per employee.
- Total bonus on finished projects: 632,625
- Highest total project cost: Nina, 9,500,000

## Tools
Python, pandas, NumPy, Jupyter Notebook

