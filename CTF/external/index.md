---
layout: page
title: 교외 CTF
permalink: /ctf/external/
---

{% assign external_posts = site.posts | where_exp: "post", "post.categories contains '교외 CTF'" %}
{% include study-post-list.html posts=external_posts %}