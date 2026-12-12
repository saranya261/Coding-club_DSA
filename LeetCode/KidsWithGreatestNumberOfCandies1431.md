# Kids With the Greatest Number of Candies

**Date:** 12-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 19 | Kids With the Greatest Number of Candies | #1431 | Easy | Array / Basics |

## Problem

There are `n` kids with candies. You are given an integer array `candies`, where `candies[i]` represents the number of candies the `ith` kid has, and an integer `extraCandies`.

Return a Boolean array `result` of length `n`, where `result[i]` is `true` if, after giving all the `extraCandies` to the `ith` kid, they will have the greatest number of candies among all kids, or `false` otherwise.

**LeetCode:** [1431. Kids With the Greatest Number of Candies](https://leetcode.com/problems/kids-with-the-greatest-number-of-candies/)

## Approach

1. Find the maximum number of candies currently held by any kid using `max_element()`.
2. Create an empty `vector<bool>` to store the results.
3. Traverse the `candies` vector.
4. For each kid, add `extraCandies` to their current candies.
5. Check whether the resulting number is greater than or equal to the original maximum.
6. If the condition is true, push `true`; otherwise, push `false`.
7. Return the Boolean vector.

## Code

```cpp
class Solution {
public:
    vector<bool> kidsWithCandies(vector<int>& candies, int extraCandies) {
        vector<bool> ans;

        int high = *max_element(candies.begin(), candies.end());

        for(int i = 0; i < candies.size(); i++) {
            if(candies[i] + extraCandies >= high)
                ans.push_back(true);
            else
                ans.push_back(false);
        }

        return ans;
    }
};
```

## Dry Run

**Input:**
```cpp
candies = {2, 3, 5, 1, 3};
extraCandies = 3;
```

First, find the maximum:

```cpp
high = 5;
```

Now check each kid:

| i | candies[i] | candies[i] + extraCandies | Condition | ans |
|---|---:|---:|---|---|
| 0 | 2 | 5 | 5 >= 5 | true |
| 1 | 3 | 6 | 6 >= 5 | true |
| 2 | 5 | 8 | 8 >= 5 | true |
| 3 | 1 | 4 | 4 >= 5 | false |
| 4 | 3 | 6 | 6 >= 5 | true |

**Output:**
```cpp
[true, true, true, false, true]
```

## Important Concepts & Notes

### 1. Finding the maximum element

```cpp
int high = *max_element(candies.begin(), candies.end());
```

- `max_element()` belongs to the `<algorithm>` header.
- It returns an iterator pointing to the maximum element.
- Use `*` to dereference the iterator and get the actual value.
- Time complexity: O(n).

### 2. Working with vector<bool>

```cpp
vector<bool> ans;
ans.push_back(true);
ans.push_back(false);
```

- `vector<bool>` stores Boolean values.
- `push_back()` can add either `true` or `false`.
- It is useful when the output requires a Boolean result for every element.

### 3. Understanding the condition

```cpp
candies[i] + extraCandies >= high
```

Use `>=` because a kid does not need to have strictly more candies. Having the same maximum number is also sufficient.

### 4. Why calculate the maximum only once?

The original maximum is calculated before the loop because every kid is checked independently.

We are not actually distributing candies among all kids. We are checking what would happen if each kid individually received all the extra candies.

## Common Mistakes to Avoid

1. **Using `>` instead of `>=`:** A kid who reaches exactly the current maximum should also return `true`.

2. **Updating the maximum inside the loop:** The comparison should be against the original maximum, not a changing maximum.

3. **Giving extra candies to every kid simultaneously:** Each kid is considered independently and receives all the extra candies for their individual check.

4. **Forgetting the `<algorithm>` header:** `max_element()` requires this header.

5. **Returning a single Boolean instead of a vector:** The problem requires one Boolean result for each kid, so use `vector<bool>`.

## Complexity Analysis

Let `n` be the number of kids.

| Operation | Time Complexity |
|---|---|
| Finding maximum using `max_element()` | O(n) |
| Traversing the vector | O(n) |
| Total | O(n) |

- **Time Complexity:** O(n)
- **Auxiliary Space Complexity:** O(1), excluding the output vector.
- **Output Space Complexity:** O(n), for storing the Boolean results.

## Key Takeaways

- Practised finding the maximum element using `max_element()`.
- Practised creating and returning a `vector<bool>`.
- Used `push_back()` to dynamically add Boolean values.
- Understood how to compare each element against a fixed maximum.
- Learned why `>=` is important when checking for the greatest value.

**Pattern to remember:** Find the maximum once, then traverse the array and check each element independently.
