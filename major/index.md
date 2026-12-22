---
layout: page
title: 전공
permalink: /major/
---

{% assign major_posts = site.posts | where_exp: "post", "post.categories contains '전공' or post.sections contains '전공'" %}

{% for post in major_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
