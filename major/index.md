---
layout: page
title: 전공
permalink: /major/
---

{% assign major_posts = site.posts | where_exp: "post", "post.categories contains '전공' or post.sections contains '전공'" %}
{% include study-post-list.html posts=major_posts %}