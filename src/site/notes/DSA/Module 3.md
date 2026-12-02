---
{"dg-publish":true,"permalink":"/dsa/module-3/","tags":["DSA","MOD3"],"dg-note-properties":{"professor":"BALASU","date":"23-09-2026","subjet":"DSA","tags":["DSA","MOD3"]}}
---

## Recursion 

- Recursion is a programming technique in which a function calls itself to solve a problem.
- A recursive function solves a larger problem by breaking it into smaller instances of the same problem.
- The process continues until a specific condition, called the base case, is reached.

Example: 
	Consider the factorial of 5 - 5! = 5 * 4 * 3 * 2 * 1 = 120
	Factorial can be expressed recursively: n! = n * (n - 1)!
	![Pasted image 20261201011043.png](/img/user/Pasted%20image%2020261201011043.png)

```
def factorial(n):
	if(n == 0): base case
		return 1
	else:
		return n * factorial(n - 1) recursive case

print(factorial(5))
```

**Important point:**
- Recursive function calls are managed using the call stack.
- Each call stores information needed to resume execution after the smaller recursive call finishes.

**What is a call stack?**
- When a function calls another function, Python remembers where the previous function stopped.
- The calls are stored in a stack. 
- Once the base case is reached, the results return in reverse order.


### **Three laws of recursion**

Your lecture identifies three fundamental laws.

1. A recursive algorithm must have a base case.
    
2. Each recursive call must change the state and move towards the base case.
    
3. A recursive algorithm must call itself.

### **Recursion vs iteration**

|Recursion|Iteration|
|---|---|
|Function calls itself|Uses loops|
|Requires base case|Requires termination condition|
|Uses call stack|Simple loops usually use constant extra space|
|Can be easier for recursive problems|Often suitable for repetitive tasks|
|Function-call overhead|Usually avoids recursive-call overhead|

### Applications of Recursion

**1) Fibonacci Series**

```

def fibonacci(n):

    if n == 0:
        return 0

    elif n == 1:
        return 1

    else:
        return fibonacci(n - 1) + fibonacci(n - 2)


for i in range(10):
    print(fibonacci(i), end=" ")

```

time complexity : O(2^n)
space complexity : O(n)

**2) Tower of Hanoi**
```

def hanoi(n, source, auxiliary, destination):

    if n == 1:
        print("Move disk 1 from",
              source, "to", destination)

    else:
        hanoi(n - 1, source,
              destination, auxiliary)

        print("Move disk", n, "from",
              source, "to", destination)

        hanoi(n - 1, auxiliary,
              source, destination)


hanoi(3, 'A', 'B', 'C')

```

Time complexity : O(2^n)
space complexity : O(n)


## SEARCHING

- **Searching** is the algorithmic process of finding a particular item in a collection of items.

**The Sequential Search**
![Pasted image 20261201023244.png](/img/user/Pasted%20image%2020261201023244.png)

```
def seq_search(a_list, item):
	pos = 0
	found = False
	
	while pos < len(a_list) and not found:
		if a_list[pos] == item:
			found = True
		else:
			pos = pos + 1
	return found

test_list = [1, 2, 4, 6, 7]
print(seq_search(test_list, 4))
```
Unordered list -------------
best case time complexity : O(1)
worst case time complexity : O(n)
avg case                               : O(n/2)

```
def ordered_seq_search(a_list, item):
	pos = 0
	found = False
	stop = False
	
	while pos < len(a_list) and not found and not stop:
		if a_list[pos] == item:
			found = True
		elif(a_list[pos] > item):
			stop = True
		else:
			pos += 1
	
	return found
```
Ordered list --------------
- in an ordered list when searching if we find an element greater than the supposed item then we can stop searching and conclude that the item is not present in the list
- which will me make the item present and absent cases to have same complexities


**BINARY SEARCH**
```
def binary_search(a_list, item):
	first = 0
	last = len(a_list - 1)
	found = False
	
	while first <= last and not found:
		midpoint = (first + last) // 2
		if a_list[midpoint] == item:
			found = True
		elif item < a_list[midpoint]:
			last = midpoint - 1
		else:
			first = midpoint + 1
	return found	
```

time complexity = O(logn)
best = O(1)
worst = O(logn)
avg = O(logn)


