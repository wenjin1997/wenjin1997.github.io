---
layout:     post

title: "Sliding Window Algorithms"
description: "LeetCode problems that use the sliding window technique."
author: "Jade Xie"
date:       2022-05-07
published: 2022-05-07
tags:
     - Java
     - Algorithms
     - Sliding Window

categories: [ Tech ]
URL: "2022/05/07/Algorithms-sliding-window/"
---
## Sliding Window
Here’s the template I use.
```java
int left = 0, right = 0;

while (right < s.size()) {
    // 增大窗口
    window.add(s[right]);
    right++;
    
    while (window needs shrink) {
        // 缩小窗口
        window.remove(s[left]);
        left++;
    }
}
```
## [209. Minimum Size Subarray Sum](https://leetcode-cn.com/problems/minimum-size-subarray-sum/)
I got this problem in my first Hotstar interview. My solution here combines prefix sums with a sliding window.
We can save space by tracking the sum of the current window in a single variable.
```java
class Solution {
    // 前缀和数组 + 滑动窗口
    public int minSubArrayLen(int target, int[] nums) {
        int[] preSum = new int[nums.length];
        int sum = 0;
        for (int i = 0; i < nums.length; i++) {
            sum += nums[i];
            preSum[i] = sum;
        }
        int left = 0, right = 0;
        int length = Integer.MAX_VALUE;
        while (left <= right && right < nums.length) {
            while (right < nums.length && preSum[right] - preSum[left] + nums[left] < target) {
                right++;
            }
            System.out.println(right);
            length = Math.min(length, right - left + 1);
            System.out.println(length);
            left++;
        }
        return preSum[nums.length - 1] < target ? 0 : length;
    }
}
```
## [3. Longest Substring Without Repeating Characters](https://leetcode-cn.com/problems/longest-substring-without-repeating-characters/description/)
Here’s the code.
```java
class Solution {
    // 滑动窗口
    public int lengthOfLongestSubstring(String s) {
        if (s.length() == 0) return 0;
        int left = 0, right = 0;
        int length = 1;
        Set<Character> set = new HashSet<>();
        while (left <= right && right < s.length()) {
            while (right < s.length() && !set.contains(s.charAt(right))) {
                set.add(s.charAt(right));
                right++;
            }
            // System.out.println("left " + left + " right " + right);
            length = Math.max(length, right - left);
            set.remove(s.charAt(left));
            left++;  
        }
        return length;
    }
}
```
The implementation differs slightly from the template. Keep advancing the right pointer and move the left pointer whenever the window violates the constraint.
## [76. Minimum Window Substring](https://leetcode-cn.com/problems/minimum-window-substring/)
When should we shrink the window? It must contain every character in `t`, including repeated occurrences. How do we check that efficiently? Consider `String s = "ADOBECODEBANC"` and `String t = "ABC"`.
* Build a frequency map `subStringMap` from `t`.
* Use `curMap` to track frequencies in the window, counting only characters in `subStringMap`.
* Let `valid` count how many distinct characters meet their required frequencies. When the count of `A` reaches its target in `subStringMap`, run `valid++`. We can shrink the window once every required character has reached its target.
* Update `curMap` and `valid` as the window shrinks.
* Track the shortest valid window with `len` and `start` so we can return the corresponding substring.
```java
class Solution {
    // 滑动窗口
    public String minWindow(String s, String t) {
        if (t.length() > s.length()) return "";
        HashMap<Character, Integer> subStringMap = new HashMap<>();
        for (int i = 0; i < t.length(); i++) {
            subStringMap.put(t.charAt(i), subStringMap.getOrDefault(t.charAt(i), 0) + 1);
        }
        HashMap<Character, Integer> curMap = new HashMap<>();
        int left = 0, right = 0;
        int valid = 0;
        int start = 0, len = Integer.MAX_VALUE;
        while (right < s.length()) {
            char c = s.charAt(right);
            right++;
            if (subStringMap.containsKey(c)) {
                curMap.put(c, curMap.getOrDefault(c, 0) + 1);
                if (curMap.get(c).equals(subStringMap.get(c))) {
                    valid++;
                }
            }

            while (valid == subStringMap.size()) {
                // 更新最小字符串
                if (right - left < len) {
                    start = left;
                    len = right - left;
                }
                char d = s.charAt(left);
                left++;
                if (subStringMap.containsKey(d)) {
                    if (subStringMap.get(d).equals(curMap.get(d))) {
                        valid--;
                    }
                    curMap.put(d, curMap.getOrDefault(d, 0) - 1);
                }
            }
        }
        return len == Integer.MAX_VALUE ? "" : s.substring(start, start + len);
    }
}
```
## References
* [A Poem for Remembering the Sliding Window Algorithm](https://labuladong.github.io/algo/2/18/25/)
