# Remove Element

**Date:** 13-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 25 | Remove Element | #27 | Easy | Array / Two Pointers |

## Problem

Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in-place.

The order of the elements may be changed.

Return the number of elements `k` that are not equal to `val`.

The first `k` elements of the array must contain all elements that are not equal to `val`.

**LeetCode:** [27. Remove Element](https://leetcode.com/problems/remove-element/)

## Triggering Points

- We need to remove all occurrences of a particular value.
- In-place modification is required.
- The size of the original array should not change.
- The remaining elements can be in any order.
- Extra space should be avoided.

**Think:** Instead of physically deleting elements, focus on moving all elements that are NOT equal to `val` towards the beginning.

## Approaches

### 1. Brute Force – Extra Space

- Create a temporary vector.
- Traverse the original array.
- Add only elements that are not equal to `val`.
- Copy the valid elements back into the original array.
- Return the size of the temporary vector.

**Time Complexity:** O(n)  
**Space Complexity:** O(n)

### 2. Optimal – Two Pointers (Slow and Fast)

**Main Idea:** Maintain all valid elements at the beginning of the same array.

- `i` – Fast pointer that traverses the entire array.
- `j` – Slow pointer that tracks the next position for a valid element.
- Initialize `j = 0`.
- Traverse the array using `i`.
- If `nums[i] != val`:
  - Place `nums[i]` at `nums[j]`.
  - Increment `j`.
- If `nums[i] == val`, skip it.
- Continue until `i` reaches the end.
- Return `j`, because it represents the count of valid elements.

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

### 3. Alternative – Two Pointers (Opposite Direction)

**Main Idea:** Replace unwanted elements with valid elements from the right side.

- `i` – Starts from the beginning.
- `j` – Starts from the last index.
- If `nums[j] == val`, decrement `j` until a valid element is found or the pointers cross.
- If `nums[i] == val`, swap it with `nums[j]` and decrement `j`.
- Otherwise, increment `i`.
- Stop when `i >= j`.
- Return `j + 1`.

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

**Note:** This approach does not preserve the relative order of elements, which is allowed in this problem.

## My Solution

**Approach:** Two Pointers – Opposite Direction (Swapping)

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int i = 0;
        int j = nums.size() - 1;

        while(i <= j) {
            if(nums[i] == val) {
                if(nums[j] == val) {
                    j--;
                }
                else {
                    swap(nums[i], nums[j]);
                    j--;
                    i++;
                }
            }
            else {
                i++;
            }
        }

        return j + 1;
    }
};
```

## Standard Two Pointers Approach

**Slow and Fast Pointer Pattern**

```cpp
class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int j = 0;

        for(int i = 0; i < nums.size(); i++) {
            if(nums[i] != val) {
                nums[j] = nums[i];
                j++;
            }
        }

        return j;
    }
};
```

**Pointer roles:**

- `i` – Fast pointer: searches for valid elements.
- `j` – Slow pointer: maintains the position where the next valid element should be placed.

**Why this works:**

Whenever a valid element is found, it is placed at the next available position at the beginning of the array.

## Dry Run

**Input:** `nums = [0,1,2,2,3,0,4,2]`, `val = 2`

Using the standard Slow and Fast Pointer approach:

Initially, `j = 0`.

| i | nums[i] | Condition | Action | j |
|---|---|---|---|---|
| 0 | 0 | Not equal | Place at index 0 | 1 |
| 1 | 1 | Not equal | Place at index 1 | 2 |
| 2 | 2 | Equal | Skip | 2 |
| 3 | 2 | Equal | Skip | 2 |
| 4 | 3 | Not equal | Place at index 2 | 3 |
| 5 | 0 | Not equal | Place at index 3 | 4 |
| 6 | 4 | Not equal | Place at index 4 | 5 |
| 7 | 2 | Equal | Skip | 5 |

**Modified Array:** `[0,1,3,0,4,0,4,2]`

**Output:** `5`

The first five elements contain all valid values: `[0,1,3,0,4]`.

## Important Notes

- The problem does not require physically deleting elements.
- Focus on moving valid elements to the beginning.
- In the standard approach, `i` searches and `j` places.
- Increment `j` only when a valid element is found.
- Direct assignment is sufficient; swapping is unnecessary in the standard approach.
- Return `j`, not `j + 1`, because `j` already represents the count.
- In the opposite-direction approach, return `j + 1`.
- The remaining elements after the first `k` positions do not matter.
- If no occurrence of `val` exists, return `nums.size()`.
- If all elements equal `val`, return `0`.
- For an empty array, return `0`.

## Common Mistakes

- Returning the last valid index instead of the count of valid elements.
- Returning `j + 1` in the standard Slow and Fast Pointer approach.
- Incrementing the slow pointer even when the current element equals `val`.
- Accessing `nums[j]` without checking whether `j >= 0`.
- Using `i <= nums.size()` instead of `i < nums.size()`.
- Forgetting that `nums.size()` returns an unsigned value in C++.
- Not checking whether the two pointers have crossed in the opposite-direction approach.
- Assuming the remaining elements after index `k - 1` must be removed.

## Key Learning

**Two Pointers – Slow and Fast Pointer Technique**

When a problem asks you to remove unwanted elements in-place and keep the remaining valid elements at the beginning, think about the Slow and Fast Pointer pattern.

- Fast pointer (`i`) searches for valid elements.
- Slow pointer (`j`) maintains the next available position.
- Place valid elements at the beginning instead of physically deleting unwanted elements.

**Pattern Recognition:**

- Remove unwanted elements → Slow and Fast Pointers.
- Remove duplicates from a sorted array → Slow and Fast Pointers.
- Move zeroes to the end → Slow and Fast Pointers.
- Replace unwanted elements from the opposite end when order does not matter → Opposite Direction Two Pointers.

**Remember:** Moving unwanted elements out of the way is often easier than deleting them.
