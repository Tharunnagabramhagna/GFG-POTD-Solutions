## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/card-rotation5834/1)

### Problem Description

**Task:** Given n cards numbered from 1 to n, find an initial arrangement of these cards such that the following process removes the cards in the order 1, 2, 3, …, n.Do the following for every number k from 1 to n:Move the first k cards one at a time. Each time, take the card from the front and place it at the back of the deck.After performing these k moves, remove the card at the front of the deck.The removed card must be equal to k. If it is, continue to the next value of k. Otherwise, the arrangement is invalid.Return the initial arrangement of the cards.Note: Exactly one valid arrangement exists for every n.Examples:Input: n = 4

#### Examples

##### Example 1

- **Output:**
```text
[2, 1, 4, 3] We initially have [2, 1, 4, 3] Step1, we move the first card to the end. Deck now is: [1, 4, 3, 2] Step2, we get 1. Hence we remove it. Deck now is: [4, 3, 2] Step3, we move the 2 front cards one by one to the end ([4, 3, 2] - > [3, 2, 4] - > [2, 4, 3]). Deck now is: [2, 4, 3] Step4, we get 2. Hence we remove it. Deck now is: [4, 3] Step5, we move the first 3 cards, [4, 3] - > [3, 4] - > [4, 3] - > [3, 4]. Deck now is: [3, 4] Step6, we get 3. Hence we remove it. Deck now is: [4]. Finally, we're left with a single card and thus, we stop. Input: n = 3Output: [3, 1, 2]Explanation:We initially have [3, 1, 2]Step1, we move the first card to the end. Deck now is: [1, 2, 3]Step2, we get 1. Hence we remove it. Deck now is: [2, 3]Step3, we move the 2 front cards one by one to the end ([2, 3] - > [3, 2] - > [2, 3]). Deck now is: [2, 3]Step4, we get 2. Hence we remove it. Deck now is: [3]. Finally, we're left with single card and thus, we stop.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-31 20:47:57
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  private:
    // Update Fenwick tree at 1-based index idx by delta
    void addBit(vector<int>& bit, int idx, int delta) {
        int n = static_cast<int>(bit.size()) - 1;
        for (; idx <= n; idx += idx & -idx) {
            bit[idx] += delta;
        }
    }

    // Binary lifting to find the 0-based index of the rank-th (1-based) free slot
    int findKthSlot(const vector<int>& bit, int n, int rank) {
        int idx = 0;
        int step = 1;
        while ((step << 1) <= n) {
            step <<= 1;
        }

        for (; step > 0; step >>= 1) {
            int nextIdx = idx + step;
            if (nextIdx <= n && bit[nextIdx] < rank) {
                idx = nextIdx;
                rank -= bit[nextIdx];
            }
        }

        return idx;
    }

  public:
    vector<int> rotation(int n) {
        // Approach - Fenwick Tree + binary lifting for O(n log n) slot assignment
        if (n <= 0) return {}; // guard invalid or non-positive sizes

        // Step-1 : Build Fenwick tree with all n slots initially available
        vector<int> bit(n + 1, 0);
        for (int i = 1; i <= n; i++) {
            bit[i] += 1;
            int parent = i + (i & -i);
            if (parent <= n) {
                bit[parent] += bit[i];
            }
        }

        vector<int> ans(n, 0);
        int cur = 0; // 0-based offset among remaining free slots
        int rem = n; // remaining unplaced cards

        // Step-2 : Place cards 1..n at the slot reaching the front after k rotations
        for (int k = 1; k <= n; k++) {
            int target = (cur + k) % rem;
            int pos = findKthSlot(bit, n, target + 1); // 0-based index in ans

            ans[pos] = k;
            addBit(bit, pos + 1, -1); // mark slot as occupied
            rem--;

            if (rem > 0) {
                cur = target % rem;
            }
        }

        // Step-3 : Return the reconstructed initial card arrangement
        return ans;
    }
};
```

*Generated on: 12/31/2026, 8:48:41 PM*
