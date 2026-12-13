# Neither Minimum nor Maximum

**Date:** 13-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 22 | Neither Minimum nor Maximum | #2733 | Easy | Array / Basics |

## Problem

Given an integer array `nums`, return any number that is neither the minimum nor the maximum value in the array. If no such number exists, return `-1`.

**LeetCode:** [2733. Neither Minimum nor Maximum](https://leetcode.com/problems/neither-minimum-nor-maximum/)

## Approach 1: Find Minimum and Maximum

**Idea:**
1. If the array size is less than or equal to 2, return `-1`.
2. Find the minimum and maximum elements.
3. Check the first three elements.
4. Return an element that is neither minimum nor maximum.

**Time Complexity:** O(n)  
**Space Complexity:** O(1)

## Approach 2: Track Minimum and Maximum Indices

**Idea:**
1. Consider only the first three elements.
2. Find the index of the minimum and maximum elements among them.
3. The remaining index is calculated using:

   `Remaining Index = 3 - minIndex - maxIndex`

4. Return the element at the remaining index.

**Why does it work?**

The first three indices are 0, 1 and 2. Their sum is 3. Subtracting the minimum and maximum indices gives the remaining index.

**Time Complexity:** O(1)  
**Space Complexity:** O(1)

## Approach 3: Direct Comparison (Optimal)

**Idea:**

1. If the array size is less than or equal to 2, return `-1`.
2. Compare the first three elements.
3. Return the element that lies between the other two.

**Code:**

```cpp
class Solution {
public:
    int findNonMinOrMax(vector<int>& nums) {
        if(nums.size() <= 2) return -1;

        if ((nums[0] < nums[1] && nums[0] > nums[2]) ||
            (nums[0] > nums[1] && nums[0] < nums[2]))
            return nums[0];

        else if ((nums[1] < nums[0] && nums[1] > nums[2]) ||
                 (nums[1] > nums[0] && nums[1] < nums[2]))
            return nums[1];

        else
            return nums[2];
    }
};
```

**Time Complexity:** O(1)  
**Space Complexity:** O(1)

## Key Learnings

- We don't need to traverse the entire array.
- The first three elements are sufficient.
- Among any three distinct elements, one must lie between the other two.
- Sorting and finding global minimum/maximum are unnecessary.
- Direct comparisons can sometimes eliminate extra variables and loops.

## Common Mistakes

- Forgetting to handle arrays with fewer than 3 elements.
- Comparing values but accidentally storing indices, or vice versa.
- Continuing unnecessary iterations after finding a valid element.
- Using sorting when a few comparisons are sufficient.

## Final Observation

| Approach | Time | Space |
|---|---|---|
| Find Min & Max | O(n) | O(1) |
| Track Min & Max Indices | O(1) | O(1) |
| Direct Comparison | O(1) | O(1) |

**Best Approach:** Direct Comparison — simple, optimal, and requires no extra variables.
