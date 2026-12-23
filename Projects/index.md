---
layout: page
title: 프로젝트
permalink: /projects/
---

{% assign project_posts = site.posts | where_exp: "post", "post.categories contains 'Projects' or post.categories contains '프로젝트'" %}
{% include study-post-list.html posts=project_posts %}