# Jade's Blog

[Read Blog](https://wenjin1997.github.io/) · [Archives](https://wenjin1997.github.io/archives/) · [Search](https://wenjin1997.github.io/search/) · [English](https://wenjin1997.github.io/en/) · [RSS](https://wenjin1997.github.io/index.xml)

This repository contains the source code for my personal technical blog. I use it to document my learning journey in ZK, Rust, algorithms, cryptography, and numerical analysis, organize reading notes, and share mathematical derivations and challenges encountered during hands-on implementation.

## Site Design

The blog is built with [Hugo](https://gohugo.io/), based on the [Reimu](https://github.com/D-Sketon/hugo-theme-reimu) theme, and hosted on GitHub Pages.

- The homepage supports a mix of image-based and text-only cards, with mathematical formulas rendered in both excerpts and full articles.
- Code blocks are highlighted using Chroma, and article pages feature a table of contents on the right.
- Full-text search runs entirely in the browser, with the search index generated alongside the site.

## Local Preview

I recommend using [Hugo Extended 0.158.0](https://github.com/gohugoio/hugo/releases/tag/v0.158.0) to match the deployment environment. The theme is included as a Git submodule, so make sure to clone it along with the repository.

```sh
git clone --recurse-submodules https://github.com/wenjin1997/wenjin1997.github.io.git
cd wenjin1997.github.io
hugo server
```

Open [localhost:1313](http://localhost:1313/) in your browser. If you have already cloned the repository but the theme directory is empty, run `git submodule update --init --recursive` first.

When using Hugo 0.172.3, you also need to install [Dart Sass](https://sass-lang.com/install/) and ensure it is available in your system's `PATH`.

## Writing and Customization

Pair each Chinese post (`name.md`) with an English translation (`name.en.md`) in the same directory. Keep the same relative `URL` in both files. Hugo adds the `/en/` prefix and links the translations in the language menu.

Blog posts are stored in [content/post](content/post), while images are placed in [static/img](static/img). Here is an example of the YAML front matter for a Markdown post:

```yaml
---
title: "Euler's Method"
date: 2025-01-01
categories: [Math]
tags: [Numerical Analysis]
description: "Understanding Euler's method through the iteration formula $y_{n+1}=y_n+h f(t_n,y_n)$."
---
```

If `description` is omitted, the homepage automatically extracts an excerpt from the article content. To add a cover image, specify `cover: "/img/example.jpg"`. Posts without a cover image are displayed as full-width text cards.

| Path | Purpose |
| --- | --- |
| [hugo.toml](hugo.toml) | Language, navigation, pagination, and Markdown configuration |
| [layouts](layouts) | Theme template overrides for navigation, search, friend links, and post cards |
| [static/css/post-cards.css](static/css/post-cards.css) | Card layouts and mathematical formula rendering |
| [data/vendor.yml](data/vendor.yml) | Frontend resources used by the site |
| [themes/reimu](themes/reimu) | [Reimu fork](https://github.com/wenjin1997/hugo-theme-reimu) pinned as a Git submodule |

## Deployment

The [deployment workflow](.github/workflows/deploy.yml) validates the build on pull requests. When changes are pushed to `master`, GitHub Actions builds the site and publishes the static files from `public/`.

The workflow can also be triggered manually from [GitHub Actions](https://github.com/wenjin1997/wenjin1997.github.io/actions/workflows/deploy.yml).

Make sure **Settings → Pages → Source** is set to **GitHub Actions** in the repository settings.

## Acknowledgments

Thanks to [D-Sketon](https://github.com/D-Sketon) for developing the Reimu theme, and to the [Hugo](https://github.com/gohugoio/hugo) and [KaTeX](https://github.com/KaTeX/KaTeX) communities for their contributions.

This project retains the [original template's license notice](LICENSE) and the [Reimu license notice](https://github.com/D-Sketon/hugo-theme-reimu/blob/v0.16.2/LICENSE).
