# How Many Numbers Are Smaller Than the Current Number

**Date:** 13-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 21 | How Many Numbers Are Smaller Than the Current Number | #1365 | Easy | Array / Frequency Counting / Prefix Sum |

## Problem

Given an array `nums`, for each element, find how many numbers in the array are strictly smaller than that element.

Return an array containing these counts in the original order.

**LeetCode:** [1365. How Many Numbers Are Smaller Than the Current Number](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/)

## 1. Brute Force Approach

### Logic
- Traverse the array using an outer loop.
- For every element, traverse the entire array again.
- Compare the current element with every other element.
- Increment the count whenever a smaller element is found.
- Store the count in the answer vector.

### Time Complexity
- Outer loop: O(n)
- Inner loop: O(n)

**Overall: O(n²)**

### Space Complexity
O(n) for the answer vector.

## 2. Optimized Approach – Frequency Counting + Prefix Sum

### Triggering Points (Thought Process)

While trying to optimize the brute-force solution, these observations helped:

1. The brute-force approach repeatedly compares the same values.
2. Instead of repeatedly counting smaller elements, can we store the frequency of every number?
3. The problem constraints specify that `0 <= nums[i] <= 100`.
4. Since the range of values is small, a frequency array can be used instead of sorting.
5. After calculating frequencies, prefix sums can tell us how many elements are smaller than a particular number.

### Logic

**Step 1: Create a frequency array**

- Create a vector of size 101 initialized with zeros.
- Use each number as an index.
- Store how many times each number occurs.

**Step 2: Calculate prefix sum**

- Maintain a variable `sum`, initially zero.
- Traverse the frequency array.
- Store the current sum at each index before adding the current frequency.
- This makes each index represent the number of elements strictly smaller than that index.

**Step 3: Construct the answer**

- Traverse the original array.
- Use each number as an index in the updated frequency array.
- Retrieve the precomputed count and add it to the answer vector.

### Example

Input:

`nums = [8, 1, 2, 2, 3]`

Frequency array (relevant indices):

| Number | Frequency |
|---|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 1 |
| 8 | 1 |

After prefix sum:

| Number | Count of Smaller Numbers |
|---|---:|
| 1 | 0 |
| 2 | 1 |
| 3 | 3 |
| 8 | 4 |

Output:

`[4, 0, 1, 1, 3]`

## 3. C++ Solution

```cpp
class Solution {
public:
    vector<int> smallerNumbersThanCurrent(vector<int>& nums) {

        vector<int> f(101, 0);
        vector<int> ans;

        int temp;
        int sum = 0;

        // Step 1: Count frequencies
        for(int i = 0; i < nums.size(); i++) {
            f[nums[i]]++;
        }

        // Step 2: Calculate prefix sum
        for(int i = 0; i < 101; i++) {
            temp = f[i];
            f[i] = sum;
            sum = sum + temp;
        }

        // Step 3: Build answer
        for(int i = 0; i < nums.size(); i++) {
            ans.push_back(f[nums[i]]);
        }

        return ans;
    }
};
```

## 4. Complexity Analysis

### Brute Force
- **Time Complexity:** O(n²)
- **Space Complexity:** O(n) including the answer vector.

### Optimized Approach
- Frequency counting: O(n)
- Prefix sum calculation: O(101)
- Answer construction: O(n)

**Overall Time Complexity: O(n + 101) = O(n)**

**Auxiliary Space Complexity: O(1)** because the frequency array has a fixed size of 101.

**Total Space Complexity: O(n)** including the answer vector.

## 5. Important Learnings

- Frequency counting avoids repeatedly traversing the array to count occurrences.
- Prefix sum can transform frequency information into cumulative counts.
- The prefix sum must be stored before adding the current frequency because we need strictly smaller elements, not smaller-or-equal elements.
- The original array is used to maintain the correct output order.
- A small and bounded value range can make frequency counting more efficient than sorting.

## 6. Common Mistakes

**1. Incorrect frequency array size**

Using `vector<int> f(100, 0)` is incorrect because index 100 is also a valid input.

Correct: `vector<int> f(101, 0)`.

**2. Incorrect prefix sum order**

Store `sum` before adding the current frequency.

Otherwise, the current element's own occurrences will also be counted.

**3. Forgetting duplicate elements**

Both occurrences of the same number must have the same answer because equal elements are not strictly smaller than each other.

**4. Losing original order**

Do not return the prefix frequency array directly. Use the original array to construct the answer.

## 7. Key Takeaway

**Frequency Counting + Prefix Sum**

Whenever the input values have a small, bounded range, consider using a frequency array. Combining it with prefix sums can help answer cumulative counting questions efficiently.

Reduced the time complexity from **O(n²) to O(n)** using frequency counting and prefix sums.
