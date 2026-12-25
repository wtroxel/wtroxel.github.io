---
layout: page
title: Blog Archive
---

{% for category in site.categories %}
  <h3>{{ category[0] | capitalize }}</h3>
  <ul>
    {% assign posts = category[1] | sort: 'date' | reverse %}
    {% for post in posts %}
      <li>
        <a href="{{ post.url | relative_url }}">
          {{ post.date | date: "%B %Y" }} - {{ post.title }}
        </a>
      </li>
    {% endfor %}
  </ul>
{% endfor %}

