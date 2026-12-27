---
layout: posts
# title: "Аналитика данных"
permalink: /articles/data-analytics/
---
<h4>Аналитика данных</h4>
<ul>
{% assign posts = site.categories["Аналитика данных"] | sort: "date" %}
{% for post in posts %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date: "%d.%m.%Y" }}</li>
{% endfor %}
</ul>
