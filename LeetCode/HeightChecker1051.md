# Height Checker

**Date:** 17-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 38 | Height Checker | #1051 | Easy | Array / Sorting |

## 1. Problem in Short

- Arrange students' heights in non-decreasing order.
- Compare the sorted order with the original array.
- Return the number of indices where the values differ.

## 2. Approach – Copy + Sort + Compare

1. Create a copy of the original array using another vector.
2. Sort the copied vector using `sort()`.
3. Compare both arrays index by index.
4. Increment `count` whenever the elements differ.

**Key Idea:** Preserve the original array, sort its copy, and count mismatching positions.

## 3. Code

```cpp
class Solution {
public:
    int heightChecker(vector<int>& heights) {
        int count = 0;
        vector<int> help;
        help = heights;

        sort(help.begin(), help.end());

        for(int i = 0; i < help.size(); i++) {
            if(heights[i] != help[i]) {
                count++;
            }
        }

        return count;
    }
};
```

## 4. Important Notes / Mistakes

- `help = heights` creates a separate copy; original array remains unchanged.
- `sort()` modifies the vector directly; it does not return a sorted vector.
- Use `sort(help.begin(), help.end());`, not `help = sort(...)`.
- Count mismatching indices, NOT swaps.
- Duplicate heights are handled correctly.
- Non-decreasing order allows equal adjacent elements.

## 5. Complexity

| Complexity | Value | Reason |
|---|---|---|
| Time | O(n log n) | Sorting dominates |
| Space | O(n) | Extra copied vector |

## 6. Triggering Points to Remember

- Need to compare an array with its sorted version → Copy + Sort + Compare.
- Need the original order later → Never sort the original array.
- Asked for the number of incorrect positions → Compare index by index.
- Small integer range (like heights 1–100) → Counting Sort is another possible optimization.

**Remember:** Copy → Sort → Compare → Count mismatches.
