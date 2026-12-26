# Python Libraries for Data Analytics and Data Science

## About This Repository

This repository covers essential Python libraries used in Data Analytics and Data Science through practical coding exercises, assignments, and real-world examples.

The main focus is on developing practical skills required for Data Analyst roles, while gradually building a foundation for Data Science.

## Learning Objectives

- Learn essential Python libraries used in Data Analytics and Data Science.
- Understand NumPy for numerical computing and array operations.
- Learn Pandas for data manipulation, cleaning, and analysis.
- Create data visualizations using Matplotlib and Seaborn.
- Understand statistical analysis using SciPy and Statsmodels.
- Practice coding through real-world examples and assignments.
- Build a strong foundation for Data Analytics and Data Science roles.

## Tools & Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- GitHub

## Repository Structure

```text
Python-Libraries-for-DA-and-DS/
│
├── 01_NumPy/
│   ├── Day_01_NumPy_Introduction.ipynb
│   ├── Day_02_NumPy_Array_Creation_and_Attributes.ipynb
│   ├── Day_03_NumPy_Indexing_Slicing_and_Filtering.ipynb
│   ├── Day_04_NumPy_Mathematical_and_Statistical_Operations.ipynb
│   ├── Day_05_NumPy_Array_Manipulation.ipynb
│   ├── Day_06_NumPy_Broadcasting_and_Vectorization.ipynb
│   ├── Day_07_NumPy_Random_Number_Generation_and_Probability_Simulation.ipynb
│   └── Day_08_NumPy_Linear_Algebra_Missing_Values_and_Revision.ipynb
│
├── 02_Pandas/
│   ├── Day_09_Pandas_Introduction_Series_and_DataFrames.ipynb
│   ├── Day_10_Pandas_Data_Inspection_and_Data_Selection.ipynb
│   ├── Day_11_Pandas_Sorting_Ranking_and_Column_Operations.ipynb
│   ├── Day_12_Pandas_GroupBy_and_Aggregation.ipynb
│   ├── Day_13_Pandas_Handling_Missing_Data.ipynb
│   └── Day_14_Pandas_Data_Transformation_and_Apply_Functions.ipynb
│
├── 03_Matplotlib/
├── 04_Seaborn/
├── 05_SciPy/
├── 06_Statsmodels/
│
└── README.md
```

## Learning Roadmap & Progress

| No. | Library | Status |
|---|---|---|
| 01 | NumPy | ✔ Completed |
| 02 | Pandas | In Progress |
| 03 | Matplotlib | Not Started |
| 04 | Seaborn | Not Started |
| 05 | SciPy | Not Started |
| 06 | Statsmodels | Not Started |

## Topics Covered

### 01. NumPy

**Day 01: NumPy Introduction**
- Introduction to NumPy
- Why Do We Need NumPy?
- Python Lists vs NumPy Arrays
- Creating NumPy Arrays
- Understanding NumPy Array Operations

**Day 02: Array Creation, Attributes & Dimensions**
- Different Methods of Array Creation
- Array Attributes: ndim, shape, size and dtype
- Understanding 1D, 2D and 3D Arrays
- Reshaping Arrays
- Creating Arrays using arange(), linspace(), zeros(), ones() and eye()

**Day 03: Array Indexing, Slicing & Filtering**
- Array Indexing
- Array Slicing
- Negative Indexing
- Boolean Indexing
- Fancy Indexing
- Filtering Data using Conditions

**Day 04: Mathematical Functions, Aggregation & Statistical Operations**
- Arithmetic Operations
- Universal Functions (ufuncs)
- Aggregation Functions
- Statistical Functions
- Axis-Based Operations
- Min, Max, Mean, Median, Standard Deviation and Variance

**Day 05: NumPy Array Manipulation**
- Reshaping Arrays
- Flattening Arrays
- Transpose Operations
- Joining Arrays
- Splitting Arrays
- Adding and Removing Elements
- Sorting Arrays
- Copying and Viewing Arrays

**Day 06: NumPy Broadcasting and Vectorization**
- Understanding Broadcasting
- Broadcasting Rules
- Broadcasting with Different Array Shapes
- Vectorization
- Vectorized Operations vs Python Loops
- Practical Applications of Broadcasting and Vectorization

**Day 07: NumPy Random Number Generation and Probability Simulation**
- Introduction to Random Number Generation
- NumPy Random Generator
- Generating Random Numbers
- Setting a Random Seed
- Random Sampling
- Sampling With and Without Replacement
- Shuffling and Permutation
- Probability Distributions
- Probability Simulation

