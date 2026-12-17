---
layout:     post

title: "Solving Problems with Monotonic Stacks"
description: "Using a monotonic stack to find the next greater element."
author: "Jade Xie"
date:       2022-05-01
published: 2022-05-01
tags:
     - Monotonic Stack
     - LeetCode

categories: [ Tech ]
URL: "2022/05/01/monotonic-stack"
---
## Next Greater Element
One use of a monotonic stack is finding the next greater element. I often use the `Deque` interface for this. Here is its class diagram.
![Deque](/img/2022-05-01-monotonic-stack/Deque.png)

* [496. Next Greater Element I](https://leetcode-cn.com/problems/next-greater-element-i/)

```java
class Solution {
    // 单调栈 + 哈希表
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        Map<Integer, Integer> map = new HashMap<>(); // 方便返回答案
        // Deque 是双端队列
        Deque<Integer> stack = new ArrayDeque<>();
        // 逆序遍历数组
        for (int i = nums2.length - 1; i >= 0; i--) {
            // 如果栈不为空，并且当前的值比栈顶元素大，则抛出栈顶元素，因为不可能是下一个更大元素
            // 直到栈为空或者找到下一个更大的元素
            while (!stack.isEmpty() && nums2[i] >= stack.peek()) {
                stack.pop();
            }
            // 存储当前数的下一个最大元素，数组中没有重复元素，因此可以使用HashMap
            map.put(nums2[i], stack.isEmpty() ? -1 : stack.peek());
            // 向栈中添加当前元素
            stack.push(nums2[i]);
        }
        int[] ans = new int[nums1.length];
        for (int i = 0; i < nums1.length; i++) {
            ans[i] = map.get(nums1[i]);
        }
        return ans;
    }
}
```


* [503. Next Greater Element II](https://leetcode-cn.com/problems/next-greater-element-ii/)
  
For a circular array, imagine running the previous algorithm on two copies of the array laid end to end. We can simulate that with modular indexing.
```java
class Solution {
    // 单调栈 + 循环数组
    public int[] nextGreaterElements(int[] nums) {
        int n = nums.length;
        int[] res = new int[n];
        Deque<Integer> stack = new LinkedList<>();
        // 用指标取模来模拟有 2 * n 长度的数组[0, ... , n - 1, 0, ... , n - 1]
        for (int i = 2 * n - 1; i >= 0; i--) {
            while (!stack.isEmpty() && nums[i % n] >= stack.peek()) {
                stack.pop();
            }
            res[i % n] = (stack.isEmpty() ? -1 : stack.peek());
            stack.push(nums[i % n]);
        }
        return res;
    }
}
```

* [739. Daily Temperatures](https://leetcode-cn.com/problems/daily-temperatures/)

This is another version of the same problem. Store array indices on the stack.
```java
class Solution {
    // 单调栈
    public int[] dailyTemperatures(int[] temperatures) {
        int[] ans = new int[temperatures.length];
        // 为了返回天数，栈中存放的是数组的下标
        Deque<Integer> stack = new LinkedList<>();

        for (int i = temperatures.length - 1; i >= 0; i--) {
            while (!stack.isEmpty() && temperatures[i] >= temperatures[stack.peek()]) {
                stack.pop();
            }
            ans[i] = stack.isEmpty() ? 0 : (stack.peek() - i);
            stack.push(i);
        }
        return ans;
    }
}
```
* [42. Trapping Rain Water](https://leetcode-cn.com/problems/trapping-rain-water/)

Keep a stack of bars in decreasing order of height. When a taller bar appears, it can form the right side of a basin with a lower bar at the bottom and a taller bar to the left.
```java
class Solution {
    // 单调栈
    public int trap(int[] height) {
        int ans = 0;
        Deque<Integer> stack = new LinkedList<>();
        int n = height.length;
        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && height[i] > height[stack.peek()]) {
                int top = stack.pop();
                if (stack.isEmpty()) {
                    break;
                }
                // 如果栈中存在至少两个元素，当前的值比较高，那么可以形成一个洼地，可以接雨水
                int left = stack.peek();
                int currWidth = i - left - 1;
                int currHeight = Math.min(height[left] - height[top], height[i] - height[top]);
                ans += currWidth * currHeight;
            }
            stack.push(i);
        }
        return ans;
    }
}
```
