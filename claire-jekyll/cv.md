---
title: Curriculum Vitae
permalink: /cv/
---
Last updated: {{ site.cv_updated | date: "%B %-d, %Y" }}{% if site.cv_pdf %}. [Download PDF]({{ site.cv_pdf | relative_url }}){% endif %}

## Education
**University of California, Los Angeles.** B.A., Political Science, expected 2027. GPA 4.0.
**Irvine Valley College.** Three Associate in Arts degrees (Humanities; Social and Behavioral Sciences; Liberal Arts), May 2026. Honors Program, *Summa cum laude*.

## Research interests
Migration, citizenship and identity; Chinese politics and society; political economy and international relations; technology, policy and society.

## Selected academic projects
{% assign ws = site.works | sort: "date" | reverse %}{% for w in ws %}- **[{{ w.title }}]({{ w.url | relative_url }})** ({{ w.kind }}, {{ w.completed }}). {{ w.context }}
{% endfor %}
## Honors and awards
- Summa cum laude, Irvine Valley College Honors Program, May 2026

## Internships
**Economic Data Intern / Data Entry Clerk**, MKI Enterprise Group Inc., Corona, CA. August to November 2025.
- Prepared payment journal entries and payroll records and verified supplier payments against purchase orders.
- Supported external audits and maintained order, inventory, payment and customer records in an ERP system.
- Recorded customs duties and coordinated shipping documentation with China-based colleagues.

**Accounting Assistant Intern**, Guangxi Ruiyao Information Technology Co., Ltd., Nanning, China. January to February 2023.
- Compared invoices with bank statements and organized financial documents for accounting staff review.

## Research methods and technical skills
Academic writing; literature review; policy analysis; comparative analysis; research design; data analysis and visualization. Developing Python and quantitative methods.

## Languages
Mandarin Chinese and Cantonese (native); English (professional).
