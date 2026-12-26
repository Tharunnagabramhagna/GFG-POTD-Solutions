## 01. Minimum Deques to Sort Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)

### Problem Description

**Task:** Given an array arr[] of distinct integers, find the minimum number of deques required to arrange the elements in increasing order.Process the elements from left to right. Each element must be inserted at either the front or the back of any existing deque, or into a new empty deque.Once inserted, an element cannot be moved or removed.After processing all elements, each deque must contain its elements in increasing order. The deques can be arranged in some order such that concatenating them gives the sorted array.Examples:Input: arr[] = [3, 6, 0, 9, 5, 4]Output: 2Explanation: After inserting 3, 6, 0, 9, deque holds [0, 3, 6, 9], and 5 cannot be inserted at either end while maintaining the increasing order. Hence, one deque is not enough. The elements can be arranged into two deques: [0, 3] and [4, 5, 6, 9]. Concatenating them forms a sorted array. Hence, the minimum number of deques required is 2.Input: arr[] = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]Output: 1Explanation: All elements can be inserted into a single deque to obtain [30, 35, 40, 45, 50, 55, 60, 65, 70, 75]. Hence, only one deque is required.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 22:54:22
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int minDeques(vector<int>& arr) {
        int n = arr.size();

        // Step-1: Pair each element with its original index and sort to get 0-based ranks
        vector<pair<int, int>> sortedVals(n);
        for (int i = 0; i < n; i++)
            sortedVals[i] = {arr[i], i};
        
        sort(sortedVals.begin(), sortedVals.end());

        // rankAt[i] stores the sorted rank (0 to n - 1) of arr[i]
        vector<int> rankAt(n);
        for (int r = 0; r < n; r++)
            rankAt[sortedVals[r].second] = r;
        

        // Step-2: Track active contiguous rank intervals [L, R] by their front (L) and back (R)
        vector<bool> isFront(n, false);
        vector<bool> isBack(n, false);
        int dequeCount = 0;

        for (int i = 0; i < n; i++) {
            int x = rankAt[i];

            if (x > 0 && isBack[x - 1]) {
                // Extend an existing deque's back from (x - 1) to x
                isBack[x - 1] = false;
                isBack[x] = true;
            } else if (x + 1 < n && isFront[x + 1]) {
                // Extend an existing deque's front from (x + 1) to x
                isFront[x + 1] = false;
                isFront[x] = true;
            } else {
                // Start a brand-new single-element deque [x, x]
                isFront[x] = true;
                isBack[x] = true;
                dequeCount++;
            }
        }

        return dequeCount;
    }
};
```

*Generated on: 12/26/2026, 10:54:53 PM*