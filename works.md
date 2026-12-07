---
title: Selected Works
permalink: /works/
---
Each item is labeled by type.
{% assign ws = site.works | sort: "date" | reverse %}
{% for w in ws %}
<article class="entry">
<h2><a href="{{ w.url | relative_url }}">{{ w.title }}</a></h2>
<p class="meta">{{ w.kind }}, {{ w.completed }}</p>
<p>{{ w.abstract }}</p>
</article>
{% endfor %}
