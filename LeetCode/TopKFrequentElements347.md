# Top K Frequent Elements

**LeetCode:** [#347 – Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)  
**Date:** 29-12-2026  
**Difficulty:** Medium  
**S.No.:** 46  
**Topic:** Array / Hash Map / Frequency Counting / Sorting

---

## 1. Problem in Short

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

- Find how many times each element occurs.
- Sort elements based on their frequencies.
- Return the elements with the highest `k` frequencies.

## 2. My Approach – Hash Map + Vector of Pairs + Sorting

### Main idea

1. Use an `unordered_map` to count the frequency of each element.
2. Convert the unordered map into a `vector<pair<int,int>>`.
3. In each pair:
   - `first` represents the number (key).
   - `second` represents its frequency (value).
4. Sort the vector based on the second element in descending order.
5. Pick the first `k` elements and store their keys in the answer vector.

### My Accepted Code

```cpp
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        vector<int> ans;
        unordered_map<int,int> mp;

        for(int i = 0; i < nums.size(); i++) {
            mp[nums[i]]++;
        }

        vector<pair<int,int>> v(mp.begin(), mp.end());

        sort(v.begin(), v.end(), [](auto a, auto b) {
            return a.second > b.second;
        });

        for(int i = 0; i < k; i++) {
            ans.push_back(v[i].first);
        }

        return ans;
    }
};
```

## 3. Dry Run

**Input:**

```cpp
nums = {1,1,1,2,2,3};
k = 2;
```

### Step 1: Frequency counting

```cpp
unordered_map<int,int> mp;

mp[1] = 3;
mp[2] = 2;
mp[3] = 1;
```

The map stores:

| Key | Value |
|---|---:|
| 1 | 3 |
| 2 | 2 |
| 3 | 1 |

Important syntax:

```cpp
mp[nums[i]]++;
```

If the key does not exist, it is created with a default value of 0, then incremented.

### Step 2: Convert unordered_map into vector of pairs

```cpp
vector<pair<int,int>> v(mp.begin(), mp.end());
```

Conceptually, the vector contains:

```cpp
{ {1,3}, {2,2}, {3,1} }
```

Note: The initial order is not guaranteed because `unordered_map` does not maintain sorted order.

### Step 3: Sort according to the second element

```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.second > b.second;
});
```

After sorting:

```cpp
{ {1,3}, {2,2}, {3,1} }
```

The highest frequency comes first.

### Step 4: Extract the first k elements

```cpp
for(int i = 0; i < k; i++) {
    ans.push_back(v[i].first);
}
```

Since k = 2:

```cpp
ans = {1,2};
```

**Output:**

```cpp
[1,2]
```

---

## 4. C++ STL Concepts I Learned

### A. Unordered Map

Declaration:

```cpp
unordered_map<int,int> mp;
```

Insert or update frequency:

```cpp
mp[10]++;
```

What happens?

- If key 10 does not exist, it is created with value 0.
- `++` increments it to 1.
- If it already exists, its value is incremented.

Other useful operations:

```cpp
mp[10];             // Access value
mp[10] = 5;         // Assign value
mp.find(10);        // Find key
mp.erase(10);       // Delete key
mp.size();          // Number of keys
```

### B. Pair

A pair stores two values together.

Declaration:

```cpp
pair<int,int> p;
```

Assign values:

```cpp
p = {10,20};
```

Access values:

```cpp
p.first;    // 10
p.second;   // 20
```

### C. Vector of Pairs

Declaration:

```cpp
vector<pair<int,int>> v;
```

**Different ways to insert pairs:**

1. Using push_back with curly braces:

```cpp
v.push_back({10,20});
```

2. Using make_pair():

```cpp
v.push_back(make_pair(10,20));
```

3. Using emplace_back():

```cpp
v.emplace_back(10,20);
```

All three insert the pair `(10,20)`.

**Accessing pairs:**

```cpp
v[0].first;    // First element of first pair
v[0].second;   // Second element of first pair
```

Using a loop:

```cpp
for(int i = 0; i < v.size(); i++) {
    cout << v[i].first << " " << v[i].second << endl;
}
```

Using auto:

```cpp
for(auto p : v) {
    cout << p.first << " " << p.second << endl;
}
```

**Modifying pairs:**

```cpp
v[0].first = 100;
v[0].second = 200;
```

### D. Converting Unordered Map into Vector of Pairs

Very important syntax:

```cpp
vector<pair<int,int>> v(mp.begin(), mp.end());
```

This converts all key-value pairs from the unordered map into a vector.

Remember:

- `first` = key
- `second` = value

No need to manually insert each pair using a loop.

---

## 5. Custom Comparator – Sorting Pairs

This was another important concept I learned.

### Sort according to second element

**Ascending order:**

```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.second < b.second;
});
```

Smallest second value comes first.

**Descending order:**

```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.second > b.second;
});
```

Largest second value comes first.

### Sort according to first element

**Ascending:**

```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.first < b.first;
});
```

**Descending:**

```cpp
sort(v.begin(), v.end(), [](auto a, auto b) {
    return a.first > b.first;
});
```

### Important comparator syntax

```cpp
[](auto a, auto b) {
    return a.second > b.second;
}
```

- `auto a, auto b` represent two pairs being compared.
- `a.second` accesses the second element of pair a.
- `b.second` accesses the second element of pair b.
- `>` gives descending order.
- `<` gives ascending order.

---

## 6. Time and Space Complexity

Let:

- n = total number of elements in nums.
- m = number of distinct elements.
- k = number of elements to return.

| Operation | Time Complexity |
|---|---|
| Frequency counting | O(n) average |
| Map to vector conversion | O(m) |
| Sorting pairs | O(m log m) |
| Extracting k elements | O(k) |

**Overall time complexity:**

```text
O(n + m log m)
```

**Space complexity:**

```text
O(m)
```

We use:
- Unordered map: O(m)
- Vector of pairs: O(m)
- Answer vector: O(k)

Since k <= m, total auxiliary space is O(m).

---

## 7. Can This Be Optimised?

My current approach is correct and accepted. But there are two other approaches worth learning.

| Approach | Time Complexity | Main Idea |
|---|---|---|
| Hash Map + Sorting | O(n + m log m) | Sort all frequency pairs |
| Min Heap | O(n + m log k) | Maintain only k elements |
| Bucket Sort | O(n) | Group elements by frequency |

### Min Heap

Instead of sorting all distinct elements, maintain only k elements in a priority queue.

Useful when k is much smaller than m.

### Bucket Sort

The maximum frequency cannot exceed n.

Create buckets based on frequency:

```text
Frequency 1 → [3]
Frequency 2 → [2]
Frequency 3 → [1]
```

Traverse from highest frequency to lowest and collect k elements.

This can achieve O(n) time complexity.

**For now, I am keeping my Hash Map + Sorting approach.**

---

## 8. Important Points to Remember

1. `unordered_map<int,int>` is useful for frequency counting.
2. `mp[nums[i]]++` counts occurrences.
3. `unordered_map` can be directly converted into a vector of pairs.
4. In a pair, `first` is the key and `second` is the value.
5. `push_back({a,b})` inserts a pair.
6. `emplace_back(a,b)` constructs a pair directly.
7. `sort()` accepts a custom comparator.
8. `a.second > b.second` sorts by second element in descending order.
9. `v[i].first` retrieves the number, not its frequency.
10. Sorting all m distinct elements takes O(m log m).

### Mistakes to Avoid

- Don't confuse `first` and `second`.
- Don't assume unordered_map maintains insertion or sorted order.
- Don't sort by `first` when you need frequency-based sorting.
- Don't forget to use descending order for highest frequencies first.
- Don't access `v[i]` beyond its size.
- When multiple elements have the same frequency, their relative order is not guaranteed. This is fine because the problem allows any valid answer.

---

## 9. Revision – Can I Recall These?

Before revisiting the solution, try answering:

1. Why did I use an unordered_map?
2. What does `mp[nums[i]]++` do?
3. How did I convert the map into a vector of pairs?
4. What do `first` and `second` represent?
5. How do I insert a pair using push_back?
6. How do I use emplace_back?
7. How do I access the second element of the third pair?
8. How do I sort pairs in descending order based on their second element?
9. What is the time complexity of sorting m pairs?
10. What are the two alternative approaches to this problem?

**One-line revision:**

Use an unordered_map to count frequencies, convert its key-value pairs into a vector, sort by frequency in descending order, and return the first k keys.
