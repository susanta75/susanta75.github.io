---
layout: default
permalink: /blog/
title: Paper Notes
nav: true
nav_order: 3
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 10
  sort_field: date
  sort_reverse: true
  trail:
    before: 1 # The number of links before the current page
    after: 3 # The number of links after the current page
---

<!--
  Paper notes index. Each note is a Markdown file in _posts/.
  To write a new one, copy _drafts/paper-note-template.md (see README.md).
  The URL stays /blog/ because the theme's tag and year links are built on that path.
-->

<div class="post">

<div class="header-bar">
<h1>{{ site.blog_name }}</h1>
<h2>{{ site.blog_description }}</h2>
</div>

{% if site.posts.size == 0 %}

<p style="text-align: center; color: var(--global-text-color-light); margin: 3rem 0;">
The first paper notes are on their way. Check back soon.
</p>

{% else %}

{% assign sorted_tags = site.tags | sort %}
{% if sorted_tags.size > 0 %}
<div class="tag-category-list">
<ul class="p-0 m-0">
{% for tag in sorted_tags %}
<li><i class="fa-solid fa-hashtag fa-sm"></i> <a href="{{ tag[0] | slugify | prepend: '/blog/tag/' | relative_url }}">{{ tag[0] }}</a></li>
{% unless forloop.last %}<p>&bull;</p>{% endunless %}
{% endfor %}
</ul>
</div>
{% endif %}

<ul class="post-list">
{% for post in paginator.posts %}
{% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
{% assign year = post.date | date: "%Y" %}
<li>
<h3><a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
{% if post.paper.title %}
<p class="post-meta" style="margin-bottom: 0.3rem;"><i class="fa-regular fa-file-lines fa-sm"></i>&nbsp; {{ post.paper.title }}{% if post.paper.venue %} &middot; <em>{{ post.paper.venue }}</em>{% endif %}</p>
{% endif %}
{% if post.description %}<p>{{ post.description }}</p>{% endif %}
<p class="post-meta">{{ read_time }} min read &nbsp; &middot; &nbsp; {{ post.date | date: '%B %d, %Y' }}</p>
<p class="post-tags">
<a href="{{ year | prepend: '/blog/' | relative_url }}"><i class="fa-solid fa-calendar fa-sm"></i> {{ year }}</a>
{% for tag in post.tags %}
&nbsp; <a href="{{ tag | slugify | prepend: '/blog/tag/' | relative_url }}"><i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}</a>
{% endfor %}
</p>
</li>
{% endfor %}
</ul>

{% include pagination.liquid %}

{% endif %}

</div>
