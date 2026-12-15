# Rotate Array

**Date:** 15-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
| ----- | ------------ | -------- | ---------- | ----- |
| 32 | Rotate Array | #189 | Medium | Array / Reversal Algorithm |

## 1. Problem in Short

Rotate an array to the **right by k positions**.

- Last `k` elements move to the beginning.
- Remaining elements shift to the right.
- Modify the original array in-place.
- Use O(1) extra space.

**Example:**

```cpp
nums = [1,2,3,4,5,6,7]
k = 3

Output = [5,6,7,1,2,3,4]
```

## 2. My Approach – Three Reversals Technique

**Idea:** Instead of moving elements individually, reverse different portions of the array to achieve right rotation.

### Three Steps

**Step 1: Reverse the entire array.**

```cpp
[1,2,3,4,5,6,7]
[7,6,5,4,3,2,1]
```

**Step 2: Reverse the first k elements.**

```cpp
[7,6,5,4,3,2,1]
[5,6,7,4,3,2,1]
```

**Step 3: Reverse the remaining elements.**

```cpp
[5,6,7,4,3,2,1]
[5,6,7,1,2,3,4]
```

### My Code

```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        int n = nums.size();
        if(n == 0) return;

        k = k % n;

        reverse(nums.begin(), nums.end());
        reverse(nums.begin(), nums.begin()+k);
        reverse(nums.begin()+k, nums.end());
    }
};
```

## 3. Dry Run

**Input:**

```cpp
nums = [1,2,3,4,5,6,7]
k = 3
```

| Step | Operation | Array |
| ---- | --------- | ----- |
| Initial | Original | [1,2,3,4,5,6,7] |
| 1 | Reverse entire array | [7,6,5,4,3,2,1] |
| 2 | Reverse first 3 elements | [5,6,7,4,3,2,1] |
| 3 | Reverse remaining elements | [5,6,7,1,2,3,4] |

**Final Answer:**

```cpp
[5,6,7,1,2,3,4]
```

## 4. Mistakes I Made

### Mistake 1: Using k > n instead of handling all cases

Initially:

```cpp
if(k > nums.size())
    k = k % nums.size();
```

**Problem:** If `k == n`, the condition doesn't execute. Also, an empty vector would cause modulo by zero.

**Correction:**

```cpp
int n = nums.size();
if(n == 0) return;

k = k % n;
```

**Learning:** Always reduce rotations using modulo.

Example:

```cpp
n = 5, k = 7

k = 7 % 5 = 2
```

Rotating 7 times is equivalent to rotating 2 times.

### Mistake 2: Starting the third reverse from k+1

Initially:

```cpp
reverse(nums.begin()+k+1, nums.end());
```

**Problem:** This skips the element at index `k`.

**Correction:**

```cpp
reverse(nums.begin()+k, nums.end());
```

**Learning:** `reverse(start, end)` includes the starting iterator but excludes the ending iterator.

Remember:

```cpp
reverse(nums.begin(), nums.begin()+k);
```

Reverses indices `0` to `k-1`.

```cpp
reverse(nums.begin()+k, nums.end());
```

Reverses indices `k` to `n-1`.

## 5. Possible Approaches

| Approach | Time | Extra Space |
| -------- | ---- | ----------- |
| Rotate one step repeatedly | O(n*k) | O(1) |
| Temporary array | O(n) | O(n) |
| Three reversals | O(n) | O(1) |

**Chosen approach:** Three Reversals Technique.

It is efficient and satisfies the in-place requirement.

## 6. Pattern Recognition / Triggering Points

When a problem says:

- Rotate array to the RIGHT by k positions.
- Last k elements should come first.
- Modify the original array.
- O(1) extra space required.

Think:

**Three Reversals Technique**

### General Template

```cpp
int n = nums.size();
if(n == 0) return;

k = k % n;

// Reverse everything
reverse(nums.begin(), nums.end());

// Reverse first k elements
reverse(nums.begin(), nums.begin()+k);

// Reverse remaining elements
reverse(nums.begin()+k, nums.end());
```

## 7. Short Revision Notes

- Right rotation → Last k elements move to front.
- Always calculate `k % n`.
- First reverse the entire array.
- Then reverse the first k elements.
- Finally reverse the remaining n-k elements.
- `reverse(start, end)` excludes the ending iterator.
- `begin()+k` means index k.
- Handle empty vectors before modulo.
- `reverse()` modifies the original vector.

## 8. Complexity Analysis

- **Time Complexity:** O(n) – Three reversals, each taking linear time overall.
- **Auxiliary Space:** O(1) – In-place reversal.

## 9. Key Learning

**When an array needs to be rotated in-place, think about reversing the entire array first and then reversing the two individual portions.**

Don't move elements one by one when a reversal technique can solve the problem efficiently.

---

**One-line memory trick:**

Right Rotate by k → `Reverse All → Reverse First k → Reverse Remaining`

**Important formula:** `k = k % n`
