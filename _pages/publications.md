---
title: "Publications"
layout: page
permalink: /publications/
---

<style>
  #pubList.section-card {
    width: 100% !important;
    max-width: 100% !important;
    background: linear-gradient(180deg, rgba(20, 86, 241, 0.06) 0%, rgba(20, 86, 241, 0.025) 100%) !important;
    border: 1px solid rgba(20, 86, 241, 0.18) !important;
    border-radius: 16px !important;
  }

  #pubList .pub-entry {
    background: var(--bg-card, #ffffff) !important;
    border: 1px solid rgba(20, 86, 241, 0.12) !important;
    border-radius: 12px !important;
    padding: 1.25rem 1.4rem !important;
    margin-bottom: 1rem !important;
  }

  #pubList .pub-entry:hover {
    border-color: rgba(20, 86, 241, 0.35) !important;
    box-shadow: 0 8px 20px -8px rgba(20, 86, 241, 0.14) !important;
  }
</style>

<h1>Publications</h1>

<input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year..." style="display: block; width: 100%; max-width: none; box-sizing: border-box; padding: 0.85rem 1.25rem; border: 1px solid rgba(20, 86, 241, 0.28); border-radius: 999px; background-color: var(--bg-card, #ffffff); margin-bottom: 1.5rem;">

<div class="section-card" id="pubList">
<h2>Refereed Journal Articles</h2>

{% bibliography --query @article %}

<h2>Refereed Conference Proceedings</h2>

{% bibliography --query @inproceedings %}

<h2>Book Chapters</h2>

{% bibliography --query @incollection %}

<h2>Theses</h2>

{% bibliography --query @phdthesis %}

<h2>Patents &amp; Other Publications</h2>

{% bibliography --query @misc %}
</div>
