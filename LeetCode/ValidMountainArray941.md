# Valid Mountain Array

**Date:** 16-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 35 | Valid Mountain Array | #941 | Easy | Array / Peak Element / Traversal |

## 1. Problem in Short
Check whether an array:
- Strictly increases before the peak.
- Strictly decreases after the peak.
- Has at least 3 elements.
- Has exactly one peak (not at either end).

## 2. My Approach – Find Peak + Single Loop

1. Find the maximum element's index using `max_element()`.
2. Traverse the array once.
3. Before the peak: count strictly increasing adjacent pairs.
4. After the peak: count strictly decreasing adjacent pairs.
5. Compare counts with the expected number of pairs on each side.
6. If both sides are valid and non-empty, return `true`.

**Key idea:** Maximum element's index divides the array into increasing and decreasing parts.

## 3. Code

```cpp
class Solution {
public:
    bool validMountainArray(vector<int>& arr) {
        if(arr.size()<3) return false;

        int index = max_element(arr.begin(), arr.end()) - arr.begin();

        int increment=0;
        int decrement=0;

        for(int i=0;i<arr.size()-1;i++){
            if(i<index){
                if(arr[i]<arr[i+1]){
                    increment++;
                }
            }
            else{
                if(arr[i]>arr[i+1]){
                    decrement++;
                }
            }
        }

        if(increment!=index || decrement!=arr.size()-index-1 || increment==0 || decrement==0)
            return false;

        return true;
    }
};
```

## 4. Important Things to Remember

- `max_element()` returns an iterator, not the actual element.
- `max_element() - arr.begin()` gives the peak index.
- `arr[i] < arr[i+1]` → Strictly increasing.
- `arr[i] > arr[i+1]` → Strictly decreasing.
- Use strict comparisons: equal adjacent elements are not allowed.
- Peak must be neither the first nor the last element.
- Every adjacent pair must be checked.

## 5. Possible Mistakes

| Mistake | Why it fails |
|---|---|
| `arr.size() < 3` not checked | Mountain needs at least 3 elements. |
| Using `>` instead of `>=` for increasing validation | Equal elements may be accepted. |
| Using `<` instead of `<=` for decreasing validation | Equal elements may be accepted. |
| Peak at index 0 or last index | One side of the mountain is missing. |
| Checking only the maximum value | Doesn't guarantee the remaining elements form a mountain. |
| Ignoring repeated maximum values | Multiple peaks are invalid. |

**Important edge cases:**

- `[2, 1]` → false (less than 3 elements)
- `[3, 5, 5]` → false (equal elements)
- `[1, 2, 3]` → false (no decreasing part)
- `[3, 2, 1]` → false (no increasing part)
- `[1, 3, 2]` → true
- `[0, 3, 2, 1]` → true

## 6. Complexity Analysis

| Operation | Time |
|---|---|
| Find maximum using `max_element()` | O(n) |
| Single traversal | O(n) |
| Total | **O(n)** |
| Extra Space | **O(1)** |

## 7. Pattern / Triggering Points

**Recognize this pattern when:**
- An array must increase and then decrease.
- There is exactly one maximum/peak.
- Both sides must satisfy strict ordering.

**Remember:** Find Peak → Divide into Two Parts → Validate Both Sides.

Alternative pattern: Climb Up → Find Peak → Climb Down.

Both approaches take O(n) time and O(1) extra space.

## 8. Key Learning

Finding the maximum element first can simplify array validation.

A single traversal with separate conditions and counters can validate two different regions without using extra arrays or nested loops.
