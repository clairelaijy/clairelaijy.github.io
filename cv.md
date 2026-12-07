---
title: Curriculum Vitae
permalink: /cv/
---

Last updated: {{ site.cv_updated | date: "%B %-d, %Y" }}{% if site.cv_pdf %}. [Download PDF]({{ site.cv_pdf | relative_url }}){% endif %}

{% if site.cv_pdf %}
<iframe src="{{ site.cv_pdf | relative_url }}#view=FitH" title="Jiaying Lai CV (PDF)" style="width:100%; aspect-ratio:8.5/11; border:1px solid #ccc; border-radius:4px;">
  <p><a href="{{ site.cv_pdf | relative_url }}">Download the CV (PDF)</a></p>
</iframe>
{% endif %}
