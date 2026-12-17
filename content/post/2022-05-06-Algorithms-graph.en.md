---
layout:     post

title: "Graph Algorithms"
description: "Graph traversal, cycle detection, and topological sorting."
author: "Jade Xie"
date:       2022-05-06
published: 2022-05-06
tags:
     - Java
     - Algorithms
     - Graphs

categories: [ Tech ]
URL: "2022/05/06/Algorithms-graph/"
---
## Graph Traversal
```java
// 记录被遍历过的节点
boolean[] visited;
// 记录从起点到当前节点的路径
boolean[] onPath;

/* 图遍历框架 */
void traverse(Graph graph, int s) {
    if (visited[s]) return;
    // 经过节点 s，标记为已遍历
    visited[s] = true;
    // 做选择：标记节点 s 在路径上
    onPath[s] = true;
    for (int neighbor : graph.neighbors(s)) {
        traverse(graph, neighbor);
    }
    // 撤销选择：节点 s 离开路径
    onPath[s] = false;
}
```
## Cycle Detection
### [207. Course Schedule](https://leetcode-cn.com/problems/course-schedule/)
Represent the prerequisites as a directed graph. Return false if it contains a cycle and true otherwise.

Depth-first search
```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        onPath = new boolean[numCourses];
        visited = new boolean[numCourses];
        List<Integer>[] graph = buildGraph(numCourses, prerequisites);
        for (int i = 0; i < numCourses; i++) {
            traverse(graph, i);
        }
        return !hasCycle;
    }

    boolean[] onPath;   // 记录路径
    boolean[] visited;  // 记录访问的节点
    boolean hasCycle;   // 图中是否有环
    // 回溯，深度优先搜索
    private void traverse(List<Integer>[] graph, int s) {
        if (onPath[s]) {
            hasCycle = true;
        }
        if (hasCycle || visited[s]) { // 已经找到环或者已经遍历过了
            return;
        }

        // 前序代码位置
        onPath[s] = true;
        visited[s] = true;
        for (int t : graph[s]) {
            traverse(graph, t);
        }
        // 后序代码位置
        onPath[s] = false;
    } 
    // 建图
    private List<Integer>[] buildGraph(int numCourses, int[][] prerequisites) {
        List<Integer>[] graph = new List[numCourses];
        for (int i = 0; i < numCourses; i++) {
            graph[i] = new LinkedList<>();
        }
        for (int[] edge : prerequisites) {
            int from = edge[1], to = edge[0];
            // 修完 edge[1] 课程后才能修 edge[0]
            graph[from].add(to);
        }
        return graph;
    }
}
```
Time complexity is $O(n+m)$, where $n$ is the number of courses and $m$ is the number of prerequisite pairs.

Space complexity is $O(n+m)$.

For breadth-first search, compute each vertex’s in-degree and enqueue all vertices with in-degree zero. As you visit each vertex, decrement the in-degree of each dependent vertex and enqueue it when its in-degree reaches zero. If the number of visited vertices equals numCourses, the graph is acyclic. Vertices on a cycle never reach in-degree zero and never enter the queue.

```java
// 方法二：广度优先搜索
public boolean canFinish(int numCourses, int[][] prerequisites) {
    // 建图
    List<Integer>[] graph = buildGraph(numCourses, prerequisites);
    // 构建入度数组
    int[] indegree = new int[numCourses];
    for (int[] edge : prerequisites) {
        int from = edge[1], to = edge[0];
        // 节点 to 的入度加一
        indegree[to]++;
    }
    // 根据入度初始化队列
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < numCourses; i++) {
        if (indegree[i] == 0) {
            // 如果入度为0，则加入队列
            q.offer(i);
        }
    }
    int count = 0; // 记录遍历的节点的个数
    while (!q.isEmpty()) {
        // 弹出节点并将它指向的节点的入度减一
        int cur = q.poll();
        count++;
        for (int next : graph[cur]) {
            indegree[next]--;
            // 如果入度为0，则加入队列中
            if (indegree[next] == 0) {
                q.offer(next);
            }
        }
    }
    // 如果所有节点都遍历过，则说明没有形成环
    return count == numCourses;
}
```

