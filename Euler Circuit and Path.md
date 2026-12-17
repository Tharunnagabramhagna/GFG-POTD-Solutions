## 01. Euler Circuit and Path

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1)

### Problem Description

**Task:** An Eulerian Path is a path in a graph that visits every edge exactly once. An Eulerian Circuit is an Eulerian Path that starts and ends at the same vertex.Given an undirected graph represented by an adjacency list adj[][], where adj[i] contains all vertices connected to vertex i by an edge, determine whether the graph contains an Eulerian Path or an Eulerian Circuit.Return 2 if the graph contains an Eulerian Circuit.Return 1 if the graph contains an Eulerian Path but not an Eulerian Circuit.Return 0 if the graph contains neither.ExamplesInput: adj[][] = [[1, 2], [0, 2], [0, 1]]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Following is an eulerian path in the mentioned graph: 1 - > 0 - > 2

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-17 12:55:25
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    void dfs(int u, ArrayList<ArrayList<Integer>> adj, boolean[] vis) {
        vis[u] = true;
        
        // visit the neighbors of u
        for(int v : adj.get(u)) {
            if(!vis[v])
                dfs(v, adj, vis); // recursive call
        }
    }
    public int isEulerCircuit(ArrayList<ArrayList<Integer>> adj) {
        int V = adj.size(), start = -1;
        
        // Step-1 : Find the start of the traversal
        for(int i = 0; i < V; i++) {
            if(!adj.get(i).isEmpty()) {
                start = i;
                break;
            }
        }
        
        // Edge Case - (empty list is a slef loop)
        if(start == -1) return 2;
        
        // Step-2 : check for disconnected graphs
        boolean[] vis = new boolean[V];
        Arrays.fill(vis, false);
        dfs(start, adj, vis);
        
        for(int i = 0; i < V; i++) {
            if(!adj.get(i).isEmpty() && !vis[i])
                return 0; // disconnected graph case (neither case)
        }
        
        // Step-3 : Check the odd count to finialize the result
        int oddCount = 0;
        
        for(int i = 0; i < V; i++) {
            if(adj.get(i).size() % 2 != 0)
                oddCount++;
        }
        
        if(oddCount == 0) return 2; // euler circuit
        if(oddCount == 2) return 1; // euler path
        
        return 0; // neither case
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-16 15:30:24
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public:
    void dfs(int u, vector<vector<int>>& adj, vector<bool>& vis) {
        vis[u] = true;
        
        for(int v : adj[u]) {
            if(!vis[v])
                dfs(v, adj, vis);
        }
    }
    int isEulerCircuit(vector<vector<int>>& adj) {
        // step-1 : Find the first vertex with non-zero degree
        int start = -1, V = adj.size();
        
        for(int i = 0; i < V; i++) {
            if(!adj[i].empty()) {
                start = i;
                break;
            }
        }
        
        // Edge Case --> (self-loop of null adj)
        if(start == -1) return 2;
        
        // step-2 : Check the connections b/w the vertices
        vector<bool>vis(V, false);
        // to check if there is a cycle:
        // if every vertex is visited --> eulerian circuit --> 2
        // if one vertex is not visited --> eulerian path -->> 1
        // if are the vertices are unvisited --> 0
        dfs(start, adj, vis);
        
        for(int i = 0; i < V; i++) {
            if(!adj[i].empty() && !vis[i])
                return 0; // diconnected graph exists
        }
        
        // step-3 : Count vertoces with odd degree
        int oddCount = 0;
        
        for(int i = 0; i < V; i++) {
            if(adj[i].size() % 2 != 0)
                oddCount++;
        }
        
        if(oddCount == 0) return 2; // eulerian circuit
        if(oddCount == 2) return 1; // euclerian path
        
        return 0; // Neither
    }
};
```

*Generated on: 12/17/2026, 1:04:44 PM*