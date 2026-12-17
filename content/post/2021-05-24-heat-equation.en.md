---
layout:     post

title: "Solving the Heat Equation Numerically"
description: "Deriving a simple explicit finite difference scheme for the heat equation."
author: "Jade Xie"
date:       2021-05-24
published: 2021-05-24
tags:
     - Heat Equation
     - Explicit Finite Differences
     - Numerical Analysis
     - Numerical Methods for Differential Equations
     - Mathematics

categories: [ Math ]
URL: "2021/05/24/heat-equation/"
---

# A Simple Explicit Scheme
Consider the heat equation below.
$$
    \begin{cases}
        \frac{\partial u}{\partial t} =\frac{\partial ^2 u}{\partial t}  \quad 0<t<0.03,0<x<1 \\\
        u(x,0)=\sin(4\pi x) \quad 0 \le x \le 1 \\\
        u(0,t)  = 0 \quad  0 \le t \le 0.03 \\\
        u(1,t)  = 0 \quad 0 \le t \le 0.03
    \end{cases}
$$

The exact solution is $u(t,x)=e^{-(4\pi)^2t}\sin (4 \pi x),0\le t \le 0.03, 0 \le x \le 1.$

Divide the time interval into $m-1$ equal parts and the spatial interval into $n-1$ equal parts. The step sizes are $\tau=\frac{0.03}{m-1},h=\frac{1}{n-1}$.
Applying the explicit finite difference scheme gives
$$
    u_j^{i+1}=\frac{\tau}{h^2}(u_{j+1}^{i}-2u_j^i+u_{j-1}^i)+u_j^{i},
$$
Here $i=0,1,\cdots,m-1$ and $j=0,1,\cdots,n-1$.<!--more-->

# Python Implementation
The following Python code implements the scheme.

```python
# -*- coding: utf-8 -*-
"""
Created on Sun May 23 11:16:13 2021

@author: XieWenjin
"""

import math
import numpy as np
from matplotlib import pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

t = 0.03     # 时间范围
x = 1.0      # 空间范围
m = input("请输入m：")
m = int(m)
n = input("请输入n：")
n = int(n)
# m = 320        # 时间方向分为320个格子
# n = 64        # 空间方向的格子数
dt = t / (m - 1)  # 时间步长
dx = x / (n - 1)  # 空间步长
 
def generate_u(m,n):
    u = np.zeros([m,n])
    # 边界条件
    for j in range(n):
        u[0,j] = math.sin(4 * math.pi * j * dx)
    for i in range(m):
        u[i,0] = 0
        u[i,-1] = 0

    # 差分法
    for i in range(m - 1):
        for j in range(1,n - 1):
            u[i+1, j] = dt * (u[i, j + 1] + u[i, j - 1] - 2 * u[i, j]) / dx ** 2 + u[i, j]
    return u

def drawing(X,Y,Z):
    fig = plt.figure()
    ax = Axes3D(fig)
    ax.plot_surface(X, Y, Z, rstride=1, cstride=1, cmap='rainbow')
    plt.show()

def error(u,u_exact):
    err = abs(u - u_exact)
    return max(map(max, err))

X = np.arange(0, t + dt, dt) # remark:t+dt,not t
Y = np.arange(0, x + dx, dx)
X, Y = np.meshgrid(X, Y)
u_exact = np.exp(- (4*np.pi)**2*X)*np.sin(4*np.pi*Y)

u = generate_u(m,n)
u = np.transpose(u) # 注意这里是转置，而不是np.reshape(u,(n,m))

# print(m,n)
print(error(u,u_exact))

drawing(X,Y,u) # 数值解
# drawing(X,Y,u_exact) # 精确解
# drawing(X,Y,abs(u-u_exact)) # 数值解与精确解之差的绝对值
```

# Results
For $m=320,n=64$, the numerical solution $[u]$ looks like this.

![result_u.png](https://i.loli.net/2021/05/24/cMGvKnF4tpaeXAZ.png)

Here is the exact solution $u$.

![u_exact.png](https://i.loli.net/2021/05/24/eRQjX5DIwOpZyu2.png)

The next plot shows the absolute error $||u-[u]||$.

![abs_error.png](https://i.loli.net/2021/05/24/8jHizxdguJyIaNS.png)

The table compares the errors for different values of $\tau,h$.

|  $\tau$ | $h$| Error $e$| $e_i/e_{i+1}$|
|:--: |:--: |:--:|:--:|
|$\frac{1}{10}$ | $\frac{1}{10}$ |0.0428079643162558|  |
|$\frac{1}{40}$ | $\frac{1}{20}$ | 0.00951825176096948 | 4.4975|
|$\frac{1}{160}$ | $\frac{1}{40}$ | 0.00244056613219328 | 3.9000|
|$\frac{1}{640}$ | $\frac{1}{80}$ | 0.000606385251482932 | 4.0248|
|$\frac{1}{2560}$ | $\frac{1}{160}$ | 0.000151362159712509 | 4.0062|

The error for this scheme satisfies $||[u]^k-u^k||=O(\tau + h^2)$. Let $e_i=C \times (\tau_i + h_i^2)$.
Setting $\tau_{i+1}=\frac{1}{4} \tau_i$ and $h_{i+1}=\frac{1}{2}h_i$ gives $\frac{e_i}{e_{i+1}}
=4$. This agrees with the table and confirms the expected order of accuracy, $O(\tau + h^2)$.
