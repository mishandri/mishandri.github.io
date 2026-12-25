---
layout: default
title: "Категории"
permalink: /category/
---

<h3><a href="/">← На главную</a> | <a href="/category/">Все категории</a></h3>
<ul>
{% for category in site.categories %}
  <li>
    <a href="/category/{{ category[0] | slugify }}/">{{ category[0] }}</a>
  </li>
{% endfor %}
</ul>