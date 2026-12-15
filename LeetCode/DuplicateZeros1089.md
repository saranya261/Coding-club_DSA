# Duplicate Zeros

**Date:** 15-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 27 | Duplicate Zeros | #1089 | Easy | Array / Two Pointers / In-place Modification |

## Problem

Duplicate every occurrence of zero in the array, shifting remaining elements to the right. Maintain the original array length and modify it in-place.

## 1. Triggering Points (Recognize the Pattern)

- Fixed-length array: elements beyond the original size must be discarded.
- Duplicating elements causes shifting.
- In-place modification means avoiding an extra vector.
- Forward traversal can overwrite elements that are not processed yet.

**Key observation:**

When elements need to shift right, think about traversing backwards to avoid overwriting unprocessed elements.

## 2. Brute Force Approach

- Create a temporary vector.
- Traverse the original array.
- If the element is zero, push it twice.
- Otherwise, push it once.
- Copy only the first `n` elements back into the original array.

**Complexity:**
- Time: O(n)
- Space: O(n)

## 3. Optimal Approach – Two Pointers (Backward Traversal)

**Core idea:**

Instead of actually expanding the array, imagine how the array would look after duplicating all zeros.

Example:

```text
Original:
[1, 0, 2, 3, 0, 4, 5, 0]

Imaginary expanded array:
[1, 0, 0, 2, 3, 0, 0, 4, 5, 0, 0]

Required output:
[1, 0, 0, 2, 3, 0, 0, 4]
```

We cannot store the expanded array because we need O(1) extra space.

**Step 1: Count zeros**

```cpp
int zeros = count(arr.begin(), arr.end(), 0);
```

Each zero adds exactly one extra element.

**Step 2: Initialize two pointers**

```cpp
int i = arr.size() - 1;
int j = arr.size() - 1 + zeros;
```

- `i` → points to the original element we are reading.
- `j` → points to the position where the element should go in the imaginary expanded array.

**Important:** `j` can initially be outside the actual array.

**Step 3: Traverse backwards**

For every element:

- If non-zero:
  - Copy `arr[i]` to `arr[j]`, only if `j` is within bounds.
  - Decrement `j` once.

- If zero:
  - Write zero at `j`, if valid.
  - Decrement `j`.
  - Write another zero at `j`, if valid.
  - Decrement `j` again.

- Always decrement `i` once.

**Why backwards?**

Because writing from the end prevents us from overwriting original elements that we haven't processed yet.

## 4. Dry Run – Understand the Pointer Movement

```text
Original: [1, 0, 2, 3, 0, 4, 5, 0]

zeros = 3
i = 7
j = 10
```

| Original element | i | j before processing | Action |
|---|---:|---:|---|
| 0 | 7 | 10 | Skip both out-of-bounds positions |
| 5 | 6 | 8 | Skip position 8 |
| 4 | 5 | 7 | Write 4 at index 7 |
| 0 | 4 | 6 | Write zeros at indices 6 and 5 |
| 3 | 3 | 4 | Write 3 at index 4 |
| 2 | 2 | 3 | Write 2 at index 3 |
| 0 | 1 | 2 | Write zeros at indices 2 and 1 |
| 1 | 0 | 0 | Write 1 at index 0 |

Final array:

```text
[1, 0, 0, 2, 3, 0, 0, 4]
```

## 5. Code – Optimal Solution

```cpp
class Solution {
public:
    void duplicateZeros(vector<int>& arr) {

        int zeros = count(arr.begin(), arr.end(), 0);

        int j = arr.size() - 1 + zeros;

        for(int i = arr.size()-1; i >= 0; i--) {

            if(arr[i] == 0) {

                if(j < arr.size())
                    arr[j] = 0;
                j--;

                if(j < arr.size())
                    arr[j] = 0;
                j--;

            }
            else {

                if(j < arr.size())
                    arr[j] = arr[i];
                j--;

            }
        }
    }
};
```

## 6. Common Mistakes

1. **Traversing forwards:** Can overwrite original elements before processing them.
2. **Forgetting the fixed size:** The final array must contain exactly `n` elements.
3. **Incorrect pointer movement:** Non-zero moves `j` by 1; zero moves `j` by 2.
4. **Missing boundary checks:** `j` can be greater than the last valid index.
5. **Checking bounds only once for zero:** Both zero writes need individual boundary checks.
6. **Using an extra vector:** Works, but violates the O(1) extra-space goal.

## 7. Complexity Analysis

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n) | Count zeros + one backward traversal |
| Extra Space | O(1) | Only integer variables; no extra array |

## 8. Remember This – The Actual Trick

**Fixed-size array + duplication + shifting right = Think backwards!**

- Count the extra elements needed.
- `i` reads original elements.
- `j` tracks imaginary expanded positions.
- Non-zero → one position.
- Zero → two positions.
- Skip writes outside the original array.

**Pattern to remember:** Backward Two Pointers + In-place Array Modification.

## 9. When Can I Reuse This Idea?

Think of this pattern in problems involving:

- Merging sorted arrays in-place (LeetCode #88).
- Expanding or duplicating elements in a fixed-size array.
- Shifting elements right without using extra space.
- Reading and writing at different positions in the same array.

**One-line revision:**

Don't shift elements one by one. Imagine the expanded array, start from the back, and place each original element at its final position.
