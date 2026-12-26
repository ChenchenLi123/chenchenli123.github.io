---
layout: archive
title: "Sitemap"
description: "My academic profile, research, and selected publications."
permalink: /sitemap/
sitemap: false
---

<ul>
  {% for item in site.data.navigation.main %}
    <li><a href="{{ item.url | relative_url }}">{{ item.title }}</a></li>
  {% endfor %}
</ul>
