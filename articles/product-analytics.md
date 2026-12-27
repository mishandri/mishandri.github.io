---
layout: posts
# title: "Продуктовая аналитика"
permalink: /articles/product-analytics/
---
<h4>Продуктовая аналитика</h4>
<ul>
{% assign posts = site.categories["Продуктовая аналитика"] | sort: "date" %}
{% for post in posts %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date: "%d.%m.%Y" }}</li>
{% endfor %}
</ul>
