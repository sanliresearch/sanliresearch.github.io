---
title: "Publications"
layout: page
permalink: /publications/
---

# Publications

<input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year...">

<div class="section-card" id="pubList">
<h2>Refereed Journal Articles</h2>

{% bibliography --query @article %}

<h2>Refereed Conference Proceedings</h2>

{% bibliography --query @inproceedings %}

<h2>Book Chapters</h2>

{% bibliography --query @incollection %}

<h2>Theses</h2>

{% bibliography --query @phdthesis %}

<h2>Patents & Other Publications</h2>

{% bibliography --query @misc %}
</div>
