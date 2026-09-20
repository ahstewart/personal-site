---
title: "Projects"
permalink: /projects/
layout: single
author_profile: true
classes: wide
---

Things I'm building.

{% assign statuses = "active|shipped|paused|archived" | split: "|" %}
{% assign labels = "In progress|Shipped|On the back burner|Archived" | split: "|" %}

{% for status in statuses %}
  {% assign group = site.projects | where: "status", status | sort: "date" | reverse %}
  {% if group.size > 0 %}
<h2 id="{{ status }}">{{ labels[forloop.index0] }}</h2>

<div class="grid__wrapper">
  {% for post in group %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>
  {% endif %}
{% endfor %}

{% assign untagged = site.projects | where_exp: "p", "p.status == nil" %}
{% if untagged.size > 0 %}
<h2 id="unsorted">Unsorted</h2>
<div class="grid__wrapper">
  {% for post in untagged %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>
{% endif %}
