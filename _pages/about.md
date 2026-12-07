---
permalink: /
title: "Projects"
layout: archive
redirect_from:
  - /about/
  - /about.html
---

{% for post in site.portfolio %}
  {% include archive-single.html %}
{% endfor %}
