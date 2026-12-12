**Date:** 12-12-2026

## Problem Solved

| No. | Problem | LeetCode | Difficulty | Topic |
| --- | ------- | -------- | ---------- | ----- |
| 13 | Longest Consecutive Sequence | #128 | Medium | Array / Hash Set |

---

## Problem 13: Longest Consecutive Sequence

**LeetCode:** #128  
**Difficulty:** Medium  
**Topic:** Array, Hash Set, `unordered_set`

### Approach

- Create an `unordered_set` and insert all elements from the input array.
  - This removes duplicates automatically.
  - It allows average O(1) element lookup.
- Traverse the set using a range-based for loop.
  - This ensures that every unique element is visited only once.
- For every element, check whether its previous consecutive number (`num - 1`) exists in the set.
  - If it exists, skip the current element because it is not the beginning of a sequence.
  - If it does not exist, the current element is the starting point of a new sequence.
- Initialize `count = 1` for every new starting point.
- Use a `while` loop to check whether the next consecutive number exists.
  - If it exists, increment the count and continue checking.
  - Stop when the next consecutive number is not found.
- Update `maxcount` whenever a longer sequence is found.
- Return `maxcount`.

### Solution

```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> s;

        int it;
        int count = 0;
        int maxcount = 0;
        int start;

        for(int i = 0; i < nums.size(); i++) {
            s.insert(nums[i]);
        }

        for(int num : s) {
            if(s.find(num - 1) == s.end()) {
                start = num;
                count = 1;
                it = 1;

                while(s.find(start + it) != s.end()) {
                    count++;
                    it++;
                }

                if(count > maxcount)
                    maxcount = count;
            }
        }

        return maxcount;
    }
};
```

### Key Learning

**1. Hash Set – Fast Element Lookup**

- `unordered_set` stores only unique elements.
- Insertion takes O(1) average time.
- `s.find(element)` checks whether an element exists.
- `s.end()` represents the position after the last element.
- If `s.find(element) == s.end()`, the element does not exist.
- Unlike `set`, `unordered_set` does not maintain elements in sorted order.

**2. Identifying the Starting Point**

The most important observation in this problem is that a number is the beginning of a consecutive sequence only when its previous number does not exist.

For example:

`[1, 2, 3, 4, 100, 200]`

- 1 is a starting point because 0 does not exist.
- 2 is not a starting point because 1 exists.
- 3 is not a starting point because 2 exists.
- 4 is not a starting point because 3 exists.
- 100 and 200 are also starting points.

This prevents repeatedly counting the same consecutive sequence.

**3. Range-Based For Loop**

- `for(int num : s)` traverses every unique element in the set.
- An `unordered_set` does not support index-based access like a vector.
- Using the set for traversal also avoids repeatedly processing duplicate starting points from the original array.

**4. Counting Consecutive Elements**

- Initialize a separate `count = 1` whenever a new starting point is found.
- Use a `while` loop to check consecutive numbers.
- Maintain `maxcount` to store the longest sequence found so far.
- Reset `count` for every new sequence, but never reset `maxcount`.

### Common Mistakes and Corrections

**1. Checking the next element instead of the previous element**

- Initially, I checked whether `num + 1` existed to identify a starting point.
- This was incorrect because a number can be a starting point even when its next consecutive number does not exist.
- Correction: Check whether `num - 1` does not exist.

**2. Counting sequences using a separate `for` loop**

- Initially, I used another `for` loop with `start + i` to count consecutive numbers.
- Although `break` stops the loop when an element is missing, a `while` loop expresses the consecutive-search logic more naturally.
- Correction: Use a `while` loop that continues until the next number is not found.

**3. Not resetting the count**

- Initially, the previous sequence's count was reused when another element was not a starting point.
- Correction: Initialize `count = 1` for every valid starting point.

**4. Repeatedly processing duplicate starting points**

- Initially, I traversed the original array.
- If the array contained many duplicates, the same starting point could be processed repeatedly, causing unnecessary work and Time Limit Exceeded.
- Correction: Traverse the `unordered_set` instead, because it stores only unique elements.

**5. Trying to access unordered_set using indexing**

- Initially, I tried using `s[i]`.
- An `unordered_set` does not support index-based access.
- Correction: Use a range-based for loop: `for(int num : s)`.

**6. Confusing nested loops with O(n²)**

- Having a loop inside another loop does not automatically make the algorithm O(n²).
- Each consecutive sequence is counted only from its starting point.
- Across all starting points, each unique element is counted at most once by the inner loop.

### Complexity Analysis

Let `n` be the number of elements in the input array.

- **Time Complexity:** O(n) average case.
  - Inserting all elements into the unordered set takes O(n) average time.
  - Traversing the set takes O(n).
  - All inner `while` loops combined take O(n) average time because each unique element belongs to only one consecutive sequence and is counted only once.
- **Space Complexity:** O(n) – The unordered set stores up to n unique elements. The remaining variables require O(1) auxiliary space.

### Important Notes

- Sorting is not required to find consecutive numbers.
- `unordered_set` is preferred over `set` because it provides average O(1) lookup instead of O(log n).
- A number is a starting point only when its previous consecutive number is absent.
- Always reset the current sequence count for every new starting point.
- Use `maxcount` to maintain the longest sequence.
- An empty input array returns 0 because `maxcount` is initialized to 0.
- The solution achieves O(n) average time complexity.
