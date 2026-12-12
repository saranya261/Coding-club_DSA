# Concatenation of Array

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 15 | Concatenation of Array | #1929 | Easy | Array / Basics |

## Problem

Given an integer array `nums` of length `n`, create an array `ans` of length `2 * n` such that `ans` consists of two concatenations of `nums`.

In simple words, repeat the entire array twice.

**LeetCode:** [Concatenation of Array – #1929](https://leetcode.com/problems/concatenation-of-array/)

**Difficulty:** Easy

**Topic:** Array / Basic

## Example

**Input:**
```cpp
nums = [1, 2, 1]
```

**Output:**
```cpp
[1, 2, 1, 1, 2, 1]
```

## Approach

- Create an empty vector `ans` to store the result.
- Traverse the original array using the first loop.
- Insert every element of `nums` into `ans` using `push_back()`.
- Use a second loop to traverse the original array again.
- Insert the same elements into `ans` again.
- Return the resulting vector.

**Important:** We use two separate loops because the required output is the entire original array followed by another complete copy.

## Solution

```cpp
class Solution {
public:
    vector<int> getConcatenation(vector<int>& nums) {
        vector<int>ans;
        for(int i=0;i<nums.size();i++){
            ans.push_back(nums[i]);
        }
        for(int i=0;i<nums.size();i++){
            ans.push_back(nums[i]);
        }
        return ans;
    }
};
```

## Dry Run

**Input:**
```cpp
nums = [1, 2, 3]
```

Initially:
```cpp
ans = []
```

**First loop:**

| Iteration | Element | ans |
|---|---|---|
| i = 0 | 1 | [1] |
| i = 1 | 2 | [1, 2] |
| i = 2 | 3 | [1, 2, 3] |

**Second loop:**

| Iteration | Element | ans |
|---|---|---|
| i = 0 | 1 | [1, 2, 3, 1] |
| i = 1 | 2 | [1, 2, 3, 1, 2] |
| i = 2 | 3 | [1, 2, 3, 1, 2, 3] |

**Final Output:**
```cpp
[1, 2, 3, 1, 2, 3]
```

## Key Learning

- **`vector<int> ans`:** Creates an empty vector to store the result.
- **`push_back()`:** Adds an element to the end of a vector.
- **`nums.size()`:** Returns the number of elements in the original array.
- **Two loops:** Help us copy the complete array twice, one after another.
- **`return ans`:** Returns the newly created concatenated array.

## Why Two Separate Loops?

Consider:
```cpp
nums = [1, 2, 3]
```

We need:
```cpp
[1, 2, 3, 1, 2, 3]
```

The first loop copies the complete array, and the second loop copies it again.

**Important difference:**

If we use `push_back()` twice inside the same loop:

```cpp
for(int i=0; i<nums.size(); i++){
    ans.push_back(nums[i]);
    ans.push_back(nums[i]);
}
```

The output becomes:
```cpp
[1, 1, 2, 2, 3, 3]
```

This is incorrect because we need two complete copies, not two consecutive copies of each individual element.

## Common Mistakes

1. **Using two `push_back()` statements inside one loop:** This produces `[1,1,2,2,3,3]` instead of `[1,2,3,1,2,3]`.

2. **Traversing `ans` instead of `nums`:** We should traverse the original array because `ans` is the result we are building.

3. **Returning the original array:** The problem requires a new array containing twice the original elements.

4. **Incorrect loop condition:** Use `i < nums.size()`, not `i <= nums.size()`, because vector indexing starts at 0.

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) | Two loops traverse the original array, each taking O(n) time. |
| Space | O(n) | The new vector stores 2n elements. |

**Note:** O(2n) simplifies to O(n) in Big-O notation.

## Important Notes

- `push_back()` inserts elements at the end of a vector.
- The original `nums` array is not modified.
- The resulting array always contains exactly `2 * n` elements.
- Two separate loops preserve the required concatenation order.
- This solution is already optimal in time complexity: O(n).

## Quick Revision

| Concept | Remember |
|---|---|
| `push_back()` | Adds an element to the end |
| `nums.size()` | Gives array length |
| Two loops | Copies the entire array twice |
| O(n) | Time complexity |
| O(n) | Auxiliary space complexity |

**Key Takeaway:** Concatenation means joining two complete arrays one after another. Always understand the required order before deciding how to use loops.
