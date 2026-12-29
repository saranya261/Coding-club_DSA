# Running Sum of 1d Array

**LeetCode:** [#1480 – Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/)  
**Date:** 29-12-2026  
**Difficulty:** Easy  
**Topic:** Array / Prefix Sum

## 1. Problem in Short

Given an array `nums`, return an array where each element contains the sum of all elements from index 0 to that index.

Formula:

`ans[i] = nums[0] + nums[1] + ... + nums[i]`

## 2. My Approach – Prefix Sum Using Extra Array

### Main idea

1. Declare a variable `sum = 0`.
2. Traverse the array.
3. Add the current element to `sum`.
4. Push the updated sum into the answer vector.
5. Return the answer vector.

### My Accepted Code

```cpp
class Solution {
public:
    vector<int> runningSum(vector<int>& nums) {
        int sum = 0;
        vector<int> ans;

        for(int i = 0; i < nums.size(); i++) {
            sum = sum + nums[i];
            ans.push_back(sum);
        }

        return ans;
    }
};
```

## 3. Dry Run

**Input:**

```cpp
nums = {1, 2, 3, 4};
```

| Index | Current Element | Running Sum | Answer |
|---|---:|---:|---|
| 0 | 1 | 1 | [1] |
| 1 | 2 | 3 | [1, 3] |
| 2 | 3 | 6 | [1, 3, 6] |
| 3 | 4 | 10 | [1, 3, 6, 10] |

**Output:**

```cpp
[1, 3, 6, 10]
```

## 4. Important Concepts Learned

### Prefix Sum

Prefix sum is the cumulative sum of array elements from the beginning up to the current index.

For example:

```cpp
nums = {1, 2, 3, 4};
prefix = {1, 3, 6, 10};
```

### Important syntax

**1. Initialize a sum variable**

```cpp
int sum = 0;
```

**2. Update cumulative sum**

```cpp
sum += nums[i];
```

Equivalent to:

```cpp
sum = sum + nums[i];
```

**3. Insert into vector**

```cpp
ans.push_back(sum);
```

**4. Return vector**

```cpp
return ans;
```

## 5. Alternative Approach – In-place Prefix Sum

Instead of creating another vector, modify the original array.

```cpp
class Solution {
public:
    vector<int> runningSum(vector<int>& nums) {
        for(int i = 1; i < nums.size(); i++) {
            nums[i] += nums[i-1];
        }

        return nums;
    }
};
```

### Idea

The previous index already stores the previous running sum.

Therefore:

```cpp
nums[i] += nums[i-1];
```

adds the previous prefix sum to the current element.

Example:

```text
Original:  1  2  3  4
After:     1  3  6  10
```

## 6. Complexity Analysis

Let n = number of elements.

| Approach | Time Complexity | Auxiliary Space |
|---|---|---|
| Extra answer vector | O(n) | O(n) |
| In-place modification | O(n) | O(1) |

Both approaches traverse the array only once.

## 7. Important Points to Remember

1. Prefix sum stores cumulative sums.
2. Start with `sum = 0`.
3. Add the current element before pushing the result.
4. `push_back()` inserts an element at the end of a vector.
5. In-place modification can reduce auxiliary space.
6. The first element is already its own running sum.
7. The in-place approach starts its loop from index 1.

## 8. Revision Questions

1. What is a prefix sum?
2. Why do we initialize `sum = 0`?
3. Why do we update sum before `push_back()`?
4. What does `push_back()` do?
5. Why does the in-place approach start from index 1?
6. What is the difference between O(n) auxiliary space and O(1) auxiliary space?

### One-line Revision

Maintain a cumulative sum while traversing the array and push each updated sum into the answer vector.
