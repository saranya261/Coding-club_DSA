# Remove Duplicates from Sorted Array II

**Date:** 14-12-2026

| Problem | LeetCode | Difficulty | Topic |
|---|---|---|---|
| Remove Duplicates from Sorted Array II | #80 | Medium | Array / Two Pointers |

## Triggering Point

**When a sorted array allows each element at most twice:**

Maintain a valid portion of the array using two pointers.

- `i` → Reads/explores elements.
- `k` → Points to the next position where an accepted element should be written.

## Approach: Two Pointers

1. Keep the first two elements (`k = 2`).
2. Start traversing from index `2`.
3. Compare `nums[i]` with `nums[k-2]`.
4. If different, accept the element: `nums[k] = nums[i]` and increment `k`.
5. If equal, skip the element because two occurrences already exist.

## Key Trick

```cpp
if(nums[i] != nums[k-2])
```

**Why `k-2` and not `i-2`?**

`k` represents the accepted portion of the array.

Comparing with `k-2` checks whether the accepted portion already contains two copies of the current element.

## Complexity

- **Time:** O(n)
- **Space:** O(1)

## Important Notes

- No swapping or sorting required.
- `i` moves for every element.
- `k` moves only when an element is accepted.
- When `i == k`, no elements have been skipped yet.
- When `i > k`, rejected elements have left gaps that can be overwritten.

## Remember

**At most 2 occurrences → Compare with `k-2`.**

General pattern: For allowing at most `m` occurrences in a sorted array, compare with `nums[k-m]` (after handling the first `m` elements).
