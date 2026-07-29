# **DSU** 
Data structure that that operates with a set partitioned in several disjoint subsets
- Find: Given a particular element of the set it identifies the subset of the element.
- Unite: Joins two subsets into a single subset.

```cpp
void init() {
    for (int i = 0; i < N; ++i) {
        father[i] = i;
        height[i] = 0;
    }
}

int find(int node) {
    if (father[node] != node) {
        father[node] = find(father[node]);
    }
    return father[node];
}

void unite(int A, int B) {
    int rootA = find(A);
    int rootB = find(B);
    if (height[rootA] > height[rootB]) {
        father[rootB] = rootA;
        height[rootA] = max(height[rootA], height[rootB] + 1);
    } else {
        father[rootA] = rootB;
        height[rootB] = max(height[rootB], height[rootA] + 1);
    }
}
```

# **Graph Bi-partite** 
A graph is said to Bipartite if it is possible to divide the vertices of the graph into two subsets of mutually exclusive and exhaustive sets 
Every non cycle graph is bi-partite
If cycle then it should be even 

# **Graph - Cyclicity**
##### Detect Cycle (Undirected)
DFS
	- Maintain `parent[]`.
	- Ignore the edge to the parent.
	- If `visited[v] && v != parent`, a cycle exists.
	- **Back edge always goes to an ancestor** in the DFS tree.
	- Therefore, the cycle can be reconstructed by walking `parent[]`.
##### Why DFS and not BFS?
BFS detects cycles ✅
BFS cannot reconstruct the cycle using a single parent[]
![[Pasted image 20260719192727.png|89]]
Possible BFS tree
![[Pasted image 20260719192752.png|78]]
Extra edge
```
4 ----- 3
```
Parent chain:
```
4 -> 2 -> 1
3 -> 1
```
3 is not an ancestor of 4.
**Reason:**
> In BFS, a visited node is **not necessarily an ancestor**.

**DFS Property (Important)**
>In an undirected graph, every non-tree edge discovered by DFS is a back edge to an ancestor.




**Dijkstra** 
**BFS** 
**DFS**  in  $O(M)$  where  $M$  is number of edges.



