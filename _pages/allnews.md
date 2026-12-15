---
title: "News"
layout: page
permalink: /allnews.html
---

<style>
  .news-modern-card {
    background: linear-gradient(120deg, #edf2fc 45%, #e1ebff 100%) !important;
    background-color: #e8effd !important;
    border: 1px solid rgba(20, 86, 241, 0.16) !important;
    border-radius: 16px !important;
    padding: 0.5rem 1.75rem !important;
  }

  [data-bs-theme="dark"] .news-modern-card,
  html.dark .news-modern-card {
    background: linear-gradient(120deg, #161b26 50%, #152547 100%) !important;
    background-color: #161b26 !important;
    border-color: rgba(96, 165, 250, 0.22) !important;
  }

  .news-modern-card .news-timeline {
    display: flex;
    flex-direction: column;
    gap: 0;
  }

  .news-modern-card .news-item {
    display: flex !important;
    align-items: flex-start !important;
    gap: 1.25rem !important;
    padding: 1.25rem 0 !important;
    border-bottom: 1px solid rgba(20, 86, 241, 0.12) !important;
    background: transparent !important;
  }

  .news-modern-card .news-item:last-child {
    border-bottom: none !important;
  }

  .news-modern-card .news-date {
    flex-shrink: 0 !important;
    min-width: 145px !important;
    text-align: center !important;
    font-size: 0.75rem !important;
    font-weight: 700 !important;
    letter-spacing: 0.04em !important;
    text-transform: uppercase !important;
    padding: 0.34rem 0.75rem !important;
    border-radius: 999px !important;
    background-color: rgba(20, 86, 241, 0.1) !important;
    color: #1456f1 !important;
    border: 1px solid rgba(20, 86, 241, 0.22) !important;
    margin-top: 0.12rem !important;
  }

  [data-bs-theme="dark"] .news-modern-card .news-date,
  html.dark .news-modern-card .news-date {
    background-color: rgba(96, 165, 250, 0.15) !important;
    color: #60a5fa !important;
    border-color: rgba(96, 165, 250, 0.3) !important;
  }

  .news-modern-card .news-headline {
    color: var(--text-primary, #1e293b) !important;
    font-size: 0.98rem !important;
    line-height: 1.6 !important;
  }

  .news-modern-card .news-headline strong,
  .news-modern-card .news-headline b {
    color: #1456f1 !important;
    font-weight: 600 !important;
  }

  [data-bs-theme="dark"] .news-modern-card .news-headline strong,
  [data-bs-theme="dark"] .news-modern-card .news-headline b,
  html.dark .news-modern-card .news-headline strong,
  html.dark .news-modern-card .news-headline b {
    color: #60a5fa !important;
  }

  @media (max-width: 640px) {
    .news-modern-card .news-item {
      flex-direction: column !important;
      gap: 0.5rem !important;
    }
    .news-modern-card .news-date {
      min-width: auto !important;
    }
  }
</style>

<h1>News</h1>

<div class="section-card news-modern-card" markdown="0">
  <div class="news-timeline">
    {% for article in site.data.news %}
    <div class="news-item">
      <span class="news-date">{{ article.date }}</span>
      <span class="news-headline">{{ article.headline }}</span>
    </div>
    {% endfor %}
  </div>
</div>
