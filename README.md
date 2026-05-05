# Bubble Sort

A simple implementation of the bubble sort algorithm in Python.

## Features

- Optimized bubble sort with early termination
- In-place sorting
- O(n) best-case time complexity when array is already sorted

## Usage

```python
from bubble_sort import bubble_sort

data = [64, 34, 25, 12, 22, 11, 90]
sorted_data = bubble_sort(data)
print(sorted_data)  # [11, 12, 22, 25, 34, 64, 90]
```

## Running the Example

```bash
python bubble_sort.py
```

## Time Complexity

| Case      | Complexity |
|-----------|------------|
| Best      | O(n)       |
| Average   | O(n²)      |
| Worst     | O(n²)      |

## Space Complexity

O(1) - sorts in place
