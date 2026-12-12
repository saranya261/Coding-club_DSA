# Shuffle the Array

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 16 | Shuffle the Array | #1470 | Easy | Array / Basics |

## Problem

Given an array `nums` consisting of `2n` elements in the form `[x1, x2, ..., xn, y1, y2, ..., yn]`, return the array in the form `[x1, y1, x2, y2, ..., xn, yn]`.

**LeetCode:** [1470. Shuffle the Array](https://leetcode.com/problems/shuffle-the-array/)

## Approach: Two Pointers Using Indexing

- The array contains two halves.
- The first half contains elements from index `0` to `n-1`.
- The second half contains elements from index `n` to `2n-1`.
- Iterate through the first half using a single loop.
- For every element at index `i`, insert:
  1. `nums[i]` – element from the first half.
  2. `nums[i+n]` – corresponding element from the second half.
- Use `push_back()` to insert elements alternately into the result vector.

## Code

```cpp
class Solution {
public:
    vector<int> shuffle(vector<int>& nums, int n) {
       vector<int>ans;
       for(int i=0;i<n;i++) {
        ans.push_back(nums[i]);
        ans.push_back(nums[i+n]);
       }
       return ans;
    }
};
```

## Dry Run

**Input:**
```cpp
nums = [2,5,1,3,4,7]
n = 3
```

The two halves are:

- First half: `[2,5,1]`
- Second half: `[3,4,7]`

| Iteration | i | nums[i] | nums[i+n] | ans |
|---|---|---|---|---|
| 1 | 0 | 2 | 3 | [2,3] |
| 2 | 1 | 5 | 4 | [2,3,5,4] |
| 3 | 2 | 1 | 7 | [2,3,5,4,1,7] |

**Output:**
```cpp
[2,3,5,4,1,7]
```

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) | The loop executes n times, performing two insertions per iteration. |
| Auxiliary Space | O(n) | The additional vector stores 2n elements. |

## Key Learnings

- `push_back()` inserts an element at the end of a vector.
- `nums[i+n]` accesses the corresponding element from the second half.
- A single loop can process elements from two different parts of an array.
- When the input is divided into two equal halves, the corresponding index in the second half can be calculated using `i+n`.

## Useful Notes for Revision

- **Array size:** The given array contains exactly `2n` elements.
- **Second half starting index:** `n`.
- **Corresponding index:** If the first-half index is `i`, the second-half index is `i+n`.
- **Loop condition:** `i<n`, because we only need to iterate through the first half.
- **Result size:** The output contains `2n` elements.
- No sorting or swapping is required. We simply construct a new vector in the required order.

## Common Mistakes to Avoid

1. **Using `nums[i+1]` instead of `nums[i+n]`:** This accesses the next element in the first half rather than the corresponding element in the second half.

2. **Using `i <= n` in the loop:** This causes an extra iteration and can result in out-of-bounds access.

3. **Forgetting the second insertion:** Both `nums[i]` and `nums[i+n]` must be inserted during every iteration.

4. **Confusing array indices with element positions:** Remember that the second half starts at index `n`, not `n+1`.

5. **Creating an unnecessarily complicated solution:** This problem only requires one loop and an additional vector.

## Final Takeaway

Whenever an array is divided into two equal halves and corresponding elements need to be combined alternately, think about using `i` for the first half and `i+n` for the second half.

**Pattern:** `nums[i]` + `nums[i+n]`
