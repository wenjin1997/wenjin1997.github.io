---
layout:     post

title: "NetEase Internship Coding Test"
description: "Problems from the NetEase internship coding test."
author: "Jade Xie"
date:       2022-04-19
published: 2022-04-19
tags:
     - Java
     - Interviews

categories: [ Tech ]
URL: "2022/04/19/intern-wangyi"
---
## Printing the Letter O
Given n, print 4n lines that form a large letter O.

Example 1 with `n = 1`
```
.**.
*..*
*..*
.**.
```

Example 2 with `n = 2`
```
..****..
.******.
**....**
**....**
**....**
**....**
.******.
..****..
```

Example 3 with `n = 3`
```
...******...
..********..
.**********.
***......***
***......***
***......***
***......***
***......***
***......***
.**********.
..********..
...******...
```
### Approach
Write a function that prints a single row. For the first row, print `ch1` a total of `times1` times, then `ch2` a total of `times2` times, then `ch1` another `times1` times.
### Code
```java
import java.util.Scanner;

/**
 * @author 文进
 * @version 1.0
 */
public class N1 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 4 * n; i++) {
            if (i < n) { // [0, ..., n - 1]
                sb.append(printStr('.', n - i, '*', 4 * n - 2 * (n - i)));
            } else if (i >= 3 * n) { // [3n, ..., 4n - 1]
                sb.append(printStr('.', i - 3 * n + 1, '*', 4 * n - 2 * (i - 3 * n + 1)));
            } else { // [n, ..., 3n - 1]
                sb.append(printStr('*', n, '.', 2 * n));
            }
            sb.append("\n");
        }

        // // 或者分开写，分别打印三大段
        // for (int i = n; i > 0; i--) {
        //     sb.append(printStr('.', i, '*', 4 * n - 2 * i));
        //     sb.append("\n");
        // }

        // for (int i = 0; i < 2 * n; i++) {
        //     sb.append(printStr('*', n, '.', 2 * n));
        //     sb.append("\n");
        // }

        // for (int i = 1; i <= n; i++) {
        //     sb.append(printStr('.', i, '*', 4 * n - 2 * i));
        //     sb.append("\n");
        // }

        System.out.println(sb);
    }

    // ch1 * times1 + ch2 * times2 + ch1 * times1
    public static StringBuilder printStr(char ch1, int times1, char ch2, int times2) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < times1; i++) {
            sb.append(ch1);
        }
        for (int i = 0; i < times2; i++) {
            sb.append(ch2);
        }
        for (int i = 0; i < times1; i++) {
            sb.append(ch1);
        }
        return sb;
    }
}
```
## N-Sum
The inputs are n, k, and x. Construct an array of length n with distinct elements no greater than k. The problem statement in my notes gives k as the target sum. Return any valid array, or -1 if none exists.

Example 1
Input
```
4 6 15
```
Output
```
1 5 6 3
```

Example 2
Input
```
2 3 4
```
Output
```
-1
```
### Approach
This reminds me of finding n numbers in an array that sum to a target. For n = 2, sort the array and use two pointers. For larger n, fix nums[i] and look for n − 1 numbers that sum to target − nums[i].

We only need one solution, so we can return as soon as we find it and avoid further recursive calls.

The values are distinct and bounded by k, so we can start with `nums = [1,2,3,...,k]`. This gives us a sorted `nums` array from the start.

Related LeetCode problems
* [1. Two Sum](https://leetcode-cn.com/problems/two-sum/)
* [15. 3Sum](https://leetcode-cn.com/problems/3sum/)
* [18. 4Sum](https://leetcode-cn.com/problems/4sum/)
* [454. 4Sum II](https://leetcode-cn.com/problems/4sum-ii/)

### Code
```java
import java.util.LinkedList;
import java.util.List;
import java.util.Scanner;

/**
 * @author 文进
 * @version 1.0
 */
public class N2 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int  n = scanner.nextInt();
        int k = scanner.nextInt();
        int x = scanner.nextInt();
        int[] nums = new int[k];
        for (int i = 0; i < k; i++) {
            nums[i] = i + 1;
        }
        List<Integer> res = nSum(nums, n, 0, x);
        if (res.size() == n) {
            StringBuilder sb = new StringBuilder();
            for (Integer ele : res) {
                sb.append(ele + " ");
            }
            System.out.println(sb);
        } else {
            System.out.println(-1);
        }
    }

    /*
    n 数之和，nums[] 提前排好序了，并且各不相同
    双指针方法
     */
    public static List<Integer> nSum(int[] nums, int n, int start, int target) {
        List<Integer> res = new LinkedList<>();
        if (n < 2 || n > nums.length) return res;
        if (n == 2) {
            int left = start, right = nums.length - 1;
            while (left < right) {
                int sum = nums[left] + nums[right];
                if (sum < target) {
                    left++;
                } else if (sum > target) {
                    right--;
                } else {
                    res.add(nums[left]);
                    res.add(nums[right]);
                    left++;
                    right--;
                }
            }
        } else {
            for (int i = start; i < nums.length - 1; i++) {
                List<Integer> list = nSum(nums, n - 1, i + 1, target - nums[i]);
                if (list.size() == n - 1) {
                    for (Integer ele : list) {
                        res.add(ele);
                    }
                    res.add(nums[i]);
                    break;
                }
            }
        }
        return res;
    }
}
```
