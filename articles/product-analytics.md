---
layout: posts
# title: "Продуктовая аналитика"
permalink: /articles/product-analytics/
---
<h4>Product analytics</h4>
<ul>
{% assign posts = site.categories["Product analytics"] | sort: "date" %}
{% for post in posts %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date: "%d.%m.%Y" }}</li>
{% endfor %}
</ul>
