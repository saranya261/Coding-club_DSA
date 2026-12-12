# Find All Numbers Disappeared in an Array

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 14 | Find All Numbers Disappeared in an Array | #448 | Easy | Array / Index Marking |

## Problem

Given an array `nums` of length `n`, where all integers are in the range `[1, n]`, some elements appear twice and others appear once.

Return an array containing all the integers in the range `[1, n]` that do not appear in `nums`.

**LeetCode:** [Find All Numbers Disappeared in an Array – #448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/)

**Difficulty:** Easy

**Topic:** Array / Index Marking

## Approach 1: Using `unordered_set`

- Create an `unordered_set` to store all the elements in the array.
- Traverse the array and insert every element into the set.
- Iterate from `1` to `n`.
- Use `find()` to check whether each number exists in the set.
- If a number is not found, add it to the answer vector.
- Return the answer vector.

**Complexity Analysis:**

| Complexity | Value |
|---|---|
| Time | O(n) average |
| Space | O(n) |

This approach works, but we can optimize the extra space.

## Approach 2: Index Marking (Optimal Approach)

Instead of creating another data structure, we can use the original array itself to mark which numbers are present.

### Main Idea

Every number in the array belongs to the range `[1, n]`.

We can use the number itself to identify its corresponding index.

**Important relationship:**

| Number | Corresponding Index |
|---|---|
| 1 | 0 |
| 2 | 1 |
| 3 | 2 |
| 4 | 3 |
| 5 | 4 |

Formula:

`index = abs(nums[i]) - 1`

### How does marking work?

- Traverse the array.
- For every element, calculate its corresponding index using `abs(nums[i]) - 1`.
- Make the element at that index negative.
- A negative value indicates that the corresponding number exists in the array.
- If the value is already negative, keep it negative.

After marking all elements:
- Negative value → Number is present.
- Positive value → Number is missing.

## Dry Run

**Input:**

```cpp
nums = [4,3,2,7,8,2,3,1]
```

Initially:

```cpp
[4,3,2,7,8,2,3,1]
```

### Step 1: Mark the corresponding indices

| Current Number | Index = abs(nums[i]) - 1 | Array after marking |
|---|---|---|
| 4 | 3 | [4,3,2,-7,8,2,3,1] |
| 3 | 2 | [4,3,-2,-7,8,2,3,1] |
| -2 | 1 | [4,-3,-2,-7,8,2,3,1] |
| -7 | 6 | [4,-3,-2,-7,8,2,-3,1] |
| 8 | 7 | [4,-3,-2,-7,8,2,-3,-1] |
| 2 | 1 | [4,-3,-2,-7,8,2,-3,-1] |
| -3 | 2 | [4,-3,-2,-7,8,2,-3,-1] |
| -1 | 0 | [-4,-3,-2,-7,8,2,-3,-1] |

**Final marked array:**

```cpp
[-4,-3,-2,-7,8,2,-3,-1]
```

### Step 2: Find the missing numbers

Traverse the array again.

| Index | Value | Condition | Result |
|---|---|---|---|
| 0 | -4 | Negative | Present |
| 1 | -3 | Negative | Present |
| 2 | -2 | Negative | Present |
| 3 | -7 | Negative | Present |
| 4 | 8 | Positive | Missing → 5 |
| 5 | 2 | Positive | Missing → 6 |
| 6 | -3 | Negative | Present |
| 7 | -1 | Negative | Present |

**Output:**

```cpp
[5,6]
```

## Solution

```cpp
class Solution {
public:
    vector<int> findDisappearedNumbers(vector<int>& nums) {
        vector<int> ans;

        for(int i=0; i<nums.size(); i++){
            nums[abs(nums[i])-1] = -abs(nums[abs(nums[i])-1]);
        }

        for(int i=0; i<nums.size(); i++){
            if(nums[i] > 0)
                ans.push_back(i+1);
        }

        return ans;
    }
};
```

## Important Concepts Used

### 1. Why `abs()` is necessary

We use:

```cpp
abs(nums[i]) - 1
```

During marking, some array elements become negative.

For example:

```cpp
nums[i] = -4;
```

If we directly calculate:

```cpp
nums[i] - 1
```

We get `-5`, which is an invalid array index.

Using:

```cpp
abs(nums[i]) - 1
```

We get `3`, which is the correct index for number `4`.

**Key Point:** Always use `abs()` when reading a value that might have already been modified.

### 2. Why do we use `-abs()`?

```cpp
nums[index] = -abs(nums[index]);
```

This ensures that the element stays negative.

- Positive value becomes negative.
- Negative value remains negative.
- Repeated elements will not accidentally turn the value positive again.

### 3. Why do we push `i + 1` instead of `i`?

Array indices start from `0`, but the numbers start from `1`.

For example:

- Index 0 represents number 1.
- Index 1 represents number 2.
- Index 4 represents number 5.

Therefore:

```cpp
ans.push_back(i+1);
```

## Mistakes I Made During Implementation

### Mistake 1: Incorrect placement of `abs()`

Initially, I wrote:

```cpp
abs(nums[i] - 1)
```

**Problem:** If `nums[i]` is already negative, the calculated index becomes incorrect.

**Correction:**

```cpp
abs(nums[i]) - 1
```

### Mistake 2: Assigning the negative index instead of marking the value

Initially, I tried:

```cpp
nums[abs(nums[i])-1] = 0-abs(nums[i]-1);
```

**Problem:** This assigns a negative index-related value instead of marking the existing element as negative.

**Correction:**

```cpp
nums[index] = -abs(nums[index]);
```

### Mistake 3: Repeated negation

Initially, I wrote:

```cpp
nums[index] = -nums[index];
```

**Problem:** If the same number appears twice, the element gets negated twice and becomes positive again.

Example:

```cpp
nums = [1,1]
```

First occurrence: `1` becomes `-1`.

Second occurrence: `-1` becomes `1`.

**Correction:**

```cpp
nums[index] = -abs(nums[index]);
```

This keeps the element negative even when the number appears multiple times.

### Mistake 4: Pushing the wrong index

Initially, I considered:

```cpp
ans.push_back(i);
```

**Problem:** The index and the actual number are different because array indexing starts at zero.

**Correction:**

```cpp
ans.push_back(i+1);
```

## Edge Cases to Remember

| Input | Expected Output | Explanation |
|---|---|---|
| `[1,1]` | `[2]` | Number 2 is missing |
| `[1,2,3,4]` | `[]` | No numbers are missing |
| `[2,2,2,2]` | `[1,3,4]` | Only number 2 is present |
| `[4,3,2,1]` | `[]` | Every number is present |

## Key Learning

- **Index Mapping:** Convert a number into its corresponding array index using `number - 1`.
- **Index Marking:** Use the original array to mark whether an element exists.
- **`abs()`:** Helps retrieve the original positive number even after modifying the array.
- **Negative Marking:** Negative values represent numbers that are present.
- **Repeated Elements:** Use `-abs()` to avoid reversing an existing negative mark.
- **Index vs Number:** Remember to use `i + 1` when converting an array index back into its corresponding number.

## Complexity Analysis

| Complexity | Value | Explanation |
|---|---|---|
| Time | O(n) | Two traversals of the array. |
| Auxiliary Space | O(1) | No additional data structure is used. |
| Output Space | O(k) | Stores the k missing numbers. |

**Note:** The solution modifies the original input array. The O(1) auxiliary space complexity excludes the output vector.

## Interview Notes

1. If the problem asks for missing numbers in the range `[1, n]`, check whether index marking can be used.
2. If the array contains values in a predictable range, consider using those values as indices.
3. Always be careful when modifying an array while traversing it.
4. When using negative marking, handle already-negative values using `abs()`.
5. This technique avoids using an additional `set`, `unordered_set`, or frequency array.

**Important Pattern to Remember:**

Number → Corresponding Index → Mark Negative → Find Positive Values → Return Missing Numbers.

This is an example of an in-place array marking technique.
