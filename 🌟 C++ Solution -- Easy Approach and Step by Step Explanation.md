## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/is-it-a-tree/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1 and an edge list edges[][], where each edge is represented as [u, v], indicating an edge between vertices u and v, check whether the graph is a tree.Return true if the graph is a tree; otherwise, return false.Note: The input graph can have self-loops and multiple edges.Examples:Input: V = 4, edges = [[0, 1], [0, 2], [1, 2], [2, 3]] Output: false

#### Examples

##### Example 1

- **Explanation:** The graph contains a cycle, therefore it is not a tree.

##### Example 2

- **Input:**
```text
V = 4, edges = [[0, 1], [1, 2], [2, 3]] Output: true
```
- **Explanation:** Every node is connected and the graph has no cycles, so it is a tree.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 20:49:26
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int findPar(int node, vector<int>& par) {
        // base case
        if(par[node] == node)
            return node;
        // recursive case
        return par[node] = findPar(par[node], par);
    }
    bool isTree(int V, vector<vector<int>> &edges) {
        // step-1 : Check the first condition for tree
        // condition-1 : if E == V-1
        if((int)edges.size() != V-1)
            return false;
        
        // step-2 : Initialize the parent array]
        vector<int> par(V);
        iota(par.begin(), par.end(), 0);
        
        // step-3 : Check for cycles or self-loops
        for(const auto& e : edges) {
            int pU = findPar(e[0], par);
            int pV = findPar(e[1], par);
            
            // same parent --> cycle or loop found case
            if(pU == pV)
                return false;
            
            par[pU] = pV; // mark the parent
        }
        
        // step-4 : Found a tree case result
        return true;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-17 20:13:03
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    bool isTree(int V, vector<vector<int>> &edges) {
        // step-1 : Check the first condition for tree
        // condition-1 : if E == V-1
        if((int)edges.size() != V-1)
            return false;
        
        // step-2 : build a adjacency list
        vector<vector<int>> adj(V);
        for(const auto& e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        
        // step-3 : Create a visited array and queue
        vector<bool> vis(V, false);
        queue<int> q;
        
        // Mark initial values
        vis[0] = true;
        q.push(0);
        
        while(!q.empty()) {
            int u = q.front();
            q.pop();
            
            // visit the neighbors of u
            for(int v : adj[u]) {
                // update for further iterations
                if(!vis[v]) {
                    vis[v] = true;
                    q.push(v);
                }
            }
        }
        
        return all_of(vis.begin(), vis.end(), [](bool v) {return v;});
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-12-17 19:17:13
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    bool isTree(int V, vector<vector<int>> &edges) {
        // step-1 : Check the tree condition-1
        // Condition-1 : A Tree with V vertices must have V-1 edges
        if((int)edges.size() != V-1)
            return false;
            
        // step-2 : Build a Adjacency list
        vector<vector<int>> adj(V);
        for(const auto& e : edges) {
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        
        // step-3 : Check the tree condition-2 
        /* Condition-2 : Verify all V vertices belong to a single 
        connected component */
        vector<bool> vis(V, false);
        queue<int> q;
        
        // Mark the initial values
        q.push(0);
        vis[0] = true;
        int visCount = 0;
        
        while(!q.empty()) {
            int u = q.front();
            q.pop();
            visCount++;
            
            // visit the neighbors of u
            for(int v : adj[u]) {
                // update for further iterations
                if(!vis[v]) {
                    vis[v] = true;
                    q.push(v);
                }
            }
        }
        
        // step-4 : Return the Final Result (with a final check)
        return visCount == V;
    }
};
```

*Generated on: 12/17/2026, 8:51:36 PM*