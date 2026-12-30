---
layout: default
title: "Category"
permalink: /articles/
---
<h3><a href="/">← Main</a></h3>
<p>{% include social-links.html %}</p>
{% assign en_posts = site.posts | where_exp: "p", "p.path contains '_posts/en/'" %}
{% assign categories = en_posts | map: "categories" | join: "," | split: "," | uniq | sort %}
<h4>Categories</h4>
<ul>
{% for category in categories %}
  <li>
    <a href="/articles/{{ category | slugify }}/">{{ category }}</a>
  </li>
{% endfor %}
</ul>
