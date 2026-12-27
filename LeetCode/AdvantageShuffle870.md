# 870. Advantage Shuffle

**Date:** 27-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 45 | Advantage Shuffle | #870 | Medium | Array / Greedy / Sorting / Two Pointers |

## 1. Problem in Short

Given two arrays `nums1` and `nums2` of equal length:

- We can rearrange `nums1` in any order.
- We cannot rearrange `nums2`.
- We get one advantage point whenever `nums1[i] > nums2[i]`.
- Return a permutation of `nums1` that maximizes the number of advantage points.

**Important:** The comparison is strictly greater than (`>`), not greater than or equal to (`>=`).

## 2. Example

```cpp
nums1 = [2, 7, 11, 15]
nums2 = [1, 10, 4, 11]
```

Output:

```cpp
[2, 11, 7, 15]
```

| Index | nums1 | nums2 | Result |
|---|---:|---:|---|
| 0 | 2 | 1 | Win |
| 1 | 11 | 10 | Win |
| 2 | 7 | 4 | Win |
| 3 | 15 | 11 | Win |

Advantage = 4.

## 3. My Initial Approach – Brute Force

### Idea

1. Create an answer vector initialized with -1.
2. Create a duplicate of nums1.
3. For every element in nums2, search for an element in nums1 that is greater.
4. Place the selected element at the corresponding index.
5. Remove the selected element using `erase()`.
6. Fill the remaining positions with unused elements.

### My Initial Code

```cpp
class Solution {
public:
    vector<int> advantageCount(vector<int>& nums1, vector<int>& nums2) {
        vector<int> ans(nums1.size(), -1);
        vector<int> dup1 = nums1;
        vector<pair<int,int>> dup2;

        for(int i = 0; i < nums2.size(); i++) {
            dup2.push_back({nums2[i], i});
        }

        sort(dup2.begin(), dup2.end(), [](auto a, auto b) {
            return a.first > b.first;
        });

        int ind = -1;

        for(int i = 0; i < nums2.size(); i++) {
            for(int j = 0; j < dup1.size(); j++) {
                if(dup2[i].first < dup1[j]) {
                    ans[dup2[i].second] = dup1[j];
                    ind = j;
                }
            }

            if(ind != -1) {
                dup1.erase(dup1.begin() + ind);
                ind = -1;
            }
        }

        int count = 0;

        for(int i = 0; i < ans.size(); i++) {
            if(ans[i] == -1) {
                ans[i] = dup1[count];
                count++;
            }
        }

        return ans;
    }
};
```

### Mistakes Identified

1. The inner loop selected the largest element greater than the target because `ans` and `ind` were repeatedly overwritten.
2. `ind` needed to be reset for every iteration.
3. If no element was greater, the smallest available element should be sacrificed.
4. Repeated `erase()` operations were expensive.
5. Nested loops caused O(n²) searching.

### Complexity

- Nested searching: O(n²)
- Repeated vector deletion: O(n²) worst case
- Overall: O(n²)

This approach passed many test cases but resulted in **Time Limit Exceeded (TLE)**.

---

## 4. Improved Approach – Sorting + Two Pointers

### My Thought Process

I realized that instead of searching through the entire remaining vector and deleting elements, I could sort the arrays and use two pointers.

My idea:

1. Sort nums1 in ascending order.
2. Store nums2 values along with their original indices using pairs.
3. Sort the pairs in descending order based on the first element.
4. Start two pointers:
   - `left = 0` → smallest available element.
   - `right = n-1` → largest available element.

### Greedy Logic

For every element in sorted nums2:

**Case 1: We can win**

If:

```cpp
nums1[right] > nums2[i]
```

Use the largest available element and decrement `right`.

**Case 2: We cannot win**

If:

```cpp
nums1[right] <= nums2[i]
```

Even the largest available element cannot win.

So sacrifice the smallest available element and increment `left`.

### Why sacrifice the smallest?

If the largest element cannot beat the current target, no other available element can beat it either.

Therefore, sacrificing the smallest element preserves larger elements for targets they may defeat.

## 5. Final Optimized Code – Two Pointers

