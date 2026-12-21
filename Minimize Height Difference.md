## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimize-the-heights3351/1)

### Problem Description

**Task:** Given an array arr[] representing the heights of n towers and a positive integer k. For each tower, perform exactly one of the following operations exactly once:Increase its height by k, orDecrease its height by k.After performing the operation on every tower, the height of any tower must not become negative.Return the minimum possible difference between the heights of the tallest and the shortest towers after modifying all the towers.Examples :Input: k = 2, arr[] = [1, 5, 8, 10]

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** The array can be modified as [1+k, 5-k, 8-k, 10-k] = [3, 3, 6, 8]. The difference between the largest and the smallest is 8-3 = 5.

##### Example 2

- **Input:**
```text
k = 3, arr[] = [3, 9, 12, 16, 20]
```
- **Output:**
```text
11
```
- **Explanation:** The array can be modified as [3+k, 9+k, 12-k, 16-k, 20-k] = [6, 12, 9, 13, 17]. The difference between the largest and the smallest is 17-6 = 11.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-20 11:12:24
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int getMinDiff(int[] arr, int k) {
        int n = arr.length;
        
        // step-1 : Sort the Array
        Arrays.sort(arr);
        
        // step-2 : Initialize the answer
        int ans = arr[n-1] - arr[0];
        
        // step-3 : Parition the array into two halfs
        // left half (+k) --> smaller towers --> min1, max1
        // right half (-k) --> larger towers --> min2, max2
        int min1 = arr[0] + k, max2 = arr[n-1] - k;
        
        // step-4 : Find the min difference in modified array
        for(int i = 1; i < n; i++) {
            // Edge Case
            if(arr[i] - k < 0)
                continue;
            
            int max1 = arr[i-1] + k;
            int min2 = arr[i] - k;
            
            int currMin = Math.min(min1, min2);
            int currMax = Math.max(max1, max2);
            
            ans = Math.min(ans, currMax - currMin);
        }
        
        // step-5 : Return the final min height difference as result
        return ans;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-19 14:18:08
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public:
    int getMinDiff(vector<int> &arr, int k) {
        int n = arr.size();
        
        // step-1 : Sort the array
        sort(arr.begin(), arr.end());
        
        // step-2 : Initialize the answer
        int ans = arr[n-1] - arr[0];
        
        // Apply greedy approach using partition of two halfs
        // left group (+k) --> min1, max1
        // right group (-k) --> min2, max2
        // step-3 : Initialize the min1 and max2
        int min1 = arr[0] + k, max2 = arr[n-1] - k;
        
        // step-4 : Find the optimal modified array's difference
        for(int i = 1; i < n; i++) {
            // Edge Case (avoid negative heights)
            if(arr[i] - k < 0)
                continue;
            
            int max1 = arr[i - 1] + k; // same as min1 (intially)
            int min2 = arr[i] - k; // min in right group 
            
            int currMin = min(min1, min2);
            int currMax = max(max1, max2);
            
            ans = min(ans, currMax - currMin);
        }
        
        // step-5 : return the final minimum difference of towers
        return ans;
    }
};
```

*Generated on: 12/20/2026, 11:13:35 AM*
