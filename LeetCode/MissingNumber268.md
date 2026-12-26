
# 268. Missing Number

**Date:** 26-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 37 | Missing Number | #268 | Easy | Array / Sorting / XOR |

## 1. Problem in Short
Given an array containing `n` distinct numbers from the range `[0, n]`, find the only number missing from the array.

## 2. Approach 1: Sorting

### Intuition
- Sort the array.
- Traverse the array and compare each element with its index.
- If `nums[i] != i`, return `i`.
- If all elements match, return `nums.size()`.

### Code
```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        sort(nums.begin(), nums.end());

        for(int i = 0; i < nums.size(); i++) {
            if(i != nums[i]) {
                return i;
            }
        }

        return nums.size();
    }
};
```

**Complexity:**
- Time: O(n log n)
- Space: O(log n) auxiliary space.

## 3. Approach 2: Visited Array

### Intuition
- Create a vector of size `n+1`, initialized with zeros.
- Mark the indices corresponding to the numbers present in the original array as `1`.
- Traverse the new vector and return the index containing `0`.

### Code
```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        vector<int> v(nums.size() + 1, 0);

        for(int i = 0; i < nums.size(); i++) {
            v[nums[i]] = 1;
        }

        for(int i = 0; i < v.size(); i++) {
            if(v[i] != 1) return i;
        }

        return 0;
    }
};
```

**Complexity:**
- Time: O(n)
- Space: O(n)

## 4. Approach 3: Mathematical Sum

### Intuition
The sum of all numbers from `0` to `n` is:

`ExpectedSum = n * (n + 1) / 2`

The array contains all these numbers except one.

Therefore:

`MissingNumber = ExpectedSum - ActualSum`

### Code
```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        long long n = nums.size();
        long long expectedSum = n * (n + 1) / 2;
        long long actualSum = 0;

        for(int i = 0; i < nums.size(); i++) {
            actualSum += nums[i];
        }

        return expectedSum - actualSum;
    }
};
```

### Dry Run

**Input:** `nums = [3, 0, 1]`

- n = 3
- Expected sum = 3 * 4 / 2 = 6
- Actual sum = 3 + 0 + 1 = 4
- Missing number = 6 - 4 = 2

**Output:** `2`

**Complexity:**
- Time: O(n)
- Space: O(1)

**Note:** Use `long long` to avoid integer overflow during sum calculation.

## 5. Approach 4: XOR (Optimal)

### Intuition
XOR has three important properties:

1. `a ^ a = 0` – Same numbers cancel each other.
2. `a ^ 0 = a` – XOR with zero does not change the number.
3. XOR is commutative and associative:
   - `a ^ b = b ^ a`
   - `(a ^ b) ^ c = a ^ (b ^ c)`

XOR all numbers from `0` to `n` and all elements in the given array.

Every number appearing in both groups cancels out, leaving only the missing number.

### Code
```cpp
class Solution {
public:
    int missingNumber(vector<int>& nums) {
        int a = 0;
        int b = 0;

        for(int i = 0; i < nums.size(); i++) {
            a = a ^ nums[i];
            b = b ^ i;
        }

        b = b ^ nums.size();

        return a ^ b;
    }
};
```

### Dry Run

**Input:** `nums = [3, 0, 1]`

| i | a = a ^ nums[i] | b = b ^ i |
|---|---|---|
| 0 | 3 | 0 |
| 1 | 3 | 1 |
| 2 | 2 | 3 |

After the loop:

`b = 3 ^ 3 = 0`

Final result:

`a ^ b = 2 ^ 0 = 2`

**Output:** `2`

**Complexity:**
- Time: O(n)
- Space: O(1)

## 6. Complexity Comparison

| Approach | Time | Space |
|---|---|---|
| Sorting | O(n log n) | O(log n) |
| Visited Array | O(n) | O(n) |
| Mathematical Sum | O(n) | O(1) |
| XOR | O(n) | O(1) |

## 7. Important Learnings

- Sorting can identify missing elements through index comparison.
- Visited arrays help track which numbers are present.
- Mathematical sum can find the missing number using the sum formula.
- XOR cancels matching values and leaves the missing number.
- Both Mathematical Sum and XOR achieve O(n) time and O(1) auxiliary space.
- Use `long long` in the mathematical approach to avoid overflow.
- Always consider edge cases such as an empty array.
