---
title: "Ideas"
permalink: /ideas/
layout: single
author_profile: true
classes: wide
---

{% capture tagstr %}{% for idea in site.data.ideas %}{% for t in idea.tags %}{{ t }},{% endfor %}{% endfor %}{% endcapture %}
{% assign all_tags = tagstr | split: "," | uniq | sort %}
{% assign live = site.data.ideas | where_exp: "i", "i.status != 'dead'" %}

<p class="ideas-intro">
  Here's where I write down my mostly insane ideas, as they come to me. Most of
  these will never happen, which is fine &mdash; the point is that none of them
  are lost. When one gets serious it moves over to
  <a href="{{ '/projects/' | relative_url }}">projects</a>.
</p>

<div class="ideas-toolbar">
  <div class="ideas-row">
    <input type="search" id="ideas-search" placeholder="Search {{ live | size }} ideas&hellip;" autocomplete="off" aria-label="Search ideas">
    <select id="ideas-sort" aria-label="Sort ideas">
      <option value="default">Sort: as written</option>
      <option value="complexity-asc">Simplest first</option>
      <option value="complexity-desc">Hardest first</option>
      <option value="value-desc">Most valuable first</option>
      <option value="originality-desc">Most original first</option>
      <option value="title">A&ndash;Z</option>
    </select>
  </div>

  <div class="ideas-filters" id="ideas-status">
    <button class="chip is-on" data-status="all">All</button>
    <button class="chip" data-status="next">Next up</button>
    <button class="chip" data-status="brewing">Brewing</button>
    <button class="chip" data-status="raw">Raw</button>
    <button class="chip" data-status="promoted">Promoted</button>
    <button class="chip" data-status="dead">Dead</button>
  </div>

  <div class="ideas-filters" id="ideas-tags">
    {% for t in all_tags %}{% if t != "" %}<button class="chip chip--tag" data-tag="{{ t }}">{{ t }}</button>{% endif %}{% endfor %}
  </div>

  <p class="ideas-count" id="ideas-count" aria-live="polite"></p>
</div>

<ul class="ideas-list" id="ideas-list">
{% for idea in site.data.ideas %}
  {% assign status = idea.status | default: "raw" %}
  {% assign tagline = idea.tags | join: " " %}
  {% capture haystack %}{{ idea.title }} {{ idea.note }} {{ tagline }}{% endcapture %}
  <li class="idea"
      data-status="{{ status }}"
      data-tags="{{ tagline }}"
      data-title="{{ idea.title | downcase | escape }}"
      data-complexity="{{ idea.complexity }}"
      data-value="{{ idea.value }}"
      data-originality="{{ idea.originality }}"
      data-text="{{ haystack | downcase | strip_newlines | escape }}">
    <div class="idea__head">
      <span class="idea__title">
        {% if idea.project %}<a href="{{ idea.project | relative_url }}">{{ idea.title }}</a>{% else %}{{ idea.title }}{% endif %}
      </span>
      <span class="idea__status idea__status--{{ status }}">{{ status }}</span>
    </div>

    {% if idea.note %}<p class="idea__note">{{ idea.note }}</p>{% endif %}

    {% if idea.complexity or idea.value or idea.originality %}
    <div class="idea__ratings">
      {% if idea.complexity %}<span class="rating"><span class="rating__k">complexity</span> {{ idea.complexity }}</span>{% endif %}
      {% if idea.value %}<span class="rating"><span class="rating__k">value</span> {{ idea.value }}</span>{% endif %}
      {% if idea.originality %}<span class="rating"><span class="rating__k">originality</span> {{ idea.originality }}</span>{% endif %}
    </div>
    {% endif %}

    <div class="idea__meta">
      {% for t in idea.tags %}<span class="idea__tag">{{ t }}</span>{% endfor %}
      {% if idea.repo %}<a class="idea__link" href="{{ idea.repo }}">GitHub</a>{% endif %}
      {% if idea.site %}<a class="idea__link" href="{{ idea.site }}">site</a>{% endif %}
      {% if idea.link %}<a class="idea__link" href="{{ idea.link }}">source</a>{% endif %}
      {% if idea.added %}<span class="idea__date">{{ idea.added | date: "%b %Y" }}</span>{% endif %}
    </div>
  </li>
{% endfor %}
</ul>

<p class="ideas-empty" id="ideas-empty" hidden>Nothing matches that.</p>

