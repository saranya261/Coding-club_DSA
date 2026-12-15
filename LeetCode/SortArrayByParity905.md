# Sort Array By Parity

**Date:** 15-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 29 | Sort Array By Parity | #905 | Easy | Array / In-place Tricks / Two Pointers |

## 1. Core Idea

Move all even numbers to the beginning and all odd numbers to the end.

**Important:** Relative order does not matter. We can freely swap misplaced elements.

Instead of creating another array, use two pointers from opposite ends.

- `i` → Starts from the left.
- `j` → Starts from the right.

Our goal:
- Left side should contain even numbers.
- Right side should contain odd numbers.

## 2. Approach – Two Pointers (Opposite Directions)

1. Initialize `i = 0` and `j = n-1`.
2. Check the elements at both pointers.
3. Handle four possible cases:

| Left (`nums[i]`) | Right (`nums[j]`) | Action |
|---|---|---|
| Even | Even | `i++` (left is already correct) |
| Odd | Odd | `j--` (right is already correct) |
| Odd | Even | Swap both, then `i++`, `j--` |
| Even | Odd | Both are correct, move both pointers |

4. Continue until `i` crosses `j`.

**Key observation:** Only an odd number on the left and an even number on the right need to be swapped.

## 3. Dry Run

Input: `[3, 1, 2, 4]`

| i | j | Left | Right | Action |
|---:|---:|---|---|---|
| 0 | 3 | 3 (Odd) | 4 (Even) | Swap |
| 1 | 2 | 1 (Odd) | 2 (Even) | Swap |

Array after swaps:

`[4, 2, 1, 3]`

Output: `[4, 2, 1, 3]`

Other arrangements are also accepted.

## 4. Code

```cpp
class Solution {
public:
    vector<int> sortArrayByParity(vector<int>& nums) {
        int j = nums.size() - 1;
        int i = 0;

        while(j >= i) {
            if(nums[i] % 2 == 0 && nums[j] % 2 == 0) {
                i++;
            }
            else if(nums[i] % 2 != 0 && nums[j] % 2 != 0) {
                j--;
            }
            else if(nums[i] % 2 != 0 && nums[j] % 2 == 0) {
                swap(nums[i], nums[j]);
                i++;
                j--;
            }
            else {
                i++;
                j--;
            }
        }

        return nums;
    }
};
```

## 5. Tricks / Triggering Points

Recognize these problem statements:

- **Move elements satisfying a condition to the beginning/end** → Think Two Pointers.
- **Group elements based on a property (even/odd, positive/negative)** → Think Partitioning.
- **Can change the relative order?** → Swapping is a good option.
- **Need to modify the same array without extra space?** → Think In-place Modification.

### Most Important Trigger

If the problem says:

"Move all elements of one type to the beginning and the remaining elements to the end."

Think:

**Opposite-direction Two Pointers + In-place Swapping.**

## 6. Common Mistakes

1. **Forgetting to move pointers after swapping:** Both pointers must move because the swapped elements are now in their correct regions.
2. **Moving the wrong pointer:** If the left element is even, move `i`; if the right element is odd, move `j`.
3. **Incorrect loop condition:** Use `while(i <= j)` or `while(j >= i)` to avoid missing the final element.
4. **Assuming order must be preserved:** This problem accepts any valid arrangement. Swapping is allowed.
5. **Using an unnecessary extra array:** In-place swapping achieves O(1) auxiliary space.

## 7. Complexity Analysis

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n) | Each pointer moves towards the other at most n times combined. |
| Space | O(1) | Only two pointers; swaps happen in the original array. |

## 8. Pattern to Remember

**Array → Partitioning → Two Pointers (Opposite Directions) → In-place Swapping**

### Quick Revision

- Even belongs on the left.
- Odd belongs on the right.
- Correctly placed elements → Move pointers.
- Odd on left + Even on right → Swap.
- Stop when pointers cross.

**Remember:** Unlike Move Zeroes, this problem does not preserve the relative order of elements.
