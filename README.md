
# FPL21: Missing-Value Cleaning and Group Summary

## Description
A Python program that fills missing values using category-wise means and saves cleaned records in a CSV file.

## How to Run

```bash
pip install pandas
python main.py
```

## Sample Test Case 1: Missing Values

### Input
```text
6
A 10
A NA
A 20
B 30
B NA
B 50
```

### Output
```text
Missing Values Filled: 2
A: 15.00
B: 40.00
```

## Sample Test Case 2: No Missing Values

### Input
```text
4
A 10
A 30
B 20
B 40
```

### Output
```text
Missing Values Filled: 0
A: 20.00
B: 30.00
```

## Sample Test Case 3: Multiple Missing Values

### Input
```text
6
C NA
A 10
C 60
A NA
C NA
A 30
```

### Output
```text
Missing Values Filled: 3
A: 20.00
C: 60.00
```

## Generated File
cleaned_data.csv contains the cleaned records generated using Sample Test Case 1.
