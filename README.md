# Theodore's Notes

A personal blog built with GitHub Pages and Jekyll.

## Add a blog post

Create an HTML file in `pages/` with Jekyll front matter and set `layout: blog`. The homepage automatically lists every page in that directory.

```yaml
---
layout: blog
title: Your post title
date: 2026-12-12
category: Journal
excerpt: A short description for the homepage gallery.
cover: https://example.com/image.jpg
cover_alt: A description of the image
---

Write the post content here using Markdown.
```

The shared navigation and footer live in `_includes/`, the article template is `_layouts/blog.html`, and the site styles are in `style.css`.
