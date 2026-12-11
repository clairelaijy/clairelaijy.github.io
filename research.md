---
title: Research
permalink: /research/
---
My research interests center on migration, institutions, and social change.

{% assign themes = site.themes | sort: "order" %}
{% for theme in themes %}
<h2 id="{{ theme.slug }}">{{ theme.title }}</h2>
{{ theme.content | markdownify }}
{% if theme.related_work %}
{% assign work = site.works | where: "slug", theme.related_work | first %}
{% if work %}
<p>Related work: <a href="{{ work.url | relative_url }}">{{ work.title }}</a></p>
{% endif %}
{% endif %}
{% endfor %}
