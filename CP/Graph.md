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


# **# Shortest Paths with Non-Negative Edge Weights**
##### 1. Dijkstra
Dijkstra’s algorithm is efficient, because it only processes each edge in the graph
initially the distance to the starting node is 0 and the distance to all other nodes is infinite
When a node is selected, the algorithm goes through all edges that start at the node and reduces the distances using them
**Negative edges**
The efficiency of Dijkstra’s algorithm is based on the fact that the graph does
not contain negative edges. If there is a negative edge, the algorithm may give
incorrect results. As an example, consider the following graph
![[Pasted image 20260816151952.png|250]]
The shortest path from node 1 to node 4 is 1 → 3 → 4 and its length is 1. However, Dijkstra’s algorithm finds the path 1 → 2 → 4 by following the minimum weight edges. The algorithm does not take into account that on the other path, the weight −5 compensates the previous large weight 6.
```cpp
for (int i = 1; i <= n; i++) distance[i] = INF;
distance[x] = 0;
q.push({0,x});
while (!q.empty()) {
    int a = q.top().second; q.pop();
    if (processed[a]) continue;
    processed[a] = true;
    for (auto u : adj[a]) {
        int b = u.first, w = u.second;
        if (distance[a]+w < distance[b]) {
        distance[b] = distance[a]+w;
        q.push({-distance[b],b});
        }
    }
}
```
The time complexity of the above implementation is O((V+E)logV), because the algorithm goes through all nodes of the graph and adds for each edge at most one distance to the priority queue.

##### 2. Floyd Warshall O($n^3$)
Multi-source shortest path
First, distances are calculated only using direct edges between the nodes, and after this, the algorithm reduces distances by using intermediate nodes in paths.
*Implementation*
```cpp
for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= n; j++) {
        if (i == j) distance[i][j] = 0;
        else if (adj[i][j]) distance[i][j] = adj[i][j];
        else distance[i][j] = INF;
    }
}

for (int k = 1; k <= n; k++) {
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            distance[i][j] = min(distance[i][j],
            distance[i][k]+distance[k][j]);
        }
    }
}
```

##### 2. Bellman-Ford 
The Bellman–Ford algorithm finds shortest paths from a starting node to all nodes of the graph. The algorithm can process all kinds of graphs, provided that the graph does not contain a cycle with negative length. If the graph contains a negative cycle, the algorithm can detect this
```cpp
for (int i = 1; i <= n; i++)
    distance[i] = INF;
distance[x] = 0;
for (int i = 1; i <= n - 1; i++) {
    for (auto [a, b, w] : edges) {
        distance[b] = min(distance[b], distance[a] + w);
    }
}
```
After **`n - 1` iterations**, all shortest paths are finalized **if there is no reachable negative cycle**.
So on the **`n`th iteration**:
```cpp
if (dist[a] != INF && dist[a] + w < dist[b])
```

if `dist[b]` can still improve, it means:

> **There is a negative cycle reachable from the source that is affecting `b`.**

It does **not** mean:

> “The overall graph has a negative cycle.”

Because the negative cycle might be in a completely disconnected component.

And for **[CSES 1673](https://cses.fi/problemset/task/1673)**, even a negative cycle reachable from `1` isn't automatically enough. It must also be able to reach `n`.

So your mental note should be:

> ****Bellman-Ford:** Run `n-1` relaxations. If any **reachable** node can still be relaxed on the `n`th iteration, then the graph contains a **negative-weight cycle reachable from the source**.**