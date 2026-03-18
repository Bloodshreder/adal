Since these are for your university experiments, I’ve written them in clean, standard Python. Note that while your document mentions C++ for a few specific problems (like Quick Sort and Dijkstra), Python is excellent for demonstrating the logic and complexity.

## 1. Searching & Sorting (Iterative)

### Linear Search (Iterative)
```python
def linear_search_iterative(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i  # Target found at index i
    return -1  # Target not found
```
* **Time:** $O(n)$ | **Space:** $O(1)$

### Bubble Sort
```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
    return arr
```
* **Time:** $O(n^2)$ | **Space:** $O(1)$

### Insertion Sort
```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and key < arr[j]:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr
```
* **Time:** $O(n^2)$ | **Space:** $O(1)$

---

## 2. Recursion & Divide and Conquer

### Binary Search (Recursive)
```python
def binary_search_recursive(arr, low, high, target):
    if high >= low:
        mid = (high + low) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] > target:
            return binary_search_recursive(arr, low, mid - 1, target)
        else:
            return binary_search_recursive(arr, mid + 1, high, target)
    return -1
```
* **Time:** $O(\log n)$ | **Space:** $O(\log n)$

### Quick Sort
```python
def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)
```
* **Time:** Average $O(n \log n)$, Worst $O(n^2)$ | **Space:** $O(\log n)$

---

## 3. Greedy Algorithms

### Dijkstra's Algorithm
```python
import heapq

def dijkstra(graph, start):
    # graph is a dictionary: {node: [(neighbor, weight), ...]}
    distances = {node: float('infinity') for node in graph}
    distances[start] = 0
    priority_queue = [(0, start)]

    while priority_queue:
        current_distance, current_node = heapq.heappop(priority_queue)

        if current_distance > distances[current_node]:
            continue

        for neighbor, weight in graph[current_node]:
            distance = current_distance + weight
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(priority_queue, (distance, neighbor))
    return distances
```
* **Time:** $O(E \log V)$ | **Space:** $O(V + E)$

### Fractional Knapsack
```python
def fractional_knapsack(capacity, items):
    # items = [(value, weight), ...]
    # Sort by value/weight ratio
    items.sort(key=lambda x: x[0]/x[1], reverse=True)
    
    total_value = 0.0
    for value, weight in items:
        if capacity >= weight:
            capacity -= weight
            total_value += value
        else:
            total_value += value * (capacity / weight)
            break
    return total_value
```
* **Time:** $O(n \log n)$ | **Space:** $O(1)$

---

## 4. Mathematical Functions

### Factorial (Recursive vs Iterative)
```python
# Iterative
def factorial_iterative(n):
    res = 1
    for i in range(2, n + 1):
        res *= i
    return res

# Recursive
def factorial_recursive(n):
    return 1 if (n==1 or n==0) else n * factorial_recursive(n - 1)
```

### Fibonacci (Recursive)
```python
def fibonacci_recursive(n):
    if n <= 1:
        return n
    return fibonacci_recursive(n-1) + fibonacci_recursive(n-2)
```
* **Time:** $O(2^n)$ (Very slow!) | **Space:** $O(n)$

---

### Job Scheduling (Greedy)
```python
def job_scheduling(jobs, t):
    # jobs = [(id, deadline, profit)]
    jobs.sort(key=lambda x: x[2], reverse=True)
    result = [None] * t
    for i in range(len(jobs)):
        for j in range(min(t, jobs[i][1]) - 1, -1, -1):
            if result[j] is None:
                result[j] = jobs[i][0]
                break
    return result
```
* **Time:** $O(n^2)$ | **Space:** $O(t)$
