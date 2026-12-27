---
layout: default
title: "Категории"
permalink: /articles_ru/
---
<h3><a href="/">← На главную</a></h3>
<p>
  <a href="https://github.com/mishandri">
    <img src="https://img.shields.io/badge/GitHub-mishandri-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
  <a href="https://linkedin.com/in/mikhail-kolchar">
    <img src="https://img.shields.io/badge/LinkedIn-Mikhail_Kolchar-0077B5?style=for-the-badge&logo=linkedin" alt="LinkedIn">
  </a>
  <a href="https://t.me/hexmikhail">
    <img src="https://img.shields.io/badge/Telegram-hexmikhail-26A5E4?style=for-the-badge&logo=telegram" alt="Telegram">
  </a>
  <a href="https://t.me/nullpp">
    <img src="https://img.shields.io/badge/Telegram-null++-26A5E4?style=for-the-badge&logo=telegram" alt="Telegram null++">
  </a>
  <a href="https://vk.ru/nullpp">
    <img src="https://img.shields.io/badge/VK-null++-26A5E4?style=for-the-badge&logo=vk" alt="VK">
  </a>
  <a href="https://career.habr.com/mishandri">
    <img src="https://img.shields.io/badge/Habr_Career-Mikhail_Kolchar-77A2B6?style=for-the-badge&logo=habr" alt="Habr Career">
  </a>
  <a href="https://datalens.yandex/6eiukr5xyukyr">
    <img src="https://img.shields.io/badge/DataLens-Portfolio-FF7800?style=for-the-badge&logo=yandex" alt="DataLens">
  </a>
</p>
{% assign posts = site.posts | where_exp: "p", "p.path contains 'articles_ru/'" %}
{% assign categories = posts | map: "categories" | join: "," | split: "," | uniq | sort %}
<h4>Все категории</h4>
<ul>
{% for category in site.categories %}
  <li>
    <a href="/articles_ru/{{ category[0] | slugify }}/">{{ category[0] }}</a>
  </li>
{% endfor %}
</ul>
