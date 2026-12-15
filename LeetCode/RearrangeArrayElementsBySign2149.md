# Rearrange Array Elements by Sign

**Date:** 15-12-2026

| S.No. | Problem Name                     | LeetCode | Difficulty | Topic                              |
| ----- | -------------------------------- | -------- | ---------- | ---------------------------------- |
| 31    | Rearrange Array Elements by Sign | #2149    | Medium     | Array / Two Pointers / Extra Space |

## 1. Problem in Short

Rearrange an array such that:

- Positive numbers occupy even indices (0, 2, 4...).
- Negative numbers occupy odd indices (1, 3, 5...).
- Relative order of positive numbers is preserved.
- Relative order of negative numbers is preserved.
- Array starts with a positive number.

## 2. My Approach – Two Position Pointers

**Idea:** Instead of swapping elements, directly place each number at its correct position in a separate answer vector.

- `j = 0` → Tracks even indices for positive numbers.
- `k = 1` → Tracks odd indices for negative numbers.
- Traverse the original array only once.
- Place each element at its corresponding position.
- Increment the respective pointer by 2.

### My Code

```cpp
class Solution {
public:
    vector<int> rearrangeArray(vector<int>& nums) {
        vector<int> ans(nums.size());

        int j = 0;
        int k = 1;

        for(int i = 0; i < nums.size(); i++) {
            if(nums[i] > 0) {
                ans[j] = nums[i];
                j += 2;
            }
            else {
                ans[k] = nums[i];
                k += 2;
            }
        }

        return ans;
    }
};
```

## 3. Dry Run

**Input:**

```cpp
nums = [3, 1, -2, -5, 2, -4]
```

Initially:

```cpp
j = 0, k = 1
ans = [_, _, _, _, _, _]
```

| nums[i] | Condition | Position | Updated ans |
| ------- | --------- | -------- | ---------------- |
| 3       | Positive  | 0        | [3, _, _, _, _, _] |
| 1       | Positive  | 2        | [3, _, 1, _, _, _] |
| -2      | Negative  | 1        | [3, -2, 1, _, _, _] |
| -5      | Negative  | 3        | [3, -2, 1, -5, _, _] |
| 2       | Positive  | 4        | [3, -2, 1, -5, 2, _] |
| -4      | Negative  | 5        | [3, -2, 1, -5, 2, -4] |

**Final Answer:**

```cpp
[3, -2, 1, -5, 2, -4]
```

## 4. Mistakes I Made

### Mistake 1: Using swaps to rearrange

Initially, I tried using two pointers:

```cpp
int i = 0;
int j = 1;
```

I checked the signs and swapped elements whenever necessary.

**Problem:** Swapping can disturb the relative order of positive or negative elements.

The problem requires stable rearrangement.

**Learning:** Correct signs at every index are not enough. Relative order must also be preserved.

### Mistake 2: Accessing an empty vector

My first attempt at the answer-vector approach:

```cpp
vector<int> ans;

ans[j] = nums[i];
```

**Problem:** An empty vector has size 0. Its elements cannot be accessed using indices.

**Correction:**

```cpp
vector<int> ans(nums.size());
```

Now all required positions exist and can be filled directly.

**Remember:**

| Syntax | Meaning |
| --------------------- | ----------------------------- |
| `vector<int> ans;` | Empty vector, size = 0 |
| `vector<int> ans(n);` | Creates n elements |
| `ans[i] = x;` | Modifies an existing position |
| `ans.push_back(x);` | Adds an element at the end |

## 5. Possible Approaches

| Approach | Time | Extra Space | Stable? |
| ----------------------------------------- | ----- | ----------- | -------------- |
| Two pointers + arbitrary swaps | O(n) | O(1) | Not guaranteed |
| In-place shifting | O(n²) | O(1) | Yes |
| Separate positive/negative vectors | O(n) | O(n) | Yes |
| One answer vector + two position pointers | O(n) | O(n) | Yes |

**Chosen approach:** One answer vector with two position pointers.

It is simple, efficient and preserves the original order.

## 6. Pattern Recognition / Triggering Points

When a problem says:

- Elements must occupy specific indices.
- Even positions should contain one category.
- Odd positions should contain another category.
- Relative order must be preserved.
- Equal numbers of two categories are guaranteed.

Think:

**One traversal + Separate position pointers + Answer vector**

### General Template

```cpp
vector<int> ans(n);

int pos1 = 0;
int pos2 = 1;

for(int i = 0; i < n; i++) {
    if(condition) {
        ans[pos1] = nums[i];
        pos1 += 2;
    }
    else {
        ans[pos2] = nums[i];
        pos2 += 2;
    }
}
```

## 7. Short Revision Notes

- Even indices → Positive.
- Odd indices → Negative.
- `j = 0`, `k = 1`.
- Increment both pointers by 2.
- Traverse original array from left to right.
- Separate output vector preserves relative order.
- Initialize vector size before using index assignment.
- Don't blindly use swaps when stable ordering is required.

## 8. Complexity Analysis

- **Time Complexity:** O(n) – Single traversal.
- **Auxiliary Space:** O(n) – Answer vector.

## 9. Key Learning

**When elements need to be rearranged into fixed positions while preserving their original relative order, directly place them into a separate answer array using position pointers.**

Don't force an in-place solution when it makes the algorithm unnecessarily complicated or slower.

---

**One-line memory trick:**

Fixed alternating positions + Relative order preserved → `Answer Vector + Two Pointers jumping by 2`.
