# Monotonic Array

**Date:** 16-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 34 | Monotonic Array | #896 | Easy | Array / Traversal / Counting |

## 1. Problem in Short

Check whether an array is either:

- **Monotone Increasing:** Every element is less than or equal to the next element.
- **Monotone Decreasing:** Every element is greater than or equal to the next element.

Return `true` if either condition is satisfied; otherwise, return `false`.

Equal adjacent elements are allowed.

**Example:**

```cpp
nums = [1,2,2,3]
Output = true
```

```cpp
nums = [6,5,4,4]
Output = true
```

```cpp
nums = [1,3,2]
Output = false
```

## 2. My Approach – Counting Adjacent Comparisons

**Idea:** Count how many adjacent pairs satisfy increasing and decreasing conditions.

Maintain two counters:

- `icount` → Counts increasing or equal adjacent pairs.
- `dcount` → Counts decreasing or equal adjacent pairs.

**Conditions:**

```cpp
if(nums[i] <= nums[i+1])
    icount++;

if(nums[i] >= nums[i+1])
    dcount++;
```

At the end:

- If `icount == n-1`, the entire array is increasing.
- If `dcount == n-1`, the entire array is decreasing.
- If either condition is true, return `true`.

### My Code

```cpp
class Solution {
public:
    bool isMonotonic(vector<int>& nums) {
        int icount=0;
        int dcount=0;

        for(int i=0;i<nums.size()-1;i++){
            if(nums[i]<=nums[i+1]){
                icount++;
            }

            if(nums[i]>=nums[i+1]){
                dcount++;
            }
        }

        if(icount== nums.size()-1 || dcount== nums.size()-1)
            return true;
        else
            return false;
    }
};
```

## 3. Dry Run

**Input:**

```cpp
nums = [1,2,2,3]
```

| Comparison | icount | dcount |
|---|---:|---:|
| 1, 2 | 1 | 0 |
| 2, 2 | 2 | 1 |
| 2, 3 | 3 | 1 |

Array size = 4

Required count = `n-1 = 3`

- `icount == 3` → True
- `dcount == 3` → False

Final Answer:

```cpp
true
```

## 4. Mistakes / Important Observations

**Observation 1: Why use `<=` and `>=` instead of `<` and `>`?**

Equal elements are allowed in a monotonic array.

Example:

```cpp
[1,2,2,3]
```

This is monotone increasing even though two adjacent elements are equal.

**Observation 2: Why compare with `n-1`?**

An array of size `n` has exactly `n-1` adjacent pairs.

Example:

```cpp
[1,2,3,4]
```

Comparisons:

- 1 with 2
- 2 with 3
- 3 with 4

Total = 3 = `n-1`.

**Observation 3: Why use two separate if statements?**

Both conditions can be true for the same pair when elements are equal.

Example:

```cpp
nums[i] = 5;
nums[i+1] = 5;
```

Both `icount` and `dcount` must increase.

Do not use `else if`.

## 5. Possible Approaches

| Approach | Time | Extra Space |
|---|---|---|
| Check increasing and decreasing separately | O(n) | O(1) |
| Two counters (My Approach) | O(n) | O(1) |
| Two boolean flags (Single Traversal) | O(n) | O(1) |

**Chosen approach:** Two Counters.

My approach is already optimal in time and auxiliary space complexity.

## 6. Pattern Recognition / Triggering Points

When a problem asks:

- Check whether an array is sorted in increasing order OR decreasing order.
- Equal adjacent elements are allowed.
- Verify whether all adjacent pairs satisfy a particular condition.

Think:

**Adjacent Comparison + Counting**

General Template:

```cpp
int icount = 0;
int dcount = 0;

for(int i=0; i<n-1; i++){
    if(nums[i] <= nums[i+1])
        icount++;

    if(nums[i] >= nums[i+1])
        dcount++;
}

return (icount == n-1 || dcount == n-1);
```

## 7. Short Revision Notes

- Monotonic = Entire array is increasing OR decreasing.
- Compare adjacent elements: `nums[i]` and `nums[i+1]`.
- Increasing condition → `nums[i] <= nums[i+1]`.
- Decreasing condition → `nums[i] >= nums[i+1]`.
- Equal elements satisfy both conditions.
- An array of size `n` has `n-1` adjacent pairs.
- If either counter reaches `n-1`, the array is monotonic.
- Use two independent `if` statements, not `else if`.

## 8. Complexity Analysis

**Time Complexity: O(n)**

- Traverse the array once.
- Each adjacent pair is checked in constant time.
- Total comparisons are proportional to `n-1`.

**Auxiliary Space: O(1)**

- Only two integer counters are maintained.
- No additional array or data structure is used.

## 9. Key Learning

To check whether an array is monotonic, compare every adjacent pair instead of checking all possible pairs.

Count how many comparisons satisfy increasing and decreasing conditions.

If either count equals `n-1`, the entire array follows that order.

**One-line memory trick:**

Monotonic Array → Compare Adjacent → Count Increasing & Decreasing → Check n-1.

**Important formula:**

`Total adjacent pairs = n-1`
