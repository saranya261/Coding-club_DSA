# Move Zeroes

**Date:** 13-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 23 | Move Zeroes | #283 | Easy | Array / Two Pointers |

## Problem

Given an integer array `nums`, move all `0`s to the end while maintaining the relative order of all non-zero elements.

Perform the operation in-place without making a copy of the array.

**LeetCode:** [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/)

## Triggering Points

- Moving zeroes to the end means moving non-zero elements to the beginning.
- Relative order of non-zero elements must be maintained.
- In-place modification is required.
- Avoid using an extra array.

**Think:** Instead of directly moving zeroes, focus on placing non-zero elements at the beginning.

## Approaches

### 1. Brute Force – Extra Space

- Create a temporary vector.
- First store all non-zero elements.
- Then store all zeroes.
- Copy the temporary vector back into the original array.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

### 2. Optimal – Two Pointers

**Main Idea:** Place all non-zero elements at the beginning and let zeroes occupy the remaining positions.

- `i` – traverses the entire array.
- `j` – tracks the position where the next non-zero element should be placed.
- If `nums[i] != 0`, swap `nums[i]` with `nums[j]`.
- Increment `j` whenever a non-zero element is found.
- Zeroes automatically move towards the end.

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

## My Solution

**Approach:** Two Pointers

```cpp
class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int j = 0;

        for(int i = 0; i < nums.size(); i++) {
            if(nums[i] != 0) {
                swap(nums[i], nums[j]);
                j++;
            }
        }
    }
};
```

## Dry Run

**Input:** `[0, 1, 0, 3, 12]`

| i | nums[i] | j | Action |
|---|---|---|---|
| 0 | 0 | 0 | Skip |
| 1 | 1 | 0 | Swap |
| 2 | 0 | 1 | Skip |
| 3 | 3 | 1 | Swap |
| 4 | 12 | 2 | Swap |

**Output:** `[1, 3, 12, 0, 0]`

## Important Notes

- `i` is the fast pointer that traverses the array.
- `j` is the slow pointer that tracks the next non-zero position.
- `j` increments only when a non-zero element is encountered.
- Swapping an element with itself is perfectly valid.
- The relative order of non-zero elements is preserved.

## Common Mistakes

- Incrementing `j` even when the current element is zero.
- Forgetting to maintain the relative order of non-zero elements.
- Using unnecessary extra space when an in-place solution is possible.
- Trying to search for zeroes and non-zeroes separately when one traversal is sufficient.

## Key Learning

**Two Pointers – Slow and Fast Pointer Technique**

When a problem asks you to move certain elements to one side while preserving the order of the remaining elements, consider tracking the position where the next valid element should be placed.
