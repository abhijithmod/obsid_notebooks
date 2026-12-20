---
{"dg-publish":true,"permalink":"/python/data-analysis/","tags":["PYTHON","datanalysis"],"dg-note-properties":{"professor":"davidM","date":"17-12-2026","subjet":"PYTHON","tags":["PYTHON","datanalysis"]}}
---

### **NumPy** (numerical python)

- It is a Python library used for scientific computing, mathematical calculations and data analysis.
- Normally, Python uses lists to store multiple values. However, when we need to perform mathematical operations on large amounts of data, **NumPy arrays** are generally faster and more convenient.
```
import numpy as np

marks = np.array([10, 20, 30, 40, 50])

print(marks * 2)
```
- we didnt need a loop
- **vectorization** : performing operations on entire arrays without explicitly writing loops.


- **features of NumPy** :
	1) Open-source Python library.
	2) Used for scientific and mathematical computing.
	3) Performs operations on entire arrays.
	4) Faster than ordinary Python interpreted code for many numerical operations.
	5) Supports specialized data analysis.




### Ndarray (N-dimentional array)

- nd array is an n dimentonal array used to store multiple elements

	1. Multidimensional – supports 1D, 2D and higher-dimensional arrays.
	    
	2. Homogeneous – elements generally have the same data type.
	    
	3. Fixed size – the number of elements is determined when the array is created.


ndarray data type : .dtype

create ndarrays : arr = np.array([1, 2, 4, 5, 6,])


## numpy operations

**arithmatic operations** :
	- addition
	- substraction
	- multiplication
	- division
	- multiplication by a scalar (arr * 10)

**indexing numpy** : 
	- **Indexing means accessing an individual element from an array.**
	- accessing the first element : print(arr[0])
	- accessing the last element : print(arr[-1])

**slicing in numpy :**
	- **Slicing means extracting a portion of an array rather than accessing just one element.**
	- array[start : stop : step]
	- slicing in numpy creates an view 

a = np.arange(10, 16)

**slicing in 2d array :**
	-  reshape() - used to convert 1d array to 2d
	- A[row_start:row_end, column_start:column_end]

**BROADCASTING**

- **Broadcasting is the process of performing operations between NumPy arrays of different shapes or sizes.**
	-


## **pandas**

- Pandas is an open-source Python library for highly specialized data analysis
- Pandas is used for working with **tabular or heterogenous data**
- **Pandas Data Structures** :
	1) Series
	2) dataframe

- Series : 
	  - A Series is a one-dimensional object (Array) containing a sequence of values of the same type
	  - It has an associated array of data labels called index
	  - arr = pd.Series()
- dataframe :
	- Dataframe is a two-dimensional tabular data structure with labeled Rows and Columns, similar to a spreadsheet or SQL table
	- DataFrames can be seen as a collection of Series objects, where each column is a Series
	- Supports heterogeneous data types (integers, strings, floats, etc.) across different columns, ideal for complex data analysis and manipulation tasks
	- DataFrame has two index arrays


## matplotlib

- matplotlib is a Python library specialized in the development of two-dimensional charts and 3D charts
- architecture : 
	- Scripting 
	- Artist
	- Backend

- backend : 
	- contains matplotlib APIs, a set of classes that implements the graphic elements at a low level
- artist :
	- Artist layer contains all the elements that make up a chart
	- two classes 
		- primitive
		- composite
- scripting :
	- For Calculation, Analysis and Visualization of data, the scripting layer is more suited