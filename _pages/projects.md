---
title: "Projects"
permalink: /projects/
layout: single
author_profile: true
classes: wide
---

Things I'm building.

<ul class="project-list">
{% assign all = site.projects | sort: "date" | reverse %}
{% for project in all %}
  <li class="project-row">
    <a class="project-row__name" href="{{ project.url | relative_url }}">{{ project.title }}</a>
    {% if project.status %}<span class="badge badge--{{ project.status }}">{{ project.status }}</span>{% endif %}
    {% if project.excerpt %}<span class="project-row__desc">{{ project.excerpt | strip_html | strip_newlines }}</span>{% endif %}
  </li>
{% endfor %}
</ul>

<style>
.project-list { list-style: none; margin: 1.5em 0 0; padding: 0; }
.project-row {
  padding: 0.7em 0;
  border-bottom: 1px solid #eee;
  font-size: 0.85em;
}
.project-row__name { font-weight: 600; font-size: 1.05em; }
.project-row__desc { display: block; color: #666; margin-top: 0.2em; max-width: 52em; }
.badge {
  font-size: 0.7em; font-weight: 400; text-transform: uppercase;
  letter-spacing: 0.05em; padding: 0.05em 0.4em; border-radius: 2px;
  margin-left: 0.5em; background: #eee; color: #666; vertical-align: 2px;
}
.badge--active   { background: #2f6f4f; color: #fff; }
.badge--shipped  { background: #3a5f8a; color: #fff; }
.badge--paused   { background: #8a6d1f; color: #fff; }
.badge--archived { background: #eee; color: #999; }
</style>
