# Plus One

**Date:** 15-12-2026

| S.No. | Problem Name | LeetCode | Difficulty | Topic |
| ----- | ------------ | -------- | ---------- | ----- |
| 33 | Plus One | #66 | Easy | Array / Carry Propagation / Reverse Traversal |

## 1. Core Idea

Add 1 to the last digit.

- If the last digit is less than 9 → simply increment it.
- If it is 9 → change it to 0 and carry 1 to the left.
- If all digits are 9 → insert 1 at the beginning.

## 2. My Approach – Reverse Traversal + Carry

1. Check whether the last digit is 9.
2. If yes, traverse from right to left.
3. Convert consecutive 9s into 0s and maintain `borrow = 1`.
4. When a non-9 digit is found, increment it, reset borrow and break.
5. If borrow is still 1 after traversal, insert 1 at the beginning.
6. If the last digit is not 9, simply increment it.

## 3. My Code

```cpp
class Solution {
public:
    vector<int> plusOne(vector<int>& digits) {
        int borrow=0;
        if(digits[digits.size()-1]==9){
           
           for(int i=digits.size()-1;i>=0;i--){
            if((digits[i]==9 && i==digits.size()-1) ||(digits[i]==9 && borrow==1) ){
                digits[i]=0;
                borrow=1;
            }
            else{
                if(borrow==1){
                      digits[i]++; 
                      borrow=0;
                      break;
                } 
            }

           }
           if(borrow ==1){
            digits.insert(digits.begin(), 1);
           }
           
        }
        else{
            digits[digits.size()-1]++;
        }
        return digits;
    }
};
```

## 4. Mistakes & Improvements

- `borrow` is better named `carry` because we are adding, not subtracting.
- The condition checking the last index separately is unnecessary.
- A separate carry variable can be avoided, but my implementation works correctly.
- `break` is important because once carry is resolved, no further traversal is needed.

## 5. Triggering Points / Pattern

Recognize this pattern when:
- Processing digits from right to left.
- Handling consecutive 9s.
- Carry needs to propagate to previous positions.
- A new leading digit may be required.

**Pattern:** Reverse Traversal + Carry Propagation.

## 6. Time & Space Complexity

| Case | Time Complexity |
|---|---|
| Last digit is less than 9 | O(1) |
| Carry stops at a non-9 digit | O(k), where k is digits processed |
| All digits are 9 | O(n) |

**My code – Worst-case Time Complexity:** O(n)

**Optimal Time Complexity:** O(n)

**Auxiliary Space Complexity:** O(1), excluding vector reallocation.

The optimal worst-case time complexity is O(n), because in the worst case every digit must be visited.

## 7. Quick Revision – Remember This!

- 9 → Convert to 0 and carry left.
- Non-9 → Increment and stop.
- All 9s → Insert 1 at the front.

**One-line trick:** Keep converting trailing 9s into 0s until you find a digit that can absorb the carry.
