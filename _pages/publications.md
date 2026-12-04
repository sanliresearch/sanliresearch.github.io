---
title: "Publications"
layout: page
permalink: /publications/
---

<style>
  .pub-search-wrap {
    width: 100%;
    margin-bottom: 1.5rem;
  }

  .pub-search-wrap #pubSearch {
    display: block !important;
    width: 100% !important;
    max-width: 100% !important;
    box-sizing: border-box !important;
    padding: 0.85rem 1.25rem !important;
    border: 1px solid rgba(20, 86, 241, 0.28) !important;
    border-radius: 999px !important;
    background-color: var(--bg-card, #ffffff) !important;
    font-size: 0.95rem !important;
  }

  #pubList.section-card {
    width: 100% !important;
    max-width: 100% !important;
    box-sizing: border-box !important;
    background: rgba(20, 86, 241, 0.05) !important;
    background-color: rgba(20, 86, 241, 0.05) !important;
    border: 1px solid rgba(20, 86, 241, 0.18) !important;
    border-radius: 16px !important;
    overflow-x: hidden !important;
  }

  #pubList ol.bibliography {
    max-width: 100% !important;
    box-sizing: border-box !important;
  }

  #pubList .pub-entry {
    background: var(--bg-card, #ffffff) !important;
    background-color: var(--bg-card, #ffffff) !important;
    border: 1px solid rgba(20, 86, 241, 0.12) !important;
    border-radius: 12px !important;
    padding: 1.25rem 1.4rem !important;
    margin-bottom: 1rem !important;
    max-width: 100% !important;
    box-sizing: border-box !important;
    overflow-wrap: anywhere !important;
    word-break: break-word !important;
  }

  #pubList .pub-entry:hover {
    border-color: rgba(20, 86, 241, 0.35) !important;
    box-shadow: 0 8px 20px -8px rgba(20, 86, 241, 0.14) !important;
  }

  #pubList .pub-content,
  #pubList .pub-ref,
  #pubList .pub-ref a {
    max-width: 100% !important;
    overflow-wrap: anywhere !important;
    word-break: break-word !important;
  }

  @media (max-width: 640px) {
    #pubList.section-card {
      padding: 1.1rem 0.9rem !important;
    }

    #pubList ol.bibliography {
      padding-left: 1.25rem !important;
    }

    #pubList .pub-entry {
      padding: 1rem !important;
    }

    #pubList .pub-ref {
      text-align: left !important;
    }
  }
</style>

<h1>Publications</h1>

<div class="pub-search-wrap" markdown="0">
  <input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year...">
</div>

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
