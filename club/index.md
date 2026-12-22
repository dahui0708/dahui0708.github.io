---
layout: page
title: 동아리 활동
permalink: /club/
---

{% assign club_posts = site.posts | where_exp: "post", "post.categories contains 'Club' or post.categories contains '동아리 활동'" %}

{% for post in club_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
