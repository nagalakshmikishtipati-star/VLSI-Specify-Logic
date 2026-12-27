
# VLSI Design Internship
## Task 01 - Specify Logic

### Objective
Implement and verify a combinational digital logic function.

### Boolean Expression
Y = NOT(Reset) AND Enable AND Input_A AND Input_B

### Inputs
- Reset
- Enable
- Input A
- Input B

### Output
- Y

### Tools Used
- Python
- Jupyter Notebook
- Pandas
- NumPy

### Input Files
- practice-data.csv.xls
- data-dictionary (2).csv.xls
- validation-template.csv.xls

### Procedure
1. Load input datasets.
2. Inspect the dataset.
3. Define Boolean logic.
4. Generate the complete truth table.
5. Validate all practice cases.
6. Execute three validation cases.
7. Export output files.

### Assumptions
- Reset is active-high.
- Reset has priority.
- The circuit is combinational.
- No clock signal is specified.

### Limitations
- No sequential logic implemented.
- No physical hardware testing performed.
- Reset polarity is inferred from supplied data.

### Validation
Three actual practice cases are used:
- T01
- T08
- T16

### Output Files
- truth-table.csv
- practice-results.csv
- validation-results.csv
- README.md
