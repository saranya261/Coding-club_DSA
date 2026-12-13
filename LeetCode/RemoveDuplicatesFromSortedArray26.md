# Remove Duplicates from Sorted Array

**Date:** 13-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 24 | Remove Duplicates from Sorted Array | #26 | Easy | Array / Two Pointers |

## Problem

Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once.

Maintain the relative order of the elements.

Return the number of unique elements `k`.

The first `k` elements of the array should contain the unique elements.

**LeetCode:** [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

## Triggering Points

- The array is already sorted, so duplicate elements are always adjacent.
- Each unique element should appear only once.
- In-place modification is required.
- Avoid using an extra array or data structure.

**Think:** Instead of removing duplicates physically, focus on placing unique elements at the beginning of the array.

## Approaches

### 1. Brute Force – Extra Space

- Create a temporary vector.
- Traverse the original array.
- Add an element to the temporary vector only if it is different from the last inserted element.
- Copy the unique elements back into the original array.
- Return the size of the temporary vector.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

### 2. Optimal – Two Pointers

**Main Idea:** Maintain unique elements at the beginning of the same array.

- `i` – tracks the position of the last unique element.
- `j` – traverses the array to find the next unique element.
- Initialize `i = 0` and `j = 1`.
- If `nums[i] == nums[j]`, skip the duplicate by incrementing `j`.
- If `nums[i] != nums[j]`:
  - Increment `i`.
  - Assign `nums[j]` to `nums[i]`.
  - Increment `j`.
- Continue until `j` reaches the end.
- Return `i + 1` because indexing starts from zero.

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

## My Solution

**Approach:** Two Pointers

```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        int i = 0;
        int j = 1;

        while(j < nums.size()) {
            if(nums[i] != nums[j]) {
                nums[i + 1] = nums[j];
                i++;
            }
            j++;
        }

        return i + 1;
    }
};
```

## Dry Run

**Input:** `[1, 1, 2, 2, 3]`

| i | j | Comparison | Action |
|---|---|---|---|
| 0 | 1 | 1 == 1 | Skip duplicate |
| 0 | 2 | 1 != 2 | Place 2 at index 1 |
| 1 | 3 | 2 == 2 | Skip duplicate |
| 1 | 4 | 2 != 3 | Place 3 at index 2 |

**Modified Array:** `[1, 2, 3, 2, 3]`

**Output:** `3`

The first 3 elements contain the unique values: `[1, 2, 3]`.

## Important Notes

- Sorted arrays make duplicate detection easier because duplicates are adjacent.
- `i` tracks the last unique element.
- `j` traverses the array to find new unique elements.
- Increment `i` only when a new unique element is found.
- Direct assignment is sufficient; swapping is unnecessary.
- Return `i + 1`, not `i`.
- Only the first `k` elements matter; the remaining elements can contain any values.
- For an array containing one element, the answer is `1`.

## Common Mistakes

- Using `j <= nums.size()` instead of `j < nums.size()`.
- Accessing `nums[j]` before checking the boundary.
- Incrementing `i` even when a duplicate is encountered.
- Incrementing `j` beyond the array boundary and accessing it again.
- Returning `i` instead of `i + 1`.
- Assuming the remaining elements after the first `k` positions must also be removed or rearranged.

## Key Learning

**Two Pointers – Slow and Fast Pointer Technique**

When an array is sorted and duplicates need to be removed in-place, use one pointer to track the position of the last unique element and another pointer to search for the next unique element.

Instead of deleting elements, overwrite duplicate positions with newly found unique elements.
