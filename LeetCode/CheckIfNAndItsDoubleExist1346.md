# Check If N and Its Double Exist

**Date:** 17-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
| ----- | ------------ | -------- | ---------- | ----- |
| 37 | Check If N and Its Double Exist | #1346 | Easy | Array / Hash Set |

## 1. Problem in Short

Check whether two different indices exist such that:

`arr[i] == 2 * arr[j]`

- One element must be double another.
- Indices must be different.
- Return `true` if a valid pair exists.

## 2. My Approach – Hash Set

1. Traverse the array.
2. Check whether `arr[i] * 2` already exists in the set.
3. If the current element is even, check whether `arr[i] / 2` exists.
4. If either exists, return `true`.
5. Otherwise, insert the current element into the set.
6. If no pair is found, return `false`.

**Key idea:** Store previously visited elements in an `unordered_set` and check for the double or half of the current element.

## 3. Code

```cpp
class Solution {
public:
    bool checkIfExist(vector<int>& arr) {

        unordered_set<int> st;

        for(int i = 0; i < arr.size(); i++) {

            if(st.find(arr[i] * 2) != st.end())
                return true;

            if(arr[i] % 2 == 0 && st.find(arr[i] / 2) != st.end())
                return true;

            st.insert(arr[i]);
        }

        return false;
    }
};
```

## 4. Important Things to Remember

- `unordered_set` stores only unique elements.
- `st.find(x) != st.end()` → Element exists.
- Check both double and half.
- Check `arr[i] % 2 == 0` before checking half.
- Insert only after checking to ensure different indices.
- Handles positive, negative and zero values.

## 5. Possible Mistakes

| Mistake | Why it fails |
|---|---|
| Checking only double | May miss a previously visited half. |
| Checking half without even condition | Integer division can give incorrect results for odd numbers. |
| Inserting before checking | A zero can match itself, violating `i != j`. |
| Using `>=` or incorrect comparisons | The required condition is exact equality. |
| Ignoring negative numbers | Negative values can also form valid double pairs. |

**Important edge cases:**

- `[10, 2, 5, 3]` → true (5 and 10)
- `[3, 1, 7, 11]` → false (no valid pair)
- `[0, 0]` → true (two different zero indices)
- `[0, 1]` → false
- `[-10, -5]` → true (-5 and -10)
- `[5, 2]` → false (5 / 2 is not an integer match)

## 6. Complexity Analysis

| Operation | Time |
|---|---|
| Array traversal | O(n) |
| Hash set search | O(1) average |
| Hash set insertion | O(1) average |
| Total | **O(n) average** |
| Extra Space | **O(n)** |

**Optimal approach:** Hash Set – O(n) average time.

## 7. Pattern / Triggering Points

**Recognize this pattern when:**

- You need to check whether a related element exists.
- The condition involves double or half.
- You need fast element lookup.
- You need to avoid comparing every pair.

**Remember:** Hash Set → Check Double + Check Even Half → Insert Current Element.

## 8. Key Learning

- Hashing avoids repeated searching through the array.
- `unordered_set` is useful when only element existence matters.
- Checking before insertion prevents matching the same index.
- Integer division removes the decimal part, so check evenness before finding the half.

## 9. Short Revision Notes

- **Trigger:** Find a number and its double → Hash Set.
- **Double:** `st.find(arr[i] * 2)`
- **Half:** `arr[i] % 2 == 0 && st.find(arr[i] / 2) != st.end()`
- **Insert:** Only after both checks.
- **Special case:** `[0, 0]` → true.
- **Pattern:** Hashing + Complement Checking.
- **Optimal complexity:** O(n) average time, O(n) space.
