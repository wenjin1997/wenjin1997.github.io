---
layout:     post

title: "Rendering Math in VuePress"
description: "How to add math support to a VuePress blog."
author: "Jade Xie"
date:       2022-03-09
published: 2022-03-09
tags:
     - Blogging
     - Mathematical Notation
     - vuepress

categories: [ Tech ]
URL: "2022/03/09/mathEquationBlog/"
---

I followed this [guide to setting up math in vuepress-theme-reco](https://www.1024sou.com/article/642755.html).
## Steps

1. Go to the root of the blog and install the dependencies.
```
npm i markdown-it-texmath
```
2. Install `markdown-it`.

```
npm install markdown-it --save
```

3. Install `katex`.

```
npm install katex
```

4. Edit `.vuepress/config.js`.

```javascript
markdown: {
lineNumbers: true,
anchor: { permalink: false },
toc: {includeLevel: [1,2]},
extendMarkdown: md => {
md.use(require('markdown-it-texmath'))
}
```

Add the following code to `head`.

```javascript
['link', {"rel":'stylesheet', "href":'https://cdn.jsdelivr.net/npm/katex@0.15.1/dist/katex.min.css'}],
['link', {"rel":'stylesheet', "href":'https://gitcdn.xyz/cdn/goessner/markdown-it-texmath/master/texmath.css'}],
['script', {"src": 'https://github.com/markdown-it/markdown-it/blob/master/bin/markdown-it.js'}],
['script', {"src": 'https://gitcdn.xyz/cdn/goessner/markdown-it-texmath/master/texmath.js'}],
['script', {"src": 'https://cdn.jsdelivr.net/npm/katex@0.15.1/dist/katex.min.js'}]
```

5. Commit your changes and you’re done.
