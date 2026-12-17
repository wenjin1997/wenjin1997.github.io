---
layout:     post

title: "Sorting Algorithms"
description: "A review of classic sorting algorithms."
author: "Jade Xie"
date:       2022-04-30
published: 2022-04-30
tags:
     - Java
     - Algorithms
     - Sorting

categories: [ Tech ]
URL: "2022/04/30/sortAlgorithms"
---
See [Ten Classic Sorting Algorithms](https://www.runoob.com/w3cnote/ten-sorting-algorithm.html).

![](/img/2022-04-30-sortAlgorithms/sort.png)

![](/img/2022-04-30-sortAlgorithms/sort-2.png)
## Bubble Sort
```java
public class BubbleSort {
    public int[] sort(int[] sourceArray) {
        // 对 arr 进行拷贝，不改变参数内容
        int[] arr = Arrays.copyOf(sourceArray, sourceArray.length);

        for (int i = 1; i < arr.length; i++) {
            // 设定一个标记，若为 true，则表示此次循环没有进行交换，也就是待排序列已经有序，排序已经完成
            boolean flag = true;

            for (int j = 0; j < arr.length - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;

                    flag = false;
                }
            }

            if (flag) {
                break;
            }
        }
        return arr;
    }
}
```
## Selection Sort
```java
public class Selection {
    public static void sort(Comparable[] a) {
        // 将 a[] 按升序排列
        int N = a.length;
        for (int i = 0; i < N; i++) {
            // 将 a[i] 和 a[i + 1 ... N] 中最小的元素交换
            int min = i;    // 最小元素的索引
            for (int j = i + 1; j < N; j++) {
                if (less(a[j], a[min])) min = j;  // 找到a[i+1,...,N]中最小的元素
            }
            exch(a, i, min);
        }
    }
}
```
## Insertion Sort
```java
public class Insertion {
    public static void sort(Comparable[] a) {
        // 将 a[] 按升序排列
        int N = a.length;
        for (int i = 1; i < N; i++) {
            // 将 a[i] 插入到 a[i - 1]、a[i - 2]、a[i - 3]...之中
            // less(a[j], a[j - 1])，是如果 a[j] 比 a[j - 1] 小
            for (int j = i;  j > 0 && less(a[j], a[j - 1]); j--) {
                exch(a, j, j - 1);
            }
        }
    }
}
```
## Shellsort
Shellsort sorts elements spaced h positions apart. Its efficiency comes from balancing the size of the subsequences against how nearly sorted they are.

```java
public class Shell {
    public static void sort(Comparable[] a) {
        // 将 a[] 按升序排列
        int N = a.length;
        int h = 1;
        while (h < N/3) h = 3 * h + 1; // 1, 4, 13, 40, 121, 364, 1093, ...
        while (h >= 1) {
            // 将数组变为 h 有序
            for (int i = h; i < N; i++) {
                // 将 a[i] 插入到 a[i - h], a[i - 2 * h], a[i - 3 * h]...之中
                for (int j = i; j >= h && less(a[j], a[j - h]) ; j -= h) {
                    exch(a, j, j - h);
                }
                h = h / 3;
            }
        }
    }
}
```
## Merge Sort
Merge sort recursively sorts two halves and merges them into one sorted array. The recursive calls happen before the merge.

An abstraction for merging in place
```java
public static void merge(Comparable[] a, int lo, int mid, int hi) {
    // 将a[lo,...,mid]和a[mid + 1,...,hi]归并
    int i = lo, j = mid + 1;
    for (int k = lo; k <= hi; k++) { // 将a[lo,...,hi]复制到aux[lo,...,hi]
        aux[k] = a[k];
    }
    for (int k = lo; k <= hi; k++) { // 归并回到a[lo,...,hi]
        if (i > mid)                    a[k] = aux[j++];
        else if (j > hi)                a[k] = aux[i++];
        else if (less(aux[j], aux[i]))  a[k] = aux[j++];
        else                            a[k] = aux[i++];
    }
}
```
Top-down merge sort
```java
public class Merge {
    private static Comparable[] aux; // 归并所需的辅助数组
    public static void sort(Comparable[] a) {
        aux = new Comparable[a.length]; // 一次性分配空间
        sort(a, 0, a.length - 1);
    }
    private static void sort(Comparable[] a, int lo, int hi) { // 将数组a[lo,...,hi]排序
        if (hi <= lo) return;
        int mid = lo + (hi - lo) / 2;
        sort(a, lo, mid);       // 将左半边排序
        sort(a, mid + 1, hi);   // 将右半边排序
        merge(a, lo, mid, hi);  // 归并结果
    }
}
```
## Quicksort
Quicksort partitions the array so that once both halves are sorted, the entire array is in order. The recursive calls happen after partitioning.

The partition function returns an index `j` such that `a[lo...j-1] <= a[j] <= a[j+1...hi]`. After shuffling, choose `a[lo]` as the pivot. Scan from the left until you find a value at least as large as the pivot, then from the right until you find one no larger. Swap the two values and continue. Everything to the left of `i` is at most the pivot, and everything to the right of `j` is at least the pivot. When the pointers meet or cross, swap `a[lo]` with `a[j]` and return `j`.

```java
private static int partition(Comparable[] a, int lo, int hi) {
    // 将数组切分为 a[lo,...,i - 1], a[i], a[i + 1,...,hi]
    int i = lo, j = hi + 1; // 左右扫描指针
    Comparable v = a[lo];   // 切分元素
    while (true) {
        // 扫描左右，检查扫描是否结束并交换元素
        while (less(a[++i], v)) if (i == hi) break;
        while (less(v, a[--j])) if (j == lo) break;
        if (i >= j) break;
        exch(a, i, j);
    }
    exch(a, lo, j); // 将 v = a[j] 放入正确的位置
    return j;
}
```
Quicksort implementation
```java
public class Quick {
    public static void sort(Comparable[] a) {
        StdRandom.shuffle(a); // 消除对输入的依赖
        sort(a, 0, a.length - 1);
    }
    private static void sort(Comparable[] a, int lo, int hi) {
        if (hi <= lo) return;
        int j = partition(a, lo, hi);  // 即切分算法
        sort(a, lo, j - 1); // 将左半部分 a[lo,...,j - 1]排序
        sort(a, j + 1, hi); // 将右半部分 a[j + 1,...,hi]排序
    }
}
```
Three-way partitioning maintains three pointers. The pointer `lt` marks the end of the region `a[lo,...,lt-1]` containing values smaller than `v`. The pointer `gt` bounds the region `a[gt+1,..,hi]` containing values larger than `v`. The pointer `i` separates the equal elements in `a[lt,...,i-1]` from the unexamined elements.

Quicksort with three-way partitioning
```java
public class Quick3way {
    private static void sort(Comparable[] a, int lo, int hi) {
        if (hi <= lo) return;
        int lt = lo, i = lo + 1, gt = hi;
        Comparable v = a[lo];
        while (i <= gt) {
            int cmp = a[i].compareTo(v);
            if      (cmp < 0) exch(a, lt++, i++);
            else if (cmp > 0) exch(a, i, gt--);
            else              i++;
        } // 现在 a[lo,...,lt-1] < v = a[lt,...,gt] < a[gt+1,...,hi] 成立
        sort(a, lo, lt - 1);
        sort(a, gt + 1, hi);
    }
}
```
Related LeetCode problem
* [75. Sort Colors](https://leetcode-cn.com/problems/sort-colors/)




## Sorting Practice on LeetCode
* [912. Sort an Array](https://leetcode-cn.com/problems/sort-an-array/)
