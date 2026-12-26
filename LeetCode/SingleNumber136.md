# Single Number

**Date:** 26-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 44 | Single Number | #136 | Easy | Array / Bit Manipulation / XOR |

## 1. Problem in Short

Given a non-empty array of integers, every element appears twice except for one element.

Find and return the element that appears only once.

**Example:**
```cpp
Input: nums = [4,1,2,1,2]
Output: 4
```

## 2. Brute Force Approach – Nested Loops

**Idea:**
- Traverse the array using an outer loop.
- For every element, count its occurrences using an inner loop.
- If the count is exactly 1, return that element.

**Code:**
```cpp
class Solution {
public:
    int singleNumber(vector<int>& nums) {
        for(int i = 0; i < nums.size(); i++) {
            int count = 0;

            for(int j = 0; j < nums.size(); j++) {
                if(nums[i] == nums[j]) {
                    count++;
                }
            }

            if(count == 1) return nums[i];
        }
        return -1;
    }
};
```

**Complexity:**
- Time: O(n²) – Nested loops.
- Space: O(1) – No extra data structures.

## 3. Optimized Approach – Bitwise XOR

**Idea:**

Use the XOR (`^`) operator to eliminate duplicate elements.

Important XOR properties:

| Operation | Result |
|---|---:|
| a ^ a | 0 |
| a ^ 0 | a |
| a ^ b | b ^ a |
| (a ^ b) ^ c | a ^ (b ^ c) |

Since every duplicate appears twice, XOR cancels those elements and leaves only the single number.

**My Solution:**
```cpp
class Solution {
public:
    int singleNumber(vector<int>& nums) {
        int ans = nums[0];

        for(int i = 1; i < nums.size(); i++) {
            ans = ans ^ nums[i];
        }

        return ans;
    }
};
```

## 4. Dry Run

**Input:** `nums = [4,1,2,1,2]`

| Iteration | Operation | ans |
|---|---|---:|
| Initial | nums[0] = 4 | 4 |
| 1 | 4 ^ 1 | 5 |
| 2 | 5 ^ 2 | 7 |
| 3 | 7 ^ 1 | 6 |
| 4 | 6 ^ 2 | 4 |

**Output:** `4`

The duplicate elements cancel each other, leaving 4.

## 5. Complexity Analysis

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(1) |
| Hash Map | O(n) average | O(n) |
| XOR | O(n) | O(1) |

## 6. Important Notes

1. `a ^ a = 0` – XOR of the same numbers is always zero.
2. `a ^ 0 = a` – XOR with zero does not change the number.
3. XOR is commutative: `a ^ b = b ^ a`.
4. XOR is associative: `(a ^ b) ^ c = a ^ (b ^ c)`.
5. XOR does not require sorting or an additional data structure.
6. The XOR approach works because every duplicate appears exactly twice and only one element appears once.

## 7. Key Takeaways

- Recognize problems where duplicate elements appear in pairs.
- Remember XOR properties for array problems.
- Prefer XOR over a Hash Map when the problem guarantees pairs and asks for the unique element.

**Final Approach:** Bitwise XOR

**Time Complexity:** O(n)

**Space Complexity:** O(1)

**Status:** Optimal Solution
