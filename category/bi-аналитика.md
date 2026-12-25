---
layout: post
# title: "BI аналитика"
permalink: /category/bi-аналитика/
---
<ul>
{% for post in site.categories["BI аналитика"] %}
  <li>{{ post.date | date: "%Y-%m-%d" }} • <a href="{{ post.url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>