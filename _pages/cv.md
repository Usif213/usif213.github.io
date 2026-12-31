---
layout: page
title: CV
permalink: /cv/
nav: true
nav_order: 3
---

<!-- The content of this page comes from _data/cv.yml. The PDF is assets/pdf/Youssef_Abdelmoneim_CV.pdf -->

<p><a href="{{ '/assets/pdf/Youssef_Abdelmoneim_CV.pdf' | relative_url }}">Download as PDF</a></p>

{% for section in site.data.cv.cv.sections %}

<h2>{{ section[0] }}</h2>
{% for e in section[1] %}
<div class="cv-entry">
{% if e.label %}
<strong>{{ e.label }}:</strong> {{ e.details }}
{% else %}
{% assign start = e.start_date | default: e.date | append: '' %}
{% assign end = e.end_date | append: '' %}
{% if start.size == 7 %}{% assign start = start | append: '-01' | date: '%b %Y' %}{% endif %}
{% if end.size == 7 and end != 'present' %}{% assign end = end | append: '-01' | date: '%b %Y' %}{% endif %}
{% capture when %}{{ start }}{% if end != '' %} – {{ end }}{% endif %}{% endcapture %}
<div class="cv-head"><strong>{{ e.position | default: e.institution | default: e.name }}</strong><span class="cv-when">{{ when }}</span></div>
<div class="cv-sub">{% if e.company %}{{ e.company }}{% elsif e.degree %}{{ e.degree }}, {{ e.area }}{% elsif e.area %}{{ e.area }}{% elsif e.summary %}{{ e.summary }}{% endif %}{% if e.location %}{% if e.company or e.area or e.summary %} · {% endif %}{{ e.location }}{% endif %}</div>
{% if e.highlights %}<ul>{% for h in e.highlights %}<li>{{ h }}</li>{% endfor %}</ul>{% endif %}
{% endif %}
</div>
{% endfor %}
{% endfor %}