**Day 08: NumPy Linear Algebra, Missing Values and Revision**
- Introduction to Linear Algebra
- Matrix Operations
- Dot Product and Matrix Multiplication
- Determinant and Inverse
- Eigenvalues and Eigenvectors
- Handling Missing Values using NaN
- Checking and Replacing Missing Values
- NumPy Revision and Practical Exercises

### 02. Pandas

**Day 09: Pandas Introduction, Series and DataFrames**
- Introduction to Pandas
- Why Do We Need Pandas?
- NumPy vs Pandas
- Pandas Data Structures: Series and DataFrame
- Creating a Pandas Series
- Series Indexing and Attributes
- Creating DataFrames using Dictionaries, Lists and NumPy Arrays
- DataFrame Attributes: shape, size, ndim, columns, index, dtypes, values
- Selecting Single and Multiple Columns
- Inspecting Data using head(), tail() and sample()
- Understanding Data Types
- Practical Employee Data Analysis
- Practical Product Inventory Analysis

**Day 10: Pandas Data Inspection and Data Selection**
- Understanding Data Inspection in Pandas
- Inspecting Data using info()
- Understanding Statistical Summary using describe()
- Checking DataFrame Shape, Columns and Index
- Selecting Rows using loc[]
- Selecting Rows using iloc[]
- Selecting Specific Rows and Columns
- Understanding Label-Based vs Position-Based Selection
- Selecting Data using Conditional Indexing
- Applying Multiple Conditions
- Selecting Data using isin()
- Selecting Data using between()
- Practical Employee Data Analysis
- Practical Customer Sales Analysis

**Day 11: Pandas Sorting, Ranking and Column Operations**
- Understanding Data Sorting in Pandas
- Sorting Data using sort_values()
- Sorting Data in Ascending and Descending Order
- Sorting Data using Multiple Columns
- Sorting Data using sort_index()
- Selecting Top and Bottom Records using nlargest() and nsmallest()
- Ranking Data using rank()
- Adding New Columns to a DataFrame
- Creating Columns using Existing Columns
- Updating Existing Column Values
- Renaming DataFrame Columns using rename()
- Removing Columns using drop()
- Inserting Columns using insert()
- Setting and Resetting DataFrame Index
- Practical Employee Performance Analysis
- Practical Product Sales Analysis

**Day 12: Pandas GroupBy and Aggregation**
- Understanding GroupBy in Pandas
- Understanding the Split-Apply-Combine Approach
- Grouping Data using groupby()
- Aggregation Functions: sum(), mean(), count(), min(), max() and median()
- Grouping Data using a Single Column
- Grouping Data using Multiple Columns
- Applying Multiple Aggregations using agg()
- Renaming Aggregated Columns using Named Aggregation
- Understanding value_counts()
- Practical Employee Department Analysis
- Practical Product Sales Analysis

**Day 13: Pandas Handling Missing Data**
- Understanding Missing Data in Pandas
- Identifying Missing Values using isnull() and isna()
- Identifying Available Values using notnull()
- Counting Missing Values in a Dataset
- Calculating Missing Value Percentages
- Removing Missing Values using dropna()
- Filling Missing Values using fillna()
- Handling Missing Values in Numerical Columns
- Handling Missing Values in Categorical Columns
- Forward Fill (ffill) and Backward Fill (bfill)
- Replacing Values using replace()
- Practical Employee Data Cleaning
- Practical Customer Data Cleaning

**Day 14: Pandas Data Transformation and Apply Functions**
- Understanding Data Transformation in Pandas
- Applying Functions using apply()
- Transforming Series Values using map()
- Applying Functions Row-wise and Column-wise
- Using Lambda Functions
- Applying Element-wise Operations using DataFrame.map()
- Transforming Data Types using astype()
- Converting Values using pd.to_numeric()
- Performing String Operations using .str
- Mapping and Transforming Categorical Values
- Practical Employee Data Transformation
- Practical Customer Data Transformation

### 03. Matplotlib

Not Started

### 04. Seaborn

Not Started

### 05. SciPy

Not Started

### 06. Statsmodels

Not Started

## Learning Approach

- Focus on practical coding and hands-on exercises.
- Understand concepts through simple explanations and examples.
- Practice real-world business scenarios.
- Solve exercises to improve problem-solving skills.
- Prepare interview questions and answers for each topic.
- Maintain organized notebooks and documentation.

## Goal

To develop strong practical skills in Python libraries for Data Analytics and build a solid foundation for Data Science.

## Learning Status: In Progress
