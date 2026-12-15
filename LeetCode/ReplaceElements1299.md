# Replace Elements with Greatest Element on Right Side

**Date:** 15-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 28 | Replace Elements with Greatest Element on Right Side | #1299 | Easy | Array / In-place Tricks / Reverse Traversal |

## 1. Core Idea

For every element, replace it with the maximum element present to its right.

Instead of checking all elements on the right repeatedly, maintain a variable `maxi` that stores the **greatest element seen so far while moving from right to left**.

## 2. Approach – Reverse Traversal

1. Store the last element in `maxi` because it will be needed when processing the previous element.
2. Replace the last element with `-1`.
3. Traverse from the second-last index towards index `0`.
4. Store the original element in `temp`.
5. Replace the current element with `maxi`.
6. Update `maxi = max(maxi, temp)`.

**Important:** Replace first, then update the maximum.

## 3. Example / Dry Run

Input: `[17, 18, 5, 4, 6, 1]`

| Current | maxi before | Replaced with | maxi after |
|---:|---:|---:|---:|
| 1 | — | -1 | 1 |
| 6 | 1 | 1 | 6 |
| 4 | 6 | 6 | 6 |
| 5 | 6 | 6 | 6 |
| 18 | 6 | 6 | 18 |
| 17 | 18 | 18 | 18 |

Output: `[18, 6, 6, 6, 1, -1]`

## 4. Code

```cpp
class Solution {
public:
    vector<int> replaceElements(vector<int>& arr) {
        int maxi = arr[arr.size()-1];
        arr[arr.size()-1] = -1;

        int temp;

        for(int i = arr.size()-2; i >= 0; i--) {
            temp = arr[i];
            arr[i] = maxi;

            if(temp > maxi) {
                maxi = temp;
            }
        }

        return arr;
    }
};
```

## 5. Tricks / Triggering Points

- **Greatest element on the right?** Think reverse traversal.
- **Need maximum of all elements seen so far?** Maintain a running maximum.
- **In-place modification?** Save the original value before overwriting it.
- Moving right to left means all elements on the right have already been processed.

**Golden rule:** Store → Replace → Update maximum.

## 6. Common Mistakes

1. **Traversing left to right:** The elements on the right have not been processed yet.
2. **Updating `maxi` before replacement:** You might accidentally use the current element instead of the greatest element strictly to its right.
3. **Not storing the original value:** Once `arr[i]` is overwritten, its original value is lost.
4. **Forgetting the last element:** It must always be replaced with `-1`.
5. **Using `>=` instead of `>`:** Not necessary; equal values do not change the maximum.

## 7. Complexity Analysis

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n) | Only one reverse traversal |
| Space | O(1) | In-place modification; only a few variables |

## 8. Pattern to Remember

**Array → Reverse Traversal → Running Maximum → In-place Modification**

Whenever a problem asks for the maximum or minimum element on the right side, consider traversing backwards while maintaining a running value.
