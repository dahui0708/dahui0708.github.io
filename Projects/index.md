---
layout: page
title: 프로젝트
permalink: /projects/
---

{% assign project_posts = site.posts | where_exp: "post", "post.categories contains 'Projects' or post.categories contains '프로젝트'" %}

{% for post in project_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%Y-%m-%d" }}
{% endfor %}
