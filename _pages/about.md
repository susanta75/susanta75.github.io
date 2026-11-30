---
layout: about
title: About
permalink: /
subtitle: PhD Student &middot; <a href="https://www.traillab.in/">Tr²AIL Lab</a> &middot; Department of CSE, <a href="https://www.iitkgp.ac.in/">IIT Kharagpur</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Tr²AIL Lab, Dept. of CSE</p>
    <p>IIT Kharagpur</p>
    <p>West Bengal 721302, India</p>

selected_papers: false # rendered in the page body below instead (papers marked selected = {true} in papers.bib)
social: true # social icons at the bottom of the page (edit them in _data/socials.yml)

# News, latest paper notes and selected publications are rendered in the page body below
# (not by the theme), so the order is: bio -> News -> Latest Paper Notes -> Selected Publications.
announcements:
  enabled: false
  scrollable: true
  limit: 5 # how many news items to show on the homepage
latest_posts:
  enabled: false
---

I am a PhD student in the Department of Computer Science and Engineering at the [Indian Institute of Technology Kharagpur](https://www.iitkgp.ac.in/), where I work in the [Tr²AIL Lab](https://www.traillab.in/) (Trust & Transparency in AI through Logic) under the supervision of [Prof. Somak Aditya](https://adityasomak.github.io/). I joined in July 2026.

My research is on **confidence calibration of neurosymbolic architectures for verification**: studying how models that combine neural learning with symbolic reasoning can report confidence that reliably reflects how often they are correct.

Before IIT Kharagpur, I completed my M.Tech in Computer Science & Engineering (Data Science) at [PDPM IIITDM Jabalpur](https://www.iiitdmj.ac.in/) (CGPA 8.7/10), advised by [Dr. Ayan Seal](https://scholar.google.co.in/citations?user=n0lOKiAAAAAJ&hl=en). There I designed attention-driven fusion architectures for segmenting small, visually subtle polyps in colonoscopy images, which led to ADPNet (COMSYS 2026) and two more papers currently under review. I received my B.Tech in Electronics & Communication Engineering from Dr. B. C. Roy Engineering College, Durgapur.

**Research interests:** neurosymbolic AI &middot; confidence calibration & uncertainty &middot; verification & trustworthy AI &middot; medical image analysis

<!-- ======================================================================
     Everything below is generated automatically. No need to edit it:
     news comes from the _news/ folder, paper notes from _posts/.
     ====================================================================== -->

<h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">News</a></h2>

{% include news.liquid limit=true %}

{% if site.posts.size > 0 %}
<h2><a href="{{ '/blog/' | relative_url }}" style="color: inherit">Latest Paper Notes</a></h2>

<div class="news">
<div class="table-responsive">
<table class="table table-sm table-borderless">
{% for post in site.posts limit: 3 %}
<tr>
<th scope="row" style="width: 20%">{{ post.date | date: '%b %d, %Y' }}</th>
<td><a class="news-title" href="{{ post.url | relative_url }}">{{ post.title }}</a></td>
</tr>
{% endfor %}
</table>
</div>
</div>
{% endif %}

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">Selected Publications</a></h2>

{% include selected_papers.liquid %}

{% include social-colors.liquid %}
