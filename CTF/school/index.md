---
layout: page
title: 교내 CTF
permalink: /ctf/school/
---

{% assign school_posts = site.posts | where_exp: "post", "post.categories contains '교내 CTF'" %}

{% if school_posts.size == 0 %}아직 게시글이 없습니다.{% endif %}

{% for post in school_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
