---
title: "Publications"
layout: page
permalink: /publications/
---

# Publications

<input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year...">

<div class="section-card" id="pubList">
<h2>Preprints</h2>

{% bibliography --query @unpublished %}

<h2>Refereed Journal Articles</h2>

{% bibliography --query @article %}

<h2>Refereed Conference Proceedings</h2>

{% bibliography --query @inproceedings %}

<h2>Books & Book Chapters</h2>

{% bibliography --query @book,@incollection %}

<h2>Theses</h2>

{% bibliography --query @phdthesis,@mastersthesis %}

<h2>Patents & Other Publications</h2>

{% bibliography --query @misc,@techreport %}
</div>
