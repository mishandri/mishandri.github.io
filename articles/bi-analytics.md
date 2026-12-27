---
layout: posts
# title: "BI аналитика"
permalink: /articles/bi-analytics/
---
<h4>BI аналитика</h4>
<ul>
{% assign posts = site.categories["BI аналитика"] | sort: "date" %}
{% for post in posts %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date: "%d.%m.%Y" }}</li>
{% endfor %}
</ul>
