---
layout: page
title: 교내 CTF
permalink: /ctf/school/
---

{% assign school_posts = site.posts | where_exp: "post", "post.categories contains '교내 CTF'" %}
{% include study-post-list.html posts=school_posts %}