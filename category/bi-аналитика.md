---
layout: post
# title: "BI аналитика"
permalink: /category/bi-аналитика/
---
<ul>
{% assign posts = site.categories["Продуктовая аналитика"] | sort: "date" %}
{% for post in posts %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date: "%d.%m.%Y" }}</li>
{% endfor %}
</ul>