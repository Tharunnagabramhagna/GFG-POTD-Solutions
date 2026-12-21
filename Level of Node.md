## 01. 75 DAYS GFG POTD CHALLENGE DAY 56

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/level-of-nodes-1587115620/1)

### Problem Description

**Task:** Given an undirected acyclic graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer x, find the level of vertex x.The level of a vertex is the minimum number of edges required to reach it from vertex 0. Return -1 if vertex x is not reachable from vertex 0.Examples:Input: adj[][] = [[1, 2], [0, 3], [0, 4], [1], [2]], x = 4 Output: 2

#### Examples

##### Example 1

- **Explanation:** The path from vertex 0 to vertex 4 is 0 - > 2 - > 4, which contains 2 edges. Therefore, the level of vertex 4 is 2.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 3], [0, 5], [1], [6], [2], [4]], x = 4 Output: -1
```
- **Explanation:** Vertex 4 is not connected to vertex 0. Therefore, vertex 4 cannot be reached from vertex 0, so the answer is -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-16 12:46:27
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int nodeLevel(ArrayList<ArrayList<Integer>> adj, int x) {
        int V = adj.size();
        
        // Edge Case-1
        if(x < 0 || x >= V) return -1;
        
        // Edge Case-2
        if(x == 0) return 0;
        
        // step-1 : Initialize visited array and a queue
        boolean[] vis = new boolean[V];
        Arrays.fill(vis, false);
        Queue<Integer> q = new ArrayDeque();
        
        // step-2 : Mark the src values
        vis[0] = true;
        q.offer(0);
        int levels = 0;
        
        // step-3 : Find the depth of from src to x
        while(!q.isEmpty()) {
            int sz = q.size();
            
            // run the loop size of queue times
            // --> to visit al the elements in queue
            for(int i = 0; i < sz; i++) {
                int u = q.poll();
                
                // return valid result
                if(u == x) return levels;
                
                // visit the neighbors of u
                for(int v : adj.get(u)) {
                    // update for further iterations
                    if(!vis[v]) {
                        vis[v] = true;
                        q.offer(v);
                    }
                }
            }
            levels++; // update for each level
        }
        
        // step-4 : Return the Unreachable Result
        return -1;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-15 21:50:24
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public:
    int nodeLevel(vector<vector<int>>& adj, int x) {
        int V = adj.size();
        
        // Edge Case-1
        if(x < 0 || x >= V) return -1;
        
        // Edge Case-2
        if(x == 0) return 0;
        
        // step-1 : Initialize the queue and visited vector
        vector<bool>vis(V, false);
        queue<int> q;
        
        // step-2 : Mark the src values
        q.push(0);
        vis[0] = true;
        int level = 0;
        
        // step-3 : Find the level of x
        while(!q.empty()) {
            int sz = q.size();
            
            // visit the neighbors of u
            for(int i = 0; i < sz; i++) {
                int u = q.front();
                q.pop();
                
                // found the answer
                if(u == x) return level;
                
                for(int v : adj[u]) {
                    // update for further iterations
                    if(!vis[v]) {
                        vis[v] = true;
                        q.push(v);
                    }
                }
            }
            level++; // update for further iterations
        }
        
        return -1; // unreachable case
    }
};
```

*Generated on: 12/16/2026, 12:47:47 PM*
