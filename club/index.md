---
layout: page
title: 동아리 활동
permalink: /club/
---

{% assign club_posts = site.posts | where_exp: "post", "post.categories contains 'Club' or post.categories contains '동아리 활동'" %}
{% include study-post-list.html posts=club_posts %}