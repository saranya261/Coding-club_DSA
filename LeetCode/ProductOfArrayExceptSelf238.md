# Product of Array Except Self

**Date:** 29-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 48 | Product of Array Except Self | #238 | Medium | Array / Prefix Product / Suffix Product |

## 1. Problem

Given an integer array `nums`, return an array `answer` such that:

`answer[i]` = product of all elements of `nums` except `nums[i]`.

**Conditions:**
- Must run in O(n) time.
- Division operation is not allowed.
- Aim for O(1) auxiliary space (excluding the output array).

## 2. Approaches

### Approach 1: Brute Force

For every index:
1. Traverse the entire array.
2. Multiply all elements except the current index.
3. Store the product in the answer array.

**Complexity:**
- Time: O(n²)
- Space: O(1) auxiliary space (excluding output).

**Why not preferred?**
Repeatedly calculating products makes the solution inefficient.

### Approach 2: Left Product and Right Product Arrays

Maintain two separate arrays:

- `left[i]` = product of all elements before index `i`.
- `right[i]` = product of all elements after index `i`.

Finally:

`answer[i] = left[i] * right[i]`

**Example:**

`nums = [2, 3, 4, 5]`

| Index | Left Product | Right Product | Answer |
|---|---:|---:|---:|
| 0 | 1 | 60 | 60 |
| 1 | 2 | 20 | 40 |
| 2 | 6 | 5 | 30 |
| 3 | 24 | 1 | 24 |

**Complexity:**
- Time: O(n)
- Auxiliary Space: O(n) for the two additional arrays.

### Approach 3: Optimized Prefix + Suffix Product (My Solution)

Instead of maintaining two separate arrays, use only the answer array and one variable `product`.

**Pass 1: Calculate Prefix Products**

- Initialize the answer array with zeros.
- Set `ans[0] = 1` because there are no elements to its left.
- Traverse from left to right.
- Maintain the product of all previous elements.
- Store the prefix product at every index.

**Pass 2: Calculate Suffix Products**

- Reset `product = 1`.
- Traverse from right to left.
- Multiply the existing prefix product by the suffix product.
- Update `product` with the current element as you move backwards.

**Dry Run:**

Input: `nums = [2, 3, 4, 5]`

After the first pass:

`ans = [1, 2, 6, 24]`

After the second pass:

`ans = [60, 40, 30, 24]`

Final output: `[60, 40, 30, 24]`

## 3. My Accepted C++ Solution

```cpp
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        vector<int> ans(nums.size(), 0);

        int product = 1;
        ans[0] = 1;

        // First pass: Prefix product
        for(int i = 1; i < nums.size(); i++) {
            product = product * nums[i-1];
            ans[i] = product;
        }

        // Second pass: Suffix product
        product = 1;

        for(int i = nums.size()-2; i >= 0; i--) {
            product = product * nums[i+1];
            ans[i] = ans[i] * product;
        }

        return ans;
    }
};
```

## 4. Complexity Analysis

| Approach | Time Complexity | Auxiliary Space |
|---|---|---|
| Brute Force | O(n²) | O(1) |
| Left + Right Arrays | O(n) | O(n) |
| Optimized Prefix + Suffix | O(n) | O(1) |

**My solution:**
- Time Complexity: O(n) – Two traversals of the array.
- Auxiliary Space: O(1) – Only one extra variable is maintained.
- Output Space: O(n) – The answer vector.

Note: The output array is not counted as auxiliary space.

## 5. Important Concepts and C++ Notes

### 1. Vector Initialization

```cpp
vector<int> ans(nums.size(), 0);
```

Creates a vector of the same size as `nums`, with every element initialized to zero.

### 2. Prefix Product

Prefix product at index `i` means multiplying all elements before the current index.

For example:

`nums = [2, 3, 4, 5]`

Prefix products:

`[1, 2, 6, 24]`

### 3. Suffix Product

Suffix product at index `i` means multiplying all elements after the current index.

Suffix products:

`[60, 20, 5, 1]`

### 4. Why initialize with 1?

```cpp
ans[0] = 1;
```

There are no elements to the left of the first index. The empty product is considered 1.

Similarly, the suffix product starts with 1 because there are no elements to the right of the last index.

### 5. Why reset product?

```cpp
product = 1;
```

The first traversal calculates prefix products. Before starting the second traversal, we must reset the variable to calculate suffix products independently.

### 6. Why start the second loop from n-2?

```cpp
for(int i = nums.size()-2; i >= 0; i--)
```

The last index has no elements to its right, so its suffix product is already 1. We only need to update the remaining indices.

## 6. Important Edge Cases

| Input | Expected Output |
|---|---|
| `[1,2,3,4]` | `[24,12,8,6]` |
| `[2,3,4,5]` | `[60,40,30,24]` |
| `[-1,1,0,-3,3]` | `[0,0,9,0,0]` |
| `[0,0]` | `[0,0]` |
| `[5]` | `[1]` |

**Zero handling:**
- No zeroes: Normal prefix and suffix multiplication works.
- One zero: Only the position containing zero gets the product of all non-zero elements.
- Two or more zeroes: Every answer becomes zero.

No separate zero-handling logic is required in this approach.

## 7. Mistakes to Avoid / Important Triggers

1. Do not use division because the problem explicitly prohibits it.
2. Do not calculate the complete product repeatedly for every index.
3. Do not forget to reset `product = 1` before the suffix traversal.
4. Do not include the current element in its own prefix or suffix product.
5. Remember that the first prefix and last suffix products are both 1.
6. Be careful with reverse traversal and loop boundaries.
7. Avoid creating two extra arrays when the output array itself can store prefix products.

## 8. Interview Takeaways

- Prefix and suffix products can solve problems involving all elements except the current element.
- The output array can be reused to store intermediate calculations.
- Two traversals can achieve O(n) time.
- Reducing auxiliary space does not always require reducing the number of traversals.
- Empty product is considered 1.

**Key Pattern to Remember:**

Prefix product + Suffix product = Product of all elements except the current element.

**Final Approach:** Optimized Prefix + Suffix Product

**Time:** O(n)  
**Auxiliary Space:** O(1)
