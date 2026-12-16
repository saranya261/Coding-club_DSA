# Check if Array Is Sorted and Rotated

**Date:** 16-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
| ----- | ------------ | -------- | ---------- | ----- |
| 36 | Check if Array Is Sorted and Rotated | #1752 | Easy | Array / Traversal / Checking Array Properties |

## 1. Problem in Short

Check whether an array was originally sorted in non-decreasing order and then rotated any number of positions (including zero).

- Duplicates are allowed.
- Array can be unrotated.
- Return `true` if valid, otherwise `false`.

## 2. My Approach – Count Decrements (Circular)

1. Traverse the array and compare adjacent elements.
2. Whenever `nums[i] > nums[i+1]`, count a decrement.
3. Separately compare the last element with the first element (circular comparison).
4. If the total number of decrements exceeds 1, return `false`.
5. Otherwise, return `true`.

**Key idea:** A sorted and rotated array can have **at most one decrement** during circular traversal, including the last-to-first comparison.

Example: `[3, 4, 5, 1, 2]`

Only one decrement: `5 → 1`.

## 3. Code

```cpp
class Solution {
public:
    bool check(vector<int>& nums) {
        int decrement=0;

        for(int i=0;i<nums.size()-1;i++){
            if(nums[i]>nums[i+1]){
                decrement++;
            }
        }

        if(nums[nums.size()-1]>nums[0])
            decrement++;

        if(decrement>1)return false;
        else return true;
    }
};
```

## 4. Important Things to Remember

- `nums[i] > nums[i+1]` → Decrement.
- Count **at most one** decrement, not exactly one.
- Always include the last-to-first comparison.
- Use `>` and not `>=` because duplicates are allowed.
- Already sorted arrays are valid.
- No rotation is also allowed.

## 5. Possible Mistakes

| Mistake | Why it fails |
|---|---|
| Ignoring last-to-first comparison | Misses the circular order break. |
| Counting only exactly one decrement | Already sorted arrays with all equal elements can have zero. |
| Using `>=` | Duplicates are allowed. |
| Allowing more than one decrement | Cannot form a valid sorted rotated array. |
| Forgetting circular comparison | May incorrectly accept invalid arrays. |

**Important edge cases:**

- `[3, 4, 5, 1, 2]` → true (one decrement)
- `[1, 2, 3, 4]` → true (no rotation)
- `[1, 1, 1]` → true (zero decrements)
- `[2, 1, 3, 4]` → false (two decrements)
- `[1, 2, 1]` → true (one decrement)
- `[1]` → true (single element)

## 6. Complexity Analysis

| Operation | Time |
|---|---|
| Adjacent element traversal | O(n) |
| Last-to-first comparison | O(1) |
| Total | **O(n)** |
| Extra Space | **O(1)** |

## 7. Pattern / Triggering Points

**Recognize this pattern when:**

- An array is sorted and rotated.
- You need to validate circular ordering.
- The question allows duplicates.
- There should be at most one order break.

**Remember:** Circular Traversal → Count Decrements → Check `count <= 1`.

## 8. Key Learning

Circular comparison is useful when the last and first elements must also be considered adjacent.

A sorted rotated array has at most one point where the current element is greater than the next element.

## 9. Short Revision Notes

- **Trigger:** Sorted + Rotated → Count Decrements.
- **Condition:** `nums[i] > nums[(i+1)%n]`.
- **Valid:** Decrement count `<= 1`.
- **Duplicates:** Use strict `>`.
- **Pattern:** Circular Traversal + Counting.
- **Complexity:** O(n) time, O(1) space.
