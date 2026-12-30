---
layout: default
title: "Категории"
permalink: /articles_ru/
---
<h3><a href="/">← На главную</a></h3>
<p>{% include social-links.html %}</p>
{% assign ru_posts = site.posts | where_exp: "p", "p.path contains '_posts/ru/'" %}
{% assign categories = ru_posts | map: "categories" | join: "," | split: "," | uniq | sort %}
<h4>Все категории</h4>
<ul>
{% for category in categories %}
  <li>
    <a href="/articles_ru/{{ category | slugify }}/">{{ category }}</a>
  </li>
{% endfor %}
</ul>
