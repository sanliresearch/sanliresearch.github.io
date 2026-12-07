---
layout: default
---

<style>
  .home-grid {
    align-items: start !important;
  }

  .home-grid > .home-content > *:first-child,
  .home-grid > div:last-child > *:first-child {
    margin-top: 0 !important;
  }

  /* Sol Hero, Sağ Sütun Kartları (Latest News, Join Our Group) ve Selected Publications birebir aynı renk */
  .home-grid .modern-hero,
  .home-grid .section-card,
  .home-grid .selected-pubs,
  .home-grid > div:last-child .section-card {
    background: linear-gradient(120deg, #f6f8fc 45%, #ebf1ff 100%) !important;
    background-color: #f4f7fe !important;
    border: 1px solid rgba(20, 86, 241, 0.14) !important;
    border-radius: 16px !important;
    box-shadow: none !important;
  }

  /* Sağ sütundaki dış kapsayıcı ile içteki kaydırılabilir kutunun ikinci kez renk almasını engeller */
  .home-grid > div:last-child,
  .home-grid .news-scrollable,
  .home-grid .news-scrollable > div {
    background: transparent !important;
    background-color: transparent !important;
    border: none !important;
    box-shadow: none !important;
  }

  /* Selected publications içindeki tekil yayın kartları temiz beyaz kalsın */
  .home-grid .selected-pubs .pub-entry {
    background: var(--bg-card, #ffffff) !important;
    background-color: var(--bg-card, #ffffff) !important;
    border: 1px solid rgba(20, 86, 241, 0.12) !important;
  }

  /* Karanlık Mod Uyumu */
  [data-bs-theme="dark"] .home-grid .modern-hero,
  [data-bs-theme="dark"] .home-grid .section-card,
  [data-bs-theme="dark"] .home-grid .selected-pubs,
  [data-bs-theme="dark"] .home-grid > div:last-child .section-card {
    background: linear-gradient(120deg, #161a23 50%, #142855 100%) !important;
    background-color: #161c2b !important;
    border-color: rgba(96, 165, 250, 0.2) !important;
  }
</style>

<div class="home-grid">
  <div class="home-content">
    {{ content }}
  </div>

  <div>
    {% include sidebar.html %}
  </div>
</div>
