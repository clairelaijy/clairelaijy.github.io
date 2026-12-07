---
title: Research
permalink: /research/
---
These are evolving research interests, not established areas of expertise. Edit each theme in the `_themes/` folder.
{% assign themes = site.themes | sort: "order" %}
{% for t in themes %}
<section id="{{ t.slug }}" class="theme">
<h2>{{ t.title }}</h2>
{{ t.content | markdownify }}
<ul>{% for x in t.topics %}<li>{{ x }}</li>{% endfor %}</ul>
{% assign related = site.works | where_exp: "w", "w.themes contains t.slug" %}
{% if related.size > 0 %}<p class="meta">Related work: {% for w in related %}<a href="{{ w.url | relative_url }}">{{ w.title }}</a>{% unless forloop.last %}; {% endunless %}{% endfor %}</p>{% endif %}
</section>
{% endfor %}
