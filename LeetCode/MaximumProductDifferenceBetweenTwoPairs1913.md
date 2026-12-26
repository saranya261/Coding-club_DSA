# Maximum Product Difference Between Two Pairs

**Date:** 26-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
|---|---|---|---|---|
| 41 | Maximum Product Difference Between Two Pairs | #1913 | Easy | Array / Traversal / Checking Array Properties |

## 1. Problem in Short

Given an integer array `nums`, choose four distinct indices `a`, `b`, `c`, and `d`.

Find the maximum value of:

`(nums[a] * nums[b]) - (nums[c] * nums[d])`

In simple terms:
- Find the two largest elements.
- Find the two smallest elements.
- Subtract the product of the two smallest from the product of the two largest.

## 2. Solution 1 – Four Traversals

### Approach

1. Find the largest element and store its index.
2. Find the second-largest element, excluding the first element's index.
3. Find the smallest element and store its index.
4. Find the second-smallest element, excluding the first smallest element's index.
5. Calculate the product difference.

### Code

```cpp
class Solution {
public:
    int maxProductDifference(vector<int>& nums) {
        int maxi1=INT_MIN;
        int a=0;

        int c=0;
        int maxi2=INT_MIN;
        int mini1=INT_MAX;
        int mini2=INT_MAX;

        for(int i=0;i<nums.size();i++){
             if(nums[i]>maxi1){
                maxi1=nums[i];
                a=i;
             }
        }

        for(int i=0;i<nums.size();i++){
             if(nums[i]>maxi2 && i!=a){
                maxi2=nums[i];
             }
        }

        for(int i=0;i<nums.size();i++){
             if(nums[i]<mini1){
                mini1=nums[i];
                c=i;
             }
        }

        for(int i=0;i<nums.size();i++){
             if(nums[i]<mini2 && i!=c){
                mini2=nums[i];
             }
        }

        return ((maxi1*maxi2)-(mini1*mini2));
    }
};
```

### Complexity Analysis

- Time Complexity: O(4N) = O(N)
- Space Complexity: O(1)

## 3. Solution 2 – Single Traversal (Optimized)

### Approach

Instead of traversing the array four times, maintain four variables simultaneously.

- `maxi1`: Largest element.
- `maxi2`: Second-largest element.
- `mini1`: Smallest element.
- `mini2`: Second-smallest element.

For every element:

1. Update the two maximum values.
2. Update the two minimum values.
3. Calculate the product difference after completing the traversal.

### Code

```cpp
class Solution {
public:
    int maxProductDifference(vector<int>& nums) {
        int maxi1=INT_MIN;
        int a=0;

        int c=0;
        int maxi2=INT_MIN;
        int mini1=INT_MAX;
        int mini2=INT_MAX;

        for(int i=0;i<nums.size();i++){
            if(nums[i]>=maxi1){
                maxi2=maxi1;
                maxi1=nums[i];
            }

            if(nums[i]>maxi2 && nums[i]<maxi1){
                maxi2=nums[i];
            }

            if(nums[i]<=mini1){
                mini2=mini1;
                mini1=nums[i];
            }

            if(nums[i]<mini2 && nums[i]>mini1){
                mini2=nums[i];
            }
        }

        return ((maxi1*maxi2)-(mini1*mini2));
    }
};
```

### Complexity Analysis

- Time Complexity: O(N)
- Space Complexity: O(1)

## 4. Important Observation – Handling Duplicates

Consider:

```cpp
nums = [10,10,10,10]
```

Expected values:

```cpp
maxi1 = 10
maxi2 = 10
mini1 = 10
mini2 = 10
```

Result:

`(10 * 10) - (10 * 10) = 0`

**Important conditions:**

- `>=` is used when updating the largest element to handle duplicate maximum values.
- `<=` is used when updating the smallest element to handle duplicate minimum values.

The problem requires four distinct indices, not four distinct values.

## 5. Comparison of Both Solutions

| Criteria | Solution 1 | Solution 2 |
|---|---|---|
| Traversals | 4 | 1 |
| Time Complexity | O(N) | O(N) |
| Space Complexity | O(1) | O(1) |
| Duplicate Handling | Yes | Yes |
| Optimization | Good | Better |

## 6. Key Takeaways

- Learned to maintain the two largest and two smallest elements.
- Understood how to handle duplicate maximum and minimum values.
- Learned to optimize multiple traversals into a single traversal.
- Practiced maintaining multiple variables simultaneously.

**Preferred Solution:** Solution 2 – Single Traversal.
