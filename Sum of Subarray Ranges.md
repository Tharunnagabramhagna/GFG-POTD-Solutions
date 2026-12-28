## 01. Sum of Subarray Ranges

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)

### Problem Description

**Task:** Given an integer array arr[], find the sum of the ranges of all possible non-empty subarrays. The range of a subarray is defined as the difference between its maximum and minimum elements (i.e., maximum - minimum).Note: The sum of all subarray ranges is guaranteed to fit in a 32-bit signed integer.Examples:Input: arr[] = [1, 2, 3]Output: 4Explanation: All possible non-empty subarrays and their corresponding ranges are:[1] - > 1 - 1 = 0[2] - > 2 - 2 = 0[3] - > 3 - 3 = 0[1, 2] - > 2 - 1 = 1[2, 3] - > 3 - 2 = 1[1, 2, 3] - > 3 - 1 = 2Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.Input: arr[] = [-32, 0, -2, 72]Output: 318Explanation: All possible non-empty subarrays and their corresponding ranges are:[-32] - > -32 - (-32) = 0[0] - > 0 - 0 = 0[-2] - > -2 - (-2) = 0[72] - > 72 - 72 = 0[-32, 0] - > 0 - (-32) = 32[0, -2] - > 0 - (-2) = 2[-2, 72] - > 72 - (-2) = 74[-32, 0, -2] - > 0 - (-32) = 32[0, -2, 72] - > 72 - (-2) = 74[-32, 0, -2, 72] - > 72 - (-32) = 104Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 0 + 32 + 2 + 74 + 32 + 74 + 104 = 318.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-28 21:47:24
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int subarrayRanges(vector<int>& arr) {
        int n = arr.size();
        vector<int> leftMax(n, -1), rightMax(n, n);
        vector<int> leftMin(n, -1), rightMin(n, n);
        stack<int> st;

        // Previous strictly greater element for each index
        for (int i = 0; i < n; i++) {
            while (!st.empty() && arr[st.top()] <= arr[i]) {
                st.pop();
            }
            if (!st.empty()) leftMax[i] = st.top();
            st.push(i);
        }

        while (!st.empty()) st.pop();

        // Next greater or equal element for each index
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && arr[st.top()] < arr[i]) {
                st.pop();
            }
            if (!st.empty()) rightMax[i] = st.top();
            st.push(i);
        }

        while (!st.empty()) st.pop();

        // Previous strictly smaller element for each index
        for (int i = 0; i < n; i++) {
            while (!st.empty() && arr[st.top()] >= arr[i]) {
                st.pop();
            }
            if (!st.empty()) leftMin[i] = st.top();
            st.push(i);
        }

        while (!st.empty()) st.pop();

        // Next smaller or equal element for each index
        for (int i = n - 1; i >= 0; i--) {
            while (!st.empty() && arr[st.top()] > arr[i]) {
                st.pop();
            }
            if (!st.empty()) rightMin[i] = st.top();
            st.push(i);
        }

        // Accumulate (sum of subarray maximums - sum of subarray minimums)
        long long totalSum = 0;
        for (int i = 0; i < n; i++) {
            long long maxCount = 1LL * (i - leftMax[i]) * (rightMax[i] - i);
            long long minCount = 1LL * (i - leftMin[i]) * (rightMin[i] - i);
            totalSum += (maxCount - minCount) * arr[i];
        }

        return (int)totalSum;
    }
};
```

*Generated on: 12/29/2026, 12:00:06 AM*