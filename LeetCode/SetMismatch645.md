# 645. Set Mismatch

**Date:** 26-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 43 | Set Mismatch | #645 | Easy | Array / Hashing / Index Marking / Mathematics |

## 1. Problem in Short

An array originally contains all numbers from `1` to `n`.

Due to an error:
- One number appears twice.
- Another number is missing.

Find the duplicate and missing numbers.

## 2. Approach 1: Frequency Counting

**Idea:** Create a frequency array to count how many times each number occurs.

- Create a vector of size `n`, initialized with 0.
- For every number, increment its corresponding index using `nums[i] - 1`.
- Frequency `2` indicates the duplicate.
- Frequency `0` indicates the missing number.

**Code:**

```cpp
class Solution {
public:
    vector<int> findErrorNums(vector<int>& nums) {
        vector<int> v(nums.size(), 0);
        vector<int> ans;

        for (int i = 0; i < nums.size(); i++) {
            v[nums[i] - 1]++;
        }

        for (int i = 0; i < v.size(); i++) {
            if (v[i] == 2)
                ans.push_back(i + 1);

            if (v[i] == 0)
                ans.push_back(i + 1);
        }

        return ans;
    }
};
```

**Complexity:**
- Time: O(n)
- Space: O(n)

## 3. Approach 2: Mathematical Approach

**Idea:** Use the sum and sum of squares to form two equations.

Let:
- `x` = duplicate number
- `y` = missing number

**Equation 1: Difference of sums**

Expected sum:

`n * (n + 1) / 2`

Actual sum:

`Sum of all elements in nums`

Therefore:

`actualSum - expectedSum = x - y`

**Equation 2: Difference of squares**

Expected sum of squares:

`n * (n + 1) * (2 * n + 1) / 6`

Actual sum of squares:

`Sum of squares of all elements in nums`

Therefore:

`actualSqSum - expectedSqSum = x² - y²`

Using:

`x² - y² = (x - y) * (x + y)`

We can calculate `x + y`, then solve both equations to obtain the duplicate and missing numbers.

**Code:**

```cpp
class Solution {
public:
    vector<int> findErrorNums(vector<int>& nums) {
        long long n = nums.size();

        long long expectedSum = n * (n + 1) / 2;
        long long expectedSqSum = n * (n + 1) * (2 * n + 1) / 6;

        long long actualSum = 0;
        long long actualSqSum = 0;

        for (int num : nums) {
            actualSum += num;
            actualSqSum += (long long)num * num;
        }

        long long diff = actualSum - expectedSum;
        long long sqDiff = actualSqSum - expectedSqSum;

        long long sum = sqDiff / diff;

        long long duplicate = (diff + sum) / 2;
        long long missing = sum - duplicate;

        return {(int)duplicate, (int)missing};
    }
};
```

**Complexity:**
- Time: O(n)
- Auxiliary Space: O(1)

**Note:** Use `long long` to avoid integer overflow.

## 4. Approach 3: Index Marking

**Idea:** Use the input array itself as a marking array instead of creating an extra frequency vector.

- Map each number to its corresponding index using `abs(nums[i]) - 1`.
- Mark the corresponding element negative.
- If the element is already negative, that number is the duplicate.
- After marking, any positive element indicates the missing number.

**Code:**

```cpp
class Solution {
public:
    vector<int> findErrorNums(vector<int>& nums) {
        int duplicate = -1;
        int missing = -1;

        for (int i = 0; i < nums.size(); i++) {
            int index = abs(nums[i]) - 1;

            if (nums[index] < 0) {
                duplicate = abs(nums[i]);
            }
            else {
                nums[index] = -nums[index];
            }
        }

        for (int i = 0; i < nums.size(); i++) {
            if (nums[i] > 0) {
                missing = i + 1;
            }
        }

        return {duplicate, missing};
    }
};
```

**Complexity:**
- Time: O(n)
- Auxiliary Space: O(1)

**Note:** This approach modifies the original input array.

## 5. Dry Run – Index Marking

Input: `nums = [1, 2, 2, 4]`

| Step | Number | Corresponding Index | Array |
|---|---:|---:|---|
| Initial | - | - | [1, 2, 2, 4] |
| 1 | 1 | 0 | [-1, 2, 2, 4] |
| 2 | 2 | 1 | [-1, -2, 2, 4] |
| 3 | 2 | 1 | Duplicate found: 2 |
| 4 | 4 | 3 | [-1, -2, 2, -4] |

Index 2 remains positive, so the missing number is `2 + 1 = 3`.

**Output:** `[2, 3]`

## 6. Approaches Comparison

| Approach | Time | Auxiliary Space |
|---|---|---|
| Frequency Counting | O(n) | O(n) |
| Mathematical | O(n) | O(1) |
| Index Marking | O(n) | O(1) |

## 7. Key Learnings

- Frequency arrays can identify duplicates and missing elements.
- `nums[i] - 1` maps values from `1...n` to indices `0...n-1`.
- Mathematical equations can eliminate the need for an extra array.
- Index marking uses negative values to track visited elements.
- `abs()` helps retrieve the original value after marking.
- Use `long long` when calculating sums of squares.

**Important:** Index marking is an in-place technique, while the mathematical approach uses equations to find the answer without modifying the input.