```cpp
class Solution {
public:
    vector<int> advantageCount(vector<int>& nums1, vector<int>& nums2) {
        int n = nums1.size();

        vector<int> ans(n);
        vector<int> dup1 = nums1;

        sort(dup1.begin(), dup1.end());

        vector<pair<int,int>> dup2;

        for(int i = 0; i < nums2.size(); i++) {
            dup2.push_back({nums2[i], i});
        }

        sort(dup2.begin(), dup2.end(), [](auto a, auto b) {
            return a.first > b.first;
        });

        int left = 0;
        int right = n - 1;

        for(int i = 0; i < nums2.size(); i++) {

            if(dup2[i].first < dup1[right]) {
                ans[dup2[i].second] = dup1[right];
                right--;
            }
            else {
                ans[dup2[i].second] = dup1[left];
                left++;
            }
        }

        return ans;
    }
};
```

## 6. Dry Run

```cpp
nums1 = [2, 7, 11, 15]
nums2 = [1, 10, 4, 11]
```

After sorting nums1:

```cpp
dup1 = [2, 7, 11, 15]
```

Create pairs:

```cpp
dup2 = {{1,0}, {10,1}, {4,2}, {11,3}}
```

Sort pairs in descending order:

```cpp
dup2 = {{11,3}, {10,1}, {4,2}, {1,0}}
```

Initial pointers:

```cpp
left = 0;
right = 3;
```

| Target | Largest available | Decision | Answer |
|---|---:|---|---|
| 11 | 15 | Win using 15 | ans[3] = 15 |
| 10 | 11 | Win using 11 | ans[1] = 11 |
| 4 | 7 | Win using 7 | ans[2] = 7 |
| 1 | 2 | Win using 2 | ans[0] = 2 |

Final answer:

```cpp
[2, 11, 7, 15]
```

---

## 7. C++ STL Concepts to Revisit

### 1. Vector Initialization

```cpp
vector<int> ans(nums1.size(), -1);
```

Creates a vector of the same size as nums1, initialized with -1.

### 2. Copying a Vector

```cpp
vector<int> dup1 = nums1;
```

Creates an independent copy.

### 3. Pair

```cpp
pair<int,int> p = {25, 1};

p.first;   // 25
p.second;  // 1
```

In this problem:

- first = nums2 value.
- second = original index.

### 4. Vector of Pairs

```cpp
vector<pair<int,int>> dup2;

for(int i = 0; i < nums2.size(); i++) {
    dup2.push_back({nums2[i], i});
}
```

Stores values with their original indices.

### 5. Sorting in Ascending Order

```cpp
sort(dup1.begin(), dup1.end());
```

Time complexity: O(n log n).

### 6. Sorting in Descending Order

```cpp
sort(dup2.begin(), dup2.end(), [](auto a, auto b) {
    return a.first > b.first;
});
```

Sorts according to the first element in descending order.

### 7. Accessing a Pair

```cpp
dup2[i].first;
dup2[i].second;
```

Remember that sorting pairs does not separate their first and second values.

### 8. Erase

```cpp
dup1.erase(dup1.begin() + index);
```

Removes an element at a particular position.

Time complexity: O(n) worst case because subsequent elements shift.

Repeated erasing can cause O(n²) time complexity.

### 9. Two Pointers

```cpp
int left = 0;
int right = n - 1;
```

- `left` represents the smallest available element.
- `right` represents the largest available element.

Moving a pointer takes O(1).

---

## 8. Important Points to Remember

1. Always preserve the original indices of nums2 before sorting.
2. Use `pair<int,int>` to store `{value, originalIndex}`.
3. Sort nums1 in ascending order.
4. Sort nums2 pairs in descending order.
5. If the largest available element can win, use it.
6. If it cannot win, sacrifice the smallest element.
7. Use `.second` to place the selected number at the correct original position.
8. Every element must be used exactly once.
9. Avoid repeated `erase()` when two pointers can solve the problem.
10. Equal values do not count as an advantage.

## 9. Complexity Analysis

Let n be the size of the arrays.

| Operation | Time Complexity |
|---|---|
| Copy nums1 | O(n) |
| Sort nums1 | O(n log n) |
| Create pairs | O(n) |
| Sort pairs | O(n log n) |
| Two-pointer traversal | O(n) |

**Overall Time Complexity: O(n log n)**

**Auxiliary Space Complexity: O(n)**

The copied vector, pair vector and answer vector require linear space. Sorting may also use implementation-dependent auxiliary stack space.

## 10. Quick Revision

**Greedy Rule:**

- Win if possible using the largest available number.
- If winning is impossible, sacrifice the smallest available number.

**Pattern:**

Array + Greedy + Sorting + Two Pointers + Original Index Tracking.

**Most Important Learning:**

Instead of repeatedly searching and deleting elements, sorting and using two pointers can reduce an O(n²) approach to O(n log n).
