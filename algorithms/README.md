# 알고리즘 학습 가이드 (Algorithm Learning Guide)

## 정렬 알고리즘 (Sorting Algorithms)

### 버블 정렬 (Bubble Sort)
- 시간 복잡도: O(n²)
- 공간 복잡도: O(1)
- 안정 정렬

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
    return arr
```

### 퀵 정렬 (Quick Sort)
- 평균 시간 복잡도: O(n log n)
- 최악 시간 복잡도: O(n²)
- 불안정 정렬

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

### 병합 정렬 (Merge Sort)
- 시간 복잡도: O(n log n)
- 공간 복잡도: O(n)
- 안정 정렬

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

## 탐색 알고리즘 (Search Algorithms)

### 이진 탐색 (Binary Search)
- 시간 복잡도: O(log n)
- 정렬된 배열에서만 사용 가능

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1
```

## 동적 프로그래밍 (Dynamic Programming)

### 피보나치 수열
```python
def fibonacci_dp(n):
    if n <= 1:
        return n
    
    dp = [0] * (n + 1)
    dp[1] = 1
    
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    
    return dp[n]
```

### 배낭 문제 (Knapsack Problem)
```python
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0 for _ in range(capacity + 1)] for _ in range(n + 1)]
    
    for i in range(1, n + 1):
        for w in range(1, capacity + 1):
            if weights[i-1] <= w:
                dp[i][w] = max(values[i-1] + dp[i-1][w-weights[i-1]], dp[i-1][w])
            else:
                dp[i][w] = dp[i-1][w]
    
    return dp[n][capacity]
```

## 그래프 알고리즘 (Graph Algorithms)

### BFS (너비 우선 탐색)
```python
from collections import deque

def bfs(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)
    
    while queue:
        vertex = queue.popleft()
        print(vertex, end=' ')
        
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

### DFS (깊이 우선 탐색)
```python
def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()
    
    visited.add(start)
    print(start, end=' ')
    
    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
    
    return visited
```

## 연습 문제

1. **두 수의 합**: 배열에서 합이 target이 되는 두 수의 인덱스 찾기
2. **최장 공통 부분 수열**: 두 문자열의 LCS 길이 구하기
3. **미로 찾기**: BFS/DFS를 이용한 최단 경로 찾기
4. **동전 거스름돈**: 최소 동전 개수로 거슬러주기
5. **섬의 개수**: 2D 그리드에서 섬의 개수 세기
