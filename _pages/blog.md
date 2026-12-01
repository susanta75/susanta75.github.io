---
layout: default
permalink: /blog/
title: Blog
nav: true
nav_order: 3
---

<!--
  Blog index: paper summaries, research notes and experiences.
  Each post is a Markdown file in _posts/ (templates in _drafts/, see README.md).
  Categories and their filter buttons come from _data/blog_categories.yml.
  The URL stays /blog/ because the theme builds tag and year links on that path.
-->

{% include blog-styles.liquid %}

<div class="post">

<header class="blog-index__header">
<h1>{{ site.blog_name }}</h1>
<p>{{ site.blog_description }}</p>
</header>

{% if site.posts.size == 0 %}

<p class="blog-empty">The first posts are on their way. Check back soon.</p>

{% else %}

<nav class="blog-filter" aria-label="Filter posts by category">
<button type="button" class="is-active" data-filter="all">All</button>
{% for c in site.data.blog_categories %}
<button type="button" data-filter="{{ c.slug }}">{{ c.label }}</button>
{% endfor %}
</nav>

<div class="blog-list">
{% for post in site.posts %}
{% assign cat_slug = post.categories | first %}
{% assign cat = site.data.blog_categories | where: 'slug', cat_slug | first %}
{% assign read_time = post.content | strip_html | number_of_words | divided_by: 200 | plus: 1 %}
{% assign author = post.author %}
{% unless author %}{% assign author = site.first_name | append: ' ' | append: site.last_name %}{% endunless %}
<article class="blog-entry" data-category="{{ cat_slug }}">
{% if cat %}<span class="blog-cat">{{ cat.label }}</span>{% endif %}
<h2 class="blog-entry__title">{{ post.title | escape }}</h2>
{% if post.paper.title %}<p class="blog-entry__paper"><i class="fa-regular fa-file-lines fa-sm"></i>&nbsp; {{ post.paper.title | escape }}{% if post.paper.venue %} &middot; <em>{{ post.paper.venue | escape }}</em>{% endif %}</p>{% endif %}
<p class="blog-entry__summary">{% if post.description %}{{ post.description | escape }}{% else %}{{ post.excerpt | strip_html | truncatewords: 45 }}{% endif %}</p>
<footer class="blog-entry__meta">{{ post.date | date: '%B %-d, %Y' }} &middot; {{ read_time }} min read &middot; {{ author }}</footer>
<a class="blog-entry__link" href="{{ post.url | relative_url }}" aria-label="{{ post.title | escape }}"></a>
</article>
{% endfor %}
</div>

<p class="blog-empty" id="blog-empty-filter" hidden>No posts in this category yet.</p>

<script>
  (function () {
    var buttons = document.querySelectorAll(".blog-filter button");
    var entries = document.querySelectorAll(".blog-entry");
    var empty = document.getElementById("blog-empty-filter");
    function apply(filter) {
      var shown = 0;
      entries.forEach(function (e) {
        var match = filter === "all" || e.getAttribute("data-category") === filter;
        e.style.display = match ? "" : "none";
        if (match) shown++;
      });
      buttons.forEach(function (b) {
        b.classList.toggle("is-active", b.getAttribute("data-filter") === filter);
      });
      empty.hidden = shown > 0;
    }
    buttons.forEach(function (b) {
      b.addEventListener("click", function () {
        var f = b.getAttribute("data-filter");
        history.replaceState(null, "", f === "all" ? location.pathname : "#" + f);
        apply(f);
      });
    });
    var initial = location.hash.slice(1);
    if (initial && document.querySelector('.blog-filter button[data-filter="' + initial + '"]')) apply(initial);
  })();
</script>

{% endif %}

</div>
