---
title: Selected Works
permalink: /works/
---
{% assign works = site.works | sort: "date" | reverse %}
{% for work in works %}
  {% include work-entry.html work=work %}
{% endfor %}
