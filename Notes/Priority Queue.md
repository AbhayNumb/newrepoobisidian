`priority_queue` is a **max heap by default**.
``` cpp
priority_queue<int, vector<int>, greater<int>> pq; ---> MIN HEAP
priority_queue<pair<int,int>> pq; ---> MAX HEAP 
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> pq; 
-> MIN HEAP 
```
