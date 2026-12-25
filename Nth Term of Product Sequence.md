## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)

### Problem Description

**Task:** Given an integer n and an array arr[] of size k, representing the first k terms of a sequence, find the term F(n). Each subsequent term is defined as the product of the previous k terms.The sequence is defined as follows:F(i) = arr[i], for 0 ≤ i < k.F(i) = F(i - 1) × F(i - 2) × ... × F(i - k), for i ≥ k.Here, F(i) represents the term at index i. Since the answer can be very large, return it modulo 10⁹ + 7.Note: The sequence follows zero-based indexing.Examples:Input: n = 5, arr[] = [1, 2]Output: 32Explanation: Each term is the product of the previous two terms. The sequence is [1, 2, 2, 4, 8, 32]. Therefore, F_5 = 32.Input: n = 5, arr[] = [1, 2, 3]Output: 648Explanation: Each term is the product of the previous three terms. The sequence is [1, 2, 3, 6, 36, 648]. Therefore, F_5 = 648.Input: n = 7, arr[] = [2, 3]Output: 408146688Explanation: The sequence is [2, 3, 6, 18, 108, 1944, 209952, 408146688]. Therefore, F_7 = 408146688.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 15:49:57
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  private:
    long long modPow(long long base, long long exp, long long mod) {
        long long res = 1;
        base %= mod;
        while (exp > 0) {
            if (exp & 1)
                res = (res * base) % mod;
            
            base = (base * base) % mod;
            exp >>= 1;
        }
        return res;
    }

  public:
    int findNthTerm(int n, vector<int>& arr) {
        // Approach - Optimal Sliding Window DP (O(n log MOD))
        const long long MOD = 1e9 + 7;
        int k = static_cast<int>(arr.size());

        // step-1 : Initialize a dp array and running window state
        vector<long long> dp(n + 1, 0);
        long long prod = 1;
        int zeroModCount = 0;

        // step-2 : Initialize the dp array with initial k terms and window product
        for (int i = 0; i < k; i++) {
            dp[i] = arr[i] % MOD;
            if (dp[i] == 0)
                zeroModCount++;
            else
                prod = (prod * dp[i]) % MOD;
        }

        // step-3 : Slide the window of size k to compute dp[k..n] in O(1) amortized steps
        for (int i = k; i <= n; i++) {
            dp[i] = (zeroModCount > 0) ? 0 : prod;
            
            // found the nth term
            if (i == n)  break;

            // Remove outgoing term dp[i - k]
            if (dp[i - k] == 0)
                zeroModCount--;
            else
                prod = (prod * modPow(dp[i - k], MOD - 2, MOD)) % MOD;

            // Add newly computed term dp[i]
            if (dp[i] == 0)
                zeroModCount++;
            else
                prod = (prod * dp[i]) % MOD;
        }

        // step-4 : Return final nth term
        return static_cast<int>(dp[n] % MOD);
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-25 13:51:51
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    // Fermat's little theorem
    long long modPow(long long base, long long exp, long long mod) {
        long long res = 1;
        base %= mod;
        while(exp > 0) {
            if(exp & 1)
                res = (res * base) % mod;
            // update values for nxt iteration
            base = (base * base) % mod;
            exp >>= 1;
        }
        
        return res;
    }
    int findNthTerm(int n, vector<int>& arr) {
        const long long MOD = 1e9 + 7;
        int k = static_cast<int>(arr.size());
        
        vector<long long> seq(n+1, 0);
        long long prod = 1;
        int zeroModCount = 0;
        
        // step-1 : Insert the array into sequence
        for(int i = 0; i < k; i++) {
            long long val = arr[i] % MOD;
            seq[i] = val;
            if(val == 0)
                zeroModCount++;
            else
                prod = (prod * val) % MOD;
        }
        
        // step-2 : Move through the sliding window and find nth term
        for(int i = k; i < n+1; i++) {
            seq[i] = (zeroModCount > 0) ? 0 : prod;
            
            // answer found case
            if(i == n) break;
            
            // term that leaves the window
            long long outTerm = seq[i-k];
            if(outTerm == 0)
                zeroModCount--;
            else
                prod = (prod * modPow(outTerm, MOD - 2, MOD)) % MOD;
            
            // term that enters the window
            long long inTerm = seq[i];
            if(inTerm == 0)
                zeroModCount++;
            else
                prod = (prod * inTerm) % MOD;
        }
        
        // step-3 : Return the Final Result
        return static_cast<int>(seq[n] % MOD);
    }
};
```

*Generated on: 12/25/2026, 9:59:26 PM*
