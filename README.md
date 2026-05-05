# Bubble Sort (氣泡排序)

A simple implementation of the bubble sort algorithm in Python.
Python 的氣泡排序演算法實作。

## Features (特點)

- Optimized bubble sort with early termination
  具備提前終止最佳化的氣泡排序
- In-place sorting
  原地排序，不需額外空間
- O(n) best-case time complexity when array is already sorted
  當陣列已排序時，最佳時間複雜度為 O(n)

## Usage (使用方法)

```python
from bubble_sort import bubble_sort

data = [64, 34, 25, 12, 22, 11, 90]
sorted_data = bubble_sort(data)
print(sorted_data)  # [11, 12, 22, 25, 34, 64, 90]
```

## Running the Example (執行範例)

```bash
python bubble_sort.py
```

## Time Complexity (時間複雜度)

| Case (情況) | Complexity (複雜度) |
|-------------|---------------------|
| Best (最佳) | O(n)                |
| Average (平均) | O(n²)             |
| Worst (最差) | O(n²)              |

## Space Complexity (空間複雜度)

O(1) - sorts in place (原地排序)

## Algorithm (演算法說明)

氣泡排序是一種簡單的排序演算法。它重複地走訪要排序的數列，一次比較兩個元素，如果它們的順序錯誤就把它們交換過來。走訪數列的工作是重複地進行直到沒有再需要交換為止。

**步驟：**
1. 比較相鄰的元素，如果前一個比後一個大，就交換它們
2. 對每一對相鄰元素作同樣的工作，從開始第一對到結尾的最後一對
3. 重複以上步驟，直到排序完成
4. 加入最佳化：如果某一輪走訪中沒有發生任何交換，代表數列已經排序完成，可提前結束
