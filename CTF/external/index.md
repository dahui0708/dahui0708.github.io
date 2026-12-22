---
layout: page
title: 교외 CTF
permalink: /ctf/external/
---

{% assign external_posts = site.posts | where_exp: "post", "post.categories contains '교외 CTF'" %}

{% if external_posts.size == 0 %}아직 게시글이 없습니다.{% endif %}

{% for post in external_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
