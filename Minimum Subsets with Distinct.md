## 01. Minimum Subsets with Distinct

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-subsets-with-distinct-elements/1)

### Problem Description

**Task:** Given an integer array arr[], divide its elements into minimum number of subsets such that no subset contains duplicate elements.Examples:Input: arr[] = [1, 2, 3, 4]Output: 1Explanation: All elements are distinct, so the entire array can be placed in a single subset: [1, 2, 3, 4].Input: arr[] = [1, 2, 3, 3]Output: 2Explanation: Since the element 3 appears twice, at least two subsets are required. We can partition the array into two subsets [1, 2, 3] and [3] or [1, 3] and [2, 3] such that both subsets have distinct elements.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 20:20:13
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int minSubsets(vector<int>& arr) {
        // Pigeon-hole Principle
        unordered_map<int, int> freq; // [element, freq]
        freq.reserve(arr.size());
        
        int maxFreq;
        
        for(int val : arr)
            maxFreq = max(maxFreq, ++freq[val]);
        
        return maxFreq;
    }
};
```

*Generated on: 12/29/2026, 8:50:43 PM*