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
    <label class="ideas-perpage">
      Show
      <select id="ideas-perpage" aria-label="Rows per page">
        <option value="25">25</option>
        <option value="50">50</option>
        <option value="100">100</option>
        <option value="0">all</option>
      </select>
    </label>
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
</div>

<div class="ideas-tablewrap">
<table class="ideas-table" id="ideas-table">
  <thead>
    <tr>
      <th class="col-idea" data-sort="title" scope="col">Idea</th>
      <th class="col-desc" data-sort="none" scope="col">Description</th>
      <th class="col-tags" data-sort="none" scope="col">Tags</th>
      <th class="col-cx" data-sort="complexity" scope="col">Complexity</th>
    </tr>
  </thead>
  <tbody id="ideas-body">
  {% for idea in site.data.ideas %}
    {% assign status = idea.status | default: "raw" %}
    {% assign tagline = idea.tags | join: " " %}
    {% capture haystack %}{{ idea.title }} {{ idea.note }} {{ tagline }}{% endcapture %}
    <tr class="idea"
        data-status="{{ status }}"
        data-tags="{{ tagline }}"
        data-title="{{ idea.title | downcase | escape }}"
        data-complexity="{{ idea.complexity }}"
        data-text="{{ haystack | downcase | strip_newlines | escape }}">
      <td class="col-idea">
        {% if idea.project %}<a href="{{ idea.project | relative_url }}">{{ idea.title }}</a>{% else %}{{ idea.title }}{% endif %}
        {% if status != "raw" %}<span class="badge badge--{{ status }}">{{ status }}</span>{% endif %}
        {% if idea.site %}<a class="ext" href="{{ idea.site }}" title="Live site">&#8599;</a>{% endif %}
        {% if idea.repo %}<a class="ext" href="{{ idea.repo }}" title="GitHub">&lt;/&gt;</a>{% endif %}
      </td>
      <td class="col-desc">{{ idea.note }}</td>
      <td class="col-tags">{% for t in idea.tags %}<span class="tag">{{ t }}</span>{% endfor %}</td>
      <td class="col-cx">{{ idea.complexity }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
</div>

<p class="ideas-empty" id="ideas-empty" hidden>Nothing matches that.</p>

<div class="ideas-pager" id="ideas-pager">
  <button id="page-prev" class="chip">&larr; Prev</button>
  <span class="ideas-count" id="ideas-count"></span>
  <button id="page-next" class="chip">Next &rarr;</button>
</div>

<style>
.ideas-intro { max-width: 46em; }
.ideas-toolbar { margin: 1.5em 0 1em; }
.ideas-row { display: flex; gap: 0.75em; flex-wrap: wrap; align-items: center; }
#ideas-search { flex: 1 1 18em; max-width: 28em; padding: 0.5em 0.75em; font-size: 1em; border: 1px solid #bbb; border-radius: 4px; }
.ideas-perpage { font-size: 0.75em; color: #777; }
#ideas-perpage { padding: 0.3em; font-size: 1em; border: 1px solid #bbb; border-radius: 4px; background: #fff; }
.ideas-filters { margin-top: 0.6em; display: flex; flex-wrap: wrap; gap: 0.35em; }
.chip { font-size: 0.75em; line-height: 1.6; padding: 0.15em 0.7em; border: 1px solid #ccc; border-radius: 1em; background: #fff; color: #555; cursor: pointer; font-family: inherit; }
.chip:hover:not(:disabled) { border-color: #888; color: #222; }
.chip.is-on { background: #333; border-color: #333; color: #fff; }
.chip:disabled { opacity: 0.35; cursor: default; }
.chip--tag { border-style: dashed; }

.ideas-tablewrap { overflow-x: auto; margin-top: 1.2em; }
.ideas-table { width: 100%; border-collapse: collapse; font-size: 0.8em; margin: 0; }
.ideas-table th, .ideas-table td { text-align: left; padding: 0.55em 0.7em; vertical-align: top; border-bottom: 1px solid #eee; }
.ideas-table thead th { border-bottom: 2px solid #ddd; font-size: 0.85em; text-transform: uppercase; letter-spacing: 0.05em; color: #888; white-space: nowrap; font-weight: 600; }
.ideas-table thead th[data-sort]:not([data-sort="none"]) { cursor: pointer; user-select: none; }
.ideas-table thead th[data-sort]:not([data-sort="none"]):hover { color: #222; }
.ideas-table thead th.sorted-asc::after  { content: " \2191"; }
.ideas-table thead th.sorted-desc::after { content: " \2193"; }
.ideas-table tbody tr:hover { background: #fafafa; }
.col-idea { font-weight: 600; min-width: 14em; }
.col-desc { color: #555; font-weight: 400; }
.col-tags { white-space: nowrap; }
.col-cx   { white-space: nowrap; color: #777; font-size: 0.9em; }

.badge { font-size: 0.7em; font-weight: 400; text-transform: uppercase; letter-spacing: 0.05em; padding: 0.05em 0.4em; border-radius: 2px; margin-left: 0.4em; background: #eee; color: #666; vertical-align: 1px; }
.badge--promoted { background: #3a5f8a; color: #fff; }
.badge--next     { background: #2f6f4f; color: #fff; }
.badge--brewing  { background: #8a6d1f; color: #fff; }
.badge--dead     { background: #eee; color: #999; }
.tag { background: #f4f4f4; color: #777; font-size: 0.85em; font-weight: 400; padding: 0.05em 0.4em; border-radius: 2px; margin-right: 0.25em; }
.ext { margin-left: 0.4em; font-weight: 400; font-size: 0.85em; color: #999; text-decoration: none; }
.ext:hover { color: #222; }

.ideas-empty { color: #777; font-size: 0.85em; padding: 1.5em 0; }
.ideas-pager { display: flex; align-items: center; gap: 1em; margin-top: 1.2em; }
.ideas-count { font-size: 0.75em; color: #777; }
</style>

<script>
(function () {
  var SCALE = {
    'low': 1, 'low-medium': 2, 'medium': 3,
    'medium-high': 4, 'high': 5, 'very high': 6
  };

  var body    = document.getElementById('ideas-body');
  var rows    = Array.prototype.slice.call(body.querySelectorAll('tr.idea'));
  var natural = rows.slice();
  var search  = document.getElementById('ideas-search');
  var perPage = document.getElementById('ideas-perpage');
  var count   = document.getElementById('ideas-count');
  var empty   = document.getElementById('ideas-empty');
  var prev    = document.getElementById('page-prev');
  var next    = document.getElementById('page-next');
  var statusBar = document.getElementById('ideas-status');
  var tagBar    = document.getElementById('ideas-tags');
  var headers   = document.querySelectorAll('#ideas-table thead th[data-sort]');

  var status = 'all';
  var tags = [];
  var page = 0;
  var sortKey = null;
  var sortDir = 1;

  function matches(el) {
    var q = search.value.trim().toLowerCase();

    var okStatus = status === 'all'
      ? el.dataset.status !== 'dead'
      : el.dataset.status === status;

    var itemTags = el.dataset.tags ? el.dataset.tags.split(' ') : [];
    var okTags = tags.every(function (t) { return itemTags.indexOf(t) !== -1; });

    var okText = q === '' || el.dataset.text.indexOf(q) !== -1;

    return okStatus && okTags && okText;
  }

  function render() {
    var shown = rows.filter(matches);
    var size = parseInt(perPage.value, 10);
    var pages = size === 0 ? 1 : Math.max(1, Math.ceil(shown.length / size));

    if (page > pages - 1) page = pages - 1;
    if (page < 0) page = 0;

    var from = size === 0 ? 0 : page * size;
    var to   = size === 0 ? shown.length : from + size;

    rows.forEach(function (el) { el.hidden = true; });
    shown.slice(from, to).forEach(function (el) { el.hidden = false; });

    empty.hidden = shown.length !== 0;

    if (shown.length === 0) {
      count.textContent = '';
    } else if (size === 0 || pages === 1) {
      count.textContent = shown.length + (shown.length === rows.length ? ' ideas' : ' of ' + rows.length + ' ideas');
    } else {
      count.textContent = (from + 1) + '–' + Math.min(to, shown.length) +
                          ' of ' + shown.length + ' ideas · page ' + (page + 1) + '/' + pages;
    }

    prev.disabled = page === 0;
    next.disabled = page >= pages - 1;
    document.getElementById('ideas-pager').hidden = shown.length === 0;
  }

  function reset() { page = 0; render(); }

  function sortBy(key) {
    if (sortKey === key) {
      sortDir = -sortDir;
    } else {
      sortKey = key;
      sortDir = 1;
    }

    var sorted;
    if (key === 'title') {
      sorted = rows.slice().sort(function (a, b) {
        return sortDir * a.dataset.title.localeCompare(b.dataset.title);
      });
    } else {
      sorted = rows.slice().sort(function (a, b) {
        var ra = SCALE[(a.dataset[key] || '').trim().toLowerCase()] || 0;
        var rb = SCALE[(b.dataset[key] || '').trim().toLowerCase()] || 0;
        if (ra === 0 && rb !== 0) return 1;   // unrated sink to the bottom
        if (rb === 0 && ra !== 0) return -1;
        return sortDir * (ra - rb);
      });
    }

    sorted.forEach(function (el) { body.appendChild(el); });
    rows = sorted;

    headers.forEach(function (h) {
      h.classList.remove('sorted-asc', 'sorted-desc');
      if (h.dataset.sort === key) {
        h.classList.add(sortDir === 1 ? 'sorted-asc' : 'sorted-desc');
      }
    });

    reset();
  }

  headers.forEach(function (h) {
    if (h.dataset.sort === 'none') return;
    h.addEventListener('click', function () { sortBy(h.dataset.sort); });
  });

  statusBar.addEventListener('click', function (e) {
    var btn = e.target.closest('.chip');
    if (!btn) return;
    status = btn.dataset.status;
    statusBar.querySelectorAll('.chip').forEach(function (b) {
      b.classList.toggle('is-on', b === btn);
    });
    reset();
  });

  tagBar.addEventListener('click', function (e) {
    var btn = e.target.closest('.chip');
    if (!btn) return;
    var t = btn.dataset.tag;
    var i = tags.indexOf(t);
    if (i === -1) { tags.push(t); } else { tags.splice(i, 1); }
    btn.classList.toggle('is-on', i === -1);
    reset();
  });

  search.addEventListener('input', reset);
  perPage.addEventListener('change', reset);
  prev.addEventListener('click', function () { page--; render(); window.scrollTo(0, 0); });
  next.addEventListener('click', function () { page++; render(); window.scrollTo(0, 0); });

  render();
})();
</script>
