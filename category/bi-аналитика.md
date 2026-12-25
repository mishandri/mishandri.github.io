---
layout: post
# title: "BI аналитика"
permalink: /category/bi-аналитика/
---
<ul>
{% for post in site.categories["BI аналитика"] | sort: "date" | reverse %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> • {{ post.date | date: "%d.%m.%Y" }}</li>
{% endfor %}
</ul>