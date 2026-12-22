---
title: "CV"
permalink: /cv/
layout: single
author_profile: true
toc: true
toc_sticky: true
published: false
---

{% assign cv = site.data.cv %}

{% if cv.pdf %}
<p class="cv-download">
  <a class="btn btn--primary" href="{{ cv.pdf | relative_url }}">
    <i class="fas fa-file-pdf"></i> Download PDF
  </a>
  {% if cv.updated %}<span class="cv-entry__dates">Updated {{ cv.updated }}</span>{% endif %}
</p>
{% endif %}

{% if cv.summary %}<p class="cv-summary">{{ cv.summary }}</p>{% endif %}

{% if cv.experience %}
## Experience

{% for job in cv.experience %}
<div class="cv-entry">
  <div class="cv-entry__head">
    <span class="cv-entry__role">{{ job.role }}</span>
    <span class="cv-entry__dates">{% if job.start %}{{ job.start }} &ndash; {% endif %}{{ job.end | default: "Present" }}</span>
  </div>
  <div class="cv-entry__sub">
    {% if job.org_url %}<a href="{{ job.org_url }}">{{ job.org }}</a>{% else %}{{ job.org }}{% endif %}{% if job.location %} &middot; {{ job.location }}{% endif %}
  </div>
  {% if job.bullets %}
  <ul class="cv-entry__bullets">
    {% for b in job.bullets %}<li>{{ b }}</li>{% endfor %}
  </ul>
  {% endif %}
</div>
{% endfor %}
{% endif %}

{% if cv.research %}
## Research

{% for job in cv.research %}
<div class="cv-entry">
  <div class="cv-entry__head">
    <span class="cv-entry__role">{{ job.role }}</span>
    <span class="cv-entry__dates">{% if job.start %}{{ job.start }} &ndash; {% endif %}{{ job.end }}</span>
  </div>
  <div class="cv-entry__sub">
    {% if job.org_url %}<a href="{{ job.org_url }}">{{ job.org }}</a>{% else %}{{ job.org }}{% endif %}{% if job.location %} &middot; {{ job.location }}{% endif %}
  </div>
  {% if job.bullets %}
  <ul class="cv-entry__bullets">
    {% for b in job.bullets %}<li>{{ b }}</li>{% endfor %}
  </ul>
  {% endif %}
</div>
{% endfor %}
{% endif %}

{% if cv.education %}
## Education

{% for ed in cv.education %}
<div class="cv-entry">
  <div class="cv-entry__head">
    <span class="cv-entry__role">{{ ed.degree }}</span>
    <span class="cv-entry__dates">{% if ed.start and ed.start != "" %}{{ ed.start }} &ndash; {% endif %}{{ ed.end }}</span>
  </div>
  <div class="cv-entry__sub">{{ ed.org }}{% if ed.location %} &middot; {{ ed.location }}{% endif %}</div>
  {% if ed.note %}<p class="cv-entry__note">{{ ed.note }}</p>{% endif %}
</div>
{% endfor %}
{% endif %}

{% if cv.skills %}
## Skills

<dl class="cv-skills">
{% for s in cv.skills %}
  <dt>{{ s.group }}</dt>
  <dd>{{ s.items | join: " &middot; " }}</dd>
{% endfor %}
</dl>
{% endif %}

{% if cv.certifications %}
## Certifications

<ul class="cv-plain">
{% for c in cv.certifications %}
  <li>{{ c.title }}{% if c.org %}, {{ c.org }}{% endif %}<span class="cv-entry__dates"> {{ c.year }}</span></li>
{% endfor %}
</ul>
{% endif %}

{% if cv.publications %}
## Publications

<ul class="cv-plain">
{% for p in cv.publications %}
  <li>{% if p.url %}<a href="{{ p.url }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}<span class="cv-entry__dates"> {{ p.venue }}</span></li>
{% endfor %}
</ul>
{% endif %}

{% if cv.talks %}
## Talks

<ul class="cv-plain">
{% for t in cv.talks %}
  <li>{% if t.url %}<a href="{{ t.url }}">{{ t.title }}</a>{% else %}{{ t.title }}{% endif %}<span class="cv-entry__dates"> {{ t.venue }}</span></li>
{% endfor %}
</ul>
{% endif %}

## Selected projects

<ul class="cv-plain">
{% assign shown = site.projects | where_exp: "p", "p.status != 'archived'" | sort: "date" | reverse %}
{% for project in shown limit: 5 %}
  <li><a href="{{ project.url | relative_url }}">{{ project.title }}</a> &mdash; {{ project.excerpt | strip_html | strip_newlines }}</li>
{% endfor %}
</ul>

<style>
.cv-download { margin-bottom: 1.5em; display: flex; align-items: center; gap: 1em; flex-wrap: wrap; }
.cv-summary { max-width: 46em; }
.cv-entry { margin-bottom: 1.4em; }
.cv-entry__head { display: flex; justify-content: space-between; align-items: baseline; gap: 1em; flex-wrap: wrap; }
.cv-entry__role { font-weight: 600; }
.cv-entry__dates { font-size: 0.75em; color: #999; white-space: nowrap; }
.cv-entry__sub { font-size: 0.85em; color: #666; }
.cv-entry__note { font-size: 0.85em; color: #666; margin: 0.3em 0 0; }
.cv-entry__bullets { margin: 0.45em 0 0; font-size: 0.85em; }
.cv-skills { font-size: 0.9em; }
.cv-skills dt { font-weight: 600; }
.cv-skills dd { margin: 0 0 0.6em; color: #555; }
.cv-plain { font-size: 0.9em; }

@media print {
  .page__share, .page__meta, .sidebar, .masthead, .page__footer,
  .toc, .cv-download, .author__urls-wrapper { display: none !important; }
  .page { width: 100% !important; padding: 0 !important; float: none !important; }
}
</style>
