# Find Numbers with Even Number of Digits

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 18 | Find Numbers with Even Number of Digits | #1295 | Easy | Array / Digit Counting / Mathematics |

## Problem

Given an array `nums` of integers, return how many of them contain an even number of digits.

**LeetCode:** [1295. Find Numbers with Even Number of Digits](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/)

## Approach 1: Range Checking

Identify numbers with an even number of digits by checking their ranges.

- 10–99 → 2 digits
- 1000–9999 → 4 digits
- 100000 → 6 digits (based on the problem constraints)

```cpp
class Solution {
public:
    int findNumbers(vector<int>& nums) {
        int count = 0;

        for(int i = 0; i < nums.size(); i++) {
            if((nums[i] > 9 && nums[i] < 100) ||
               (nums[i] > 999 && nums[i] < 10000) ||
               (nums[i] == 100000)) {
                count++;
            }
        }

        return count;
    }
};
```

**Learning:** Range checking is simple when the input constraints are fixed, but it is less flexible if the constraints change.

## Approach 2: Using log10() – Mathematical Approach

The number of digits in a positive integer can be calculated using:

`digits = floor(log10(n)) + 1`

In C++, converting the result to an integer removes the decimal part.

Example:

```cpp
log10(7896) = 3.897...
digits = 3 + 1 = 4
```

### Code

```cpp
class Solution {
public:
    int findNumbers(vector<int>& nums) {
        int count = 0;
        int digits;

        for(int i = 0; i < nums.size(); i++) {
            digits = log10(nums[i]) + 1;

            if(digits % 2 == 0)
                count++;
        }

        return count;
    }
};
```

**Key learning:**
- `log10(n)` calculates the logarithm with base 10.
- Adding 1 gives the number of digits after taking the integer part.
- `% 2 == 0` checks whether the digit count is even.
- This formula assumes positive integers.

## Approach 3: Repeated Division

Another way to count digits is to repeatedly divide the number by 10 until it becomes zero.

Example: `7896`

```text
7896 / 10 = 789
789 / 10  = 78
78 / 10   = 7
7 / 10    = 0

Total divisions = 4
Number of digits = 4
```

### Code

```cpp
int temp = nums[i];
int digits = 0;

while(temp > 0) {
    digits++;
    temp /= 10;
}

if(digits % 2 == 0)
    count++;
```

**Key learning:** Integer division by 10 removes the last digit of a number. Counting the divisions gives the number of digits.

## Dry Run

Input:

```cpp
nums = [12, 345, 2, 6, 7896]
```

| Number | Number of Digits | Even/Odd | Count |
|---|---:|---|---:|
| 12 | 2 | Even | 1 |
| 345 | 3 | Odd | 1 |
| 2 | 1 | Odd | 1 |
| 6 | 1 | Odd | 1 |
| 7896 | 4 | Even | 2 |

**Output:** `2`

## Common Mistakes and Important Notes

1. **Forgetting the `+1` in the logarithm formula**

   `log10(7896)` gives approximately `3.897`, not 4. We need to add 1 after converting to an integer.

2. **Using `log10(0)`**

   `log10(0)` is undefined. The formula requires a positive integer. The given problem guarantees positive numbers.

3. **Not understanding integer division**

   In repeated division, `temp /= 10` removes the last digit because integer division discards the decimal part.

4. **Hardcoding ranges without checking constraints**

   Range checking works here because the maximum input value is 100000. If constraints change, additional ranges may be needed.

5. **Using `== 100000` instead of `>= 100000`**

   Under the given constraints, 100000 is the only six-digit number. If larger numbers were allowed, checking only equality would miss them.

6. **Modifying the original array unnecessarily**

   Use a temporary variable when counting digits through repeated division.

## Complexity Analysis

Let `n` be the number of elements in the array and `d` be the maximum number of digits in an element.

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Range Checking | O(n) | O(1) |
| log10() | O(n) | O(1) |
| Repeated Division | O(n × d) | O(1) |

For this problem, the maximum number of digits is 6, so repeated division is effectively O(n) under the given constraints.

## Key Takeaways

- Learned three ways to count digits in an integer.
- Understood the mathematical formula using `log10()`.
- Practised checking even and odd values using the modulo operator.
- Learned why range-based solutions depend on input constraints.
- Repeated division is a flexible approach for counting digits without relying on logarithms.

**Revision reminder:** Remember the formula `floor(log10(n)) + 1` for positive integers and the repeated division technique as an alternative.
