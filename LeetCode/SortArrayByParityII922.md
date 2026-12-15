# Sort Array By Parity II

**Date:** 15-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 30 | Sort Array By Parity II | #922 | Easy | Array / Two Pointers |

## Code 

```cpp
class Solution {
public:
    vector<int> sortArrayByParityII(vector<int>& nums) {
        int j = 1;
        int i = 0;

        while (i < nums.size() && j < nums.size()) {
            if (nums[j] % 2 == 0 && nums[i] % 2 == 0) {
                i += 2;
            }
            else if (nums[j] % 2 != 0 && nums[i] % 2 != 0) {
                j += 2;
            }
            else if (nums[j] % 2 != 0 && nums[i] % 2 == 0) {
                i += 2;
                j += 2;
            }
            else {
                swap(nums[j], nums[i]);
                j += 2;
                i += 2;
            }
        }
        return nums;
    }
};
```

## Approach – Two Pointers (Step Size = 2)

- `i = 0` → visits even indices (0, 2, 4, 6...).
- `j = 1` → visits odd indices (1, 3, 5, 7...).

| Condition | Action |
|---|---|
| Both values are even | Move `i` by 2 |
| Both values are odd | Move `j` by 2 |
| Both positions are correct | Move both by 2 |
| Both positions are incorrect | Swap and move both by 2 |

**Key idea:** Skip correctly placed elements. Swap only when both positions are incorrect.

## Dry Run

Input: `[4, 2, 5, 7]`

| Step | i | j | nums[i] | nums[j] | Action |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 1 | 4 (Even) | 2 (Even) | Move i by 2 |
| 2 | 2 | 1 | 5 (Odd) | 2 (Even) | Swap |
| 3 | 4 | 3 | - | 7 (Odd) | Stop |

Output: `[4, 5, 2, 7]`

## My Mistakes / Things to Remember

1. Use `i < nums.size()` and `j < nums.size()` for boundary checking.
2. If both values are even, only move `i`.
3. If both values are odd, only move `j`.
4. Don't forget to increment pointers by 2, not 1.
5. Swap only when an odd number is at an even index and an even number is at an odd index.

## Triggering Points

- Even numbers must occupy even indices.
- Odd numbers must occupy odd indices.
- Two separate index sequences need to be traversed.
- Misplaced elements can be corrected using swapping.

**Mental trigger:**

"Even index → Even number. Odd index → Odd number."

Use two pointers:
- `i` → even positions.
- `j` → odd positions.
- Swap when both are misplaced.

## Pattern

**Two Pointers + In-place Swapping + Step Size 2**

## Complexity

- Time: O(n)
- Space: O(1)

## Final Takeaway

Instead of checking every index sequentially, use two pointers to independently visit even and odd positions. Skip correct positions and swap incorrect pairs.
