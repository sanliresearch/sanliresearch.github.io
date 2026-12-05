---
title: "Research"
layout: page
permalink: /research/
---

<style>
  .custom-research-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
    margin-top: 1.5rem;
  }
  .custom-research-card {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    background: linear-gradient(180deg, rgba(20, 86, 241, 0.05) 0%, rgba(20, 86, 241, 0.02) 100%);
    border: 1px solid rgba(20, 86, 241, 0.16);
    border-radius: 16px;
    padding: 1.75rem;
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  }
  .custom-research-card:hover {
    transform: translateY(-4px);
    border-color: rgba(20, 86, 241, 0.4);
    box-shadow: 0 12px 24px -8px rgba(20, 86, 241, 0.14);
  }
  .research-icon-box {
    width: 48px;
    height: 48px;
    border-radius: 12px;
    background: rgba(20, 86, 241, 0.1);
    color: #1456f1;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 1.25rem;
  }
  .custom-research-title {
    font-size: 1.2rem;
    font-weight: 700;
    line-height: 1.35;
    margin: 0 0 0.75rem 0;
  }
  .custom-research-title a {
    color: inherit;
    text-decoration: none;
  }
  .custom-research-title a:hover {
    color: #1456f1;
  }
  .custom-research-desc {
    font-size: 0.95rem;
    line-height: 1.6;
    opacity: 0.85;
    margin: 0 0 1.5rem 0;
  }
  .custom-research-link {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    color: #1456f1;
    font-weight: 600;
    font-size: 0.95rem;
    text-decoration: none;
  }
  .custom-research-link:hover {
    text-decoration: underline;
  }
</style>

<div markdown="0">
  <h1 style="margin-bottom: 0.5rem;">Research</h1>
 <p style="font-size: 1.12rem; line-height: 1.55; color: var(--text-secondary, #4b5563); max-width: 100%; width: 100%; margin: 0 0 1.75rem 0;">
  Core research themes bridging <strong style="color: #1456f1; font-weight: 600;">soft materials</strong>, <strong style="color: #1456f1; font-weight: 600;">wearable bioelectronics</strong>, and <strong style="color: #1456f1; font-weight: 600;">intelligent medical instrumentation</strong>.
</p>


  <div class="custom-research-grid">

    <div class="custom-research-card" id="bioelectronics">
      <div>
        <div class="research-icon-box">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M22 12h-4l-3 9L9 3l-3 9H2"/>
          </svg>
        </div>
        <h2 class="custom-research-title">
          <a href="{{ '/research/bioelectronics/' | relative_url }}">Flexible Bioelectronics</a>
        </h2>
        <p class="custom-research-desc">
          Skin-conformal, stretchable, and NFC biosensor platforms for continuous health monitoring, breath analysis, and rehabilitation.
        </p>
      </div>
      <div>
        <a href="{{ '/research/bioelectronics/' | relative_url }}" class="custom-research-link">
          Explore area &amp; publications &rarr;
        </a>
      </div>
    </div>

    <div class="custom-research-card" id="polymers">
      <div>
        <div class="research-icon-box">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>
            <polyline points="3.27 6.96 12 12.01 20.73 6.96"/>
            <line x1="12" y1="22.08" x2="12" y2="12"/>
          </svg>
        </div>
        <h2 class="custom-research-title">
          <a href="{{ '/research/polymers/' | relative_url }}">Functional Polymers &amp; Nanocomposites</a>
        </h2>
        <p class="custom-research-desc">
          Sustainable, self-healing, and recyclable polymer nanocomposites reinforced with CNTs, MXenes, and electrospun nanofibers.
        </p>
      </div>
      <div>
        <a href="{{ '/research/polymers/' | relative_url }}" class="custom-research-link">
          Explore area &amp; publications &rarr;
        </a>
      </div>
    </div>

    <div class="custom-research-card" id="smart-systems">
      <div>
        <div class="research-icon-box">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="4" y="4" width="16" height="16" rx="2" ry="2"/>
            <rect x="9" y="9" width="6" height="6"/>
            <line x1="9" y1="1" x2="9" y2="4"/><line x1="15" y1="1" x2="15" y2="4"/>
            <line x1="9" y1="20" x2="9" y2="23"/><line x1="15" y1="20" x2="15" y2="23"/>
            <line x1="20" y1="9" x2="23" y2="9"/><line x1="20" y1="14" x2="23" y2="14"/>
            <line x1="1" y1="9" x2="4" y2="9"/><line x1="1" y1="14" x2="4" y2="14"/>
          </svg>
        </div>
        <h2 class="custom-research-title">
          <a href="{{ '/research/smart-systems/' | relative_url }}">Autonomous Drug Delivery &amp; Smart Instrumentation</a>
        </h2>
        <p class="custom-research-desc">
          Closed-loop implantable drug delivery systems, embedded structural health monitoring (SHM), and adaptive instrumentation.
        </p>
      </div>
      <div>
        <a href="{{ '/research/smart-systems/' | relative_url }}" class="custom-research-link">
          Explore area &amp; publications &rarr;
        </a>
      </div>
    </div>

  </div>
</div>