## Topological Sorting
### [210. Course Schedule II](https://leetcode-cn.com/problems/course-schedule-ii/)
Reverse the DFS postorder to get a topological ordering of an acyclic graph. Course edge[1] must precede edge[0], so the edge points from edge[1] to edge[0].
```java
class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        onPath = new boolean[numCourses];
        visited = new boolean[numCourses];
        List<Integer>[] graph = buildGraph(numCourses, prerequisites);
        for (int i = 0; i < numCourses; i++) {
            traverse(graph, i);
        }
        if (hasCycle) { // 如果存在环
            return new int[]{};
        }
        // 逆后序遍历的结果就是拓扑排序的结果
        Collections.reverse(postorder); // 这里直接调用Collections的接口
        int[] res = new int[numCourses];
        for (int i = 0; i < numCourses; i++) {
            res[i] = postorder.get(i);
        }
        return res;
    }

    boolean[] onPath;
    boolean[] visited;
    boolean hasCycle;
    List<Integer> postorder = new ArrayList<>();

    void traverse(List<Integer>[] graph, int s) {
        if (onPath[s]) {
            hasCycle = true;
        }
        if (visited[s] || hasCycle) {
            return;
        }

        // 前序遍历位置
        visited[s] = true;
        onPath[s] = true;
        for (int t : graph[s]) {
            traverse(graph, t);
        }
        // 后序遍历位置
        postorder.add(s);
        onPath[s] = false;
    }

    // 建图函数
    private List<Integer>[] buildGraph(int numCourses, int[][] prerequisites) {
        List<Integer>[] graph = new LinkedList[numCourses];
        for (int i = 0; i < numCourses; i++) {
            graph[i] = new LinkedList<>();
        }

        for (int[] edge : prerequisites) {
            int from = edge[1], to = edge[0];
            // 先修 edge[1] 再修 edge[0]
            graph[from].add(to);
        }
        return graph;
    }
}
```

Breadth-first search
```java
// 方法二：广度优先搜索
public int[] findOrder(int numCourses, int[][] prerequisites) {
    List<Integer>[] graph = buildGraph(numCourses, prerequisites);
    int[] indegree = new int[numCourses];
    for (int[] edge : prerequisites) {
        int from = edge[1], to = edge[0];
        indegree[to]++;
    }
    // 根据入度数组初始化队列
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < numCourses; i++) {
        if (indegree[i] == 0) {
            q.offer(i);
        }
    }
    // 广度优先搜索
    int count = 0;                    // 记录遍历的次数
    int[] res = new int[numCourses];  // 记录结果
    while (!q.isEmpty()) {
        int cur = q.poll();
        res[count] = cur;
        count++;
        for (int next : graph[cur]) {
            indegree[next]--;
            if (indegree[next] == 0) {
                q.offer(next);
            }
        }
    }
    // 如果存在环就返回空数组
    return count == numCourses ? res : new int[]{};
}
```
### [JianZhi Offer II 115. Sequence Reconstruction](https://leetcode-cn.com/problems/ur2n8P/)
The key to uniqueness is checking `q.size() == 1`. At each step, exactly one vertex must be available.

First, check that the input subsequences contain exactly the elements `{1,...,n}`. I use a Set for this.

Breadth-first search
```java
class Solution {
    public boolean sequenceReconstruction(int[] org, List<List<Integer>> seqs) {
        // 保证重建序列集的完整性，即重建序列中元素能是 {1,...,n}
        Set<Integer> set = new HashSet<>();
        for (List<Integer> list : seqs) {
            for (int ele : list) {
                set.add(ele);
            }
        }
        // 如果set中元素不够，返回 false
        if (set.size() != org.length) return false;
        // 如果元素不匹配，返回 false
        for (int i = 1; i <= org.length; i++) {
            if (!set.contains(i)) {
                return false;
            }
        }
        
        List<Integer>[] graph = buildGraph(org, seqs);

        // 初始化队列
        Queue<Integer> q = new LinkedList<>();
        for (int i = 1; i < indegree.length; i++) {
            if (indegree[i] == 0) {
                q.offer(i);
            }
        }
        
        int count = 0;
        int[] res = new int[org.length];
        while (!q.isEmpty()) {
            // 保证唯一性
            if (q.size() > 1) return false;
            
            int cur = q.poll();
            res[count] = cur; // 记录拓扑排序结果
            count++;
            int nextCount = 0;
            for (int next : graph[cur]) {
                indegree[next]--;
                if (indegree[next] == 0) {
                    q.offer(next);
                    
                }
            }
        }
        
        // 出现环的情况
        if (count != org.length) return false;
        // 比较每一个元素
        for (int i = 0; i < org.length; i++) {
            if (org[i] != res[i]) return false;
        }
        
        return true;
    }
    
    // 建图
    int[] indegree; // 入度数组
    private List<Integer>[] buildGraph(int[] org, List<List<Integer>> seqs) {
        List<Integer>[] graph = new LinkedList[org.length + 1];
        indegree = new int[org.length + 1];
        for (int i = 0; i <= org.length; i++) {
            graph[i] = new LinkedList<>();
        }
        
        for (List<Integer> ele : seqs) {
            if (ele.size() < 2) continue;
            for (int i = 1; i < ele.size(); i++) {
                int from = ele.get(i - 1), to = ele.get(i);
                graph[from].add(to);
                indegree[to]++;
            }
        }
        return graph;
    }
}
```

## References
* [Labuladong’s Algorithm Cheat Sheet](https://labuladong.github.io/algo/)