## HASHING

- Hashing is a technique used to store and retrieve data efficiently.
- The goal is to achieve approximately constant-time searching.\[ O(1) \]

**HASH TABLE**
- A hash table is a collection of slots where data is stored
- Each position of the hash table, often called a slot, can hold an item and is named by an integer value starting at 0.
- Initially, the hash table contains no items so every slot is empty.
- We can implement a hash table by using a list with each element initialized to the special Python value None.

**HASH FUNCTION**

- The mapping between an item and the slot where that item belongs in the hash table is called the **hash function**
- Our first hash function, sometimes referred to as the “remainder method,” (MOD FUCNTION)

	**HASH FUNCTION USING REMINDERS:**
	![Pasted image 20261201034904.png](/img/user/Pasted%20image%2020261201034904.png)

	**Load Factor**
	  -Note that 6 of the 11 slots are now occupied. 
	  • This is referred to as the load factor, and is commonly denoted by λ = number_of_items / table_size . 
	  • For this example, λ = 6/11 .
	  ![Pasted image 20261201035050.png](/img/user/Pasted%20image%2020261201035050.png)

	**Collision**
		- A collision occurs when two or more elements produce the same hash value.



## SORTING 

- Sorting is the process of placing elements from a collection in some kind of order.

 **BUBBLE SORT**
	- The bubble sort makes multiple passes through a list.
	- It compares adjacent items and exchanges those that are out of order.
	- Each pass through the list places the next largest value in its proper place.
```
def bubble(a_list):
	for pass_num in range(len(a_list) - 1, 0, -1):
		for i in range(pass_num):
			if a_list[i] > a_list[i + 1]:
				temp = a_list[i]
				a_list[i] = a_list[i + 1]
				a_list[i + 1] = temp
		pass_num = pass_num - 1
```
 -The total number of comparisons is the sum of the first n − 1 integers.
 ### **Time complexity**

|Case|Complexity|
|---|---|
|Best|O(n²) in the basic implementation|
|Average|O(n²)|
|Worst|O(n²)|

**short bubble**
 - This is an improvement to Bubble Sort.
 - **Problem:** Normal Bubble Sort continues all passes even if the list is already sorted.
 - **Solution:** Stop early if a complete pass makes no swaps.
```
 def short_bubble(arr):
    n = len(arr)

    for i in range(n - 1):
        swapped = False

        for j in range(n - 1 - i):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True

        if not swapped:
            break

    return arr
```
- Best-case complexity: O(n).
- Worst-case complexity: O(n²).


**SELECTION SORT**

- Selection Sort repeatedly finds the largest element from the unsorted portion and places it in its correct position.
- Unlike Bubble Sort, it performs only one exchange per pass.
- ### **Complexity**

| Case    | Complexity |
| ------- | ---------- |
| Best    | O(n²)      |
| Average | O(n²)      |
| Worst   | O(n²)      |

**INSERTION SORT**

- You maintain a sorted section and insert each new element into its correct position.
- ### **Complexity**

|Case|Complexity|
|---|---|
|Best|O(n)|
|Average|O(n²)|
|Worst|O(n²)|

**MERGE SORT**

- Merge Sort uses a technique called **Divide and Conquer**.
- It works in two stages:

	1. Divide the list into smaller halves until each sublist contains one element.
    
	2. Merge those smaller lists back together in sorted order.
- ### **Complexity** \[ O(n log n) \]


**QUICK SORT**

- Quick Sort also uses Divide and Conquer.
- However, instead of dividing the list into equal halves, it uses a special element called a **Pivot**.
- The **pivot** helps divide the list into two sections:
	-Elements smaller than the pivot.
	-Elements greater than the pivot
	-The pivot is then placed in its correct sorted position.
- ### **Complexity**

|Case|Complexity|
|---|---|
|Best|O(n log n)|
|Average|O(n log n)|
|Worst|O(n²)|
- **Selection of Pivot – Median of Three**
	1. Consider the first element.
	    
	2. Consider the middle element.
	    
	3. Consider the last element.
	    
	4. Select the median (middle-valued element) as the pivot.
	Example:

		`54, 77, 20`
		
		Sorted:
		
		`20, 54, 77`
		
		Pivot = 54.
	