<style>
.ideas-intro { max-width: 46em; }
.ideas-toolbar { margin: 1.5em 0 1em; }
.ideas-row { display: flex; gap: 0.5em; flex-wrap: wrap; align-items: center; }
#ideas-search { flex: 1 1 18em; max-width: 28em; padding: 0.5em 0.75em; font-size: 1em; border: 1px solid #bbb; border-radius: 4px; }
#ideas-sort { padding: 0.5em; font-size: 0.8em; border: 1px solid #bbb; border-radius: 4px; background: #fff; }
.ideas-filters { margin-top: 0.6em; display: flex; flex-wrap: wrap; gap: 0.35em; }
.chip { font-size: 0.75em; line-height: 1.6; padding: 0.15em 0.7em; border: 1px solid #ccc; border-radius: 1em; background: #fff; color: #555; cursor: pointer; font-family: inherit; }
.chip:hover { border-color: #888; color: #222; }
.chip.is-on { background: #333; border-color: #333; color: #fff; }
.chip--tag { border-style: dashed; }
.ideas-count { font-size: 0.75em; color: #777; margin: 0.8em 0 0; }
.ideas-list { list-style: none; margin: 0; padding: 0; }
.idea { padding: 0.8em 0; border-bottom: 1px solid #eee; }
.idea__head { display: flex; align-items: baseline; gap: 0.6em; flex-wrap: wrap; }
.idea__title { font-weight: 600; }
.idea__status { font-size: 0.65em; text-transform: uppercase; letter-spacing: 0.06em; padding: 0.1em 0.5em; border-radius: 2px; background: #eee; color: #666; }
.idea__status--next     { background: #2f6f4f; color: #fff; }
.idea__status--brewing  { background: #8a6d1f; color: #fff; }
.idea__status--promoted { background: #3a5f8a; color: #fff; }
.idea__status--dead     { background: #eee; color: #999; text-decoration: line-through; }
.idea__note { margin: 0.25em 0 0; font-size: 0.85em; color: #555; max-width: 52em; }
.idea__ratings { margin-top: 0.35em; display: flex; flex-wrap: wrap; gap: 0.9em; font-size: 0.7em; color: #666; }
.rating__k { color: #aaa; text-transform: uppercase; letter-spacing: 0.05em; margin-right: 0.25em; }
.idea__meta { margin-top: 0.35em; font-size: 0.7em; color: #999; display: flex; flex-wrap: wrap; gap: 0.5em; align-items: center; }
.idea__tag { background: #f4f4f4; padding: 0.1em 0.5em; border-radius: 2px; color: #777; }
.idea__date { margin-left: auto; }
</style>

<script>
(function () {
  var SCALE = {
    'low': 1, 'low-medium': 2, 'medium': 3,
    'medium-high': 4, 'high': 5, 'very high': 6
  };
  function rank(el, key) {
    var v = (el.dataset[key] || '').trim().toLowerCase();
    return SCALE[v] || 0;
  }

  var list   = document.getElementById('ideas-list');
  var items  = Array.prototype.slice.call(list.querySelectorAll('.idea'));
  var order  = items.slice();
  var search = document.getElementById('ideas-search');
  var sort   = document.getElementById('ideas-sort');
  var count  = document.getElementById('ideas-count');
  var empty  = document.getElementById('ideas-empty');
  var statusBar = document.getElementById('ideas-status');
  var tagBar    = document.getElementById('ideas-tags');

  var status = 'all';
  var tags = [];

  function applySort() {
    var mode = sort.value;
    var sorted;

    if (mode === 'title') {
      sorted = items.slice().sort(function (a, b) {
        return a.dataset.title.localeCompare(b.dataset.title);
      });
    } else if (mode !== 'default') {
      var parts = mode.split('-');
      var dir = parts.pop();
      var key = parts.join('-');
      sorted = items.slice().sort(function (a, b) {
        var ra = rank(a, key), rb = rank(b, key);
        if (ra === 0 && rb !== 0) return 1;   // unrated sink to the bottom
        if (rb === 0 && ra !== 0) return -1;
        return dir === 'asc' ? ra - rb : rb - ra;
      });
    } else {
      sorted = order.slice();
    }

    sorted.forEach(function (el) { list.appendChild(el); });
  }

  function applyFilter() {
    var q = search.value.trim().toLowerCase();
    var shown = 0;

    items.forEach(function (el) {
      var okStatus = status === 'all'
        ? el.dataset.status !== 'dead'
        : el.dataset.status === status;

      var itemTags = el.dataset.tags ? el.dataset.tags.split(' ') : [];
      var okTags = tags.every(function (t) { return itemTags.indexOf(t) !== -1; });

      var okText = q === '' || el.dataset.text.indexOf(q) !== -1;

      var show = okStatus && okTags && okText;
      el.hidden = !show;
      if (show) shown++;
    });

    empty.hidden = shown !== 0;
    var filtered = status !== 'all' || tags.length || q;
    count.textContent = filtered
      ? shown + ' of ' + items.length + ' ideas'
      : items.length + ' ideas';
  }

  statusBar.addEventListener('click', function (e) {
    var btn = e.target.closest('.chip');
    if (!btn) return;
    status = btn.dataset.status;
    statusBar.querySelectorAll('.chip').forEach(function (b) {
      b.classList.toggle('is-on', b === btn);
    });
    applyFilter();
  });

  tagBar.addEventListener('click', function (e) {
    var btn = e.target.closest('.chip');
    if (!btn) return;
    var t = btn.dataset.tag;
    var i = tags.indexOf(t);
    if (i === -1) { tags.push(t); } else { tags.splice(i, 1); }
    btn.classList.toggle('is-on', i === -1);
    applyFilter();
  });

  search.addEventListener('input', applyFilter);
  sort.addEventListener('change', applySort);
  applyFilter();
})();
</script>
