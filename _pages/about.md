---
title: "Abdulkadir Sanli"
layout: page
permalink: /about/
---

<style>
  .about-blue-card {
    background: linear-gradient(180deg, rgba(20, 86, 241, 0.055) 0%, rgba(20, 86, 241, 0.025) 100%) !important;
    background-color: rgba(20, 86, 241, 0.04) !important;
    border: 1px solid rgba(20, 86, 241, 0.16) !important;
    border-radius: 16px !important;
  }

  .about-blue-card h3,
  .about-blue-card h4 {
    margin-top: 0;
    margin-bottom: 1rem;
  }

  .edu-list {
    list-style: none;
    padding-left: 0;
    margin-top: 1.15rem;
    margin-bottom: 0;
    display: flex;
    flex-direction: column;
    gap: 0.7rem;
  }

  .edu-item {
    display: flex;
    align-items: flex-start;
    gap: 0.75rem;
    color: var(--text-primary, #1e293b);
    font-size: 0.96rem;
    line-height: 1.55;
  }

  .edu-year-pill {
    flex-shrink: 0;
    display: inline-block;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.75rem;
    font-weight: 700;
    padding: 0.18rem 0.65rem;
    border-radius: 999px;
    background-color: rgba(20, 86, 241, 0.1);
    color: #1456f1;
    border: 1px solid rgba(20, 86, 241, 0.25);
    margin-top: 0.15rem;
  }

  .edu-degree {
    font-weight: 700;
    color: var(--text-primary, #0f172a);
  }

  .about-styled-list {
    padding-left: 1.2rem;
    margin-bottom: 0;
  }

  .about-styled-list li {
    color: var(--text-primary, #1e293b);
    font-size: 0.96rem;
    line-height: 1.65;
    margin-bottom: 0.85rem;
  }

  .about-styled-list li:last-child {
    margin-bottom: 0;
  }

  .about-role-highlight {
    font-weight: 700;
    color: #1456f1;
  }

  /* Professional Experience Stilleri */
  .exp-list {
    list-style: none;
    padding-left: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 1.1rem;
  }

  .exp-item {
    display: flex;
    align-items: flex-start;
    gap: 0.85rem;
    color: var(--text-primary, #1e293b);
    font-size: 0.96rem;
    line-height: 1.55;
    padding-bottom: 1rem;
    border-bottom: 1px solid rgba(20, 86, 241, 0.1);
  }

  .exp-item:last-child {
    padding-bottom: 0;
    border-bottom: none;
  }

  .exp-date-pill {
    min-width: 112px;
    text-align: center;
  }

  .exp-title {
    font-weight: 700;
    color: var(--text-primary, #0f172a);
  }

  .exp-org {
    font-weight: 600;
    color: #1456f1;
  }

  .exp-desc {
    margin: 0.3rem 0 0 0;
    font-size: 0.9rem;
    color: var(--text-secondary, #475569);
    line-height: 1.55;
  }

  @media (max-width: 600px) {
    .exp-item {
      flex-direction: column;
      gap: 0.35rem;
    }
    .exp-date-pill {
      min-width: auto;
    }
  }
</style>

<p><a href="{{ '/people/' | relative_url }}">&larr; Back to People</a></p>

<h1>Abdulkadir Sanli</h1>

<div class="research-detail-card about-blue-card">
<div class="pi-card">
<img src="{{ site.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ site.name }}" width="160" height="160" style="border-radius: 14px; border: 2px solid rgba(20, 86, 241, 0.18);">
<div>
<h2 class="pi-name" style="margin-bottom: 0.25rem;">{{ site.name }}</h2>
<p style="font-style: italic; color: var(--text-secondary); margin-top: 0;">{{ site.title }}, {{ site.institution }}</p>
<div class="pi-links">
{% if site.email %}<a href="mailto:{{ site.email }}" class="icon-link" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>{% endif %}
{% if site.links.cv and site.links.cv != "" %}<a href="{{ site.links.cv | prepend: '/' | relative_url }}" class="icon-link" title="CV" aria-label="CV">{% include icon.html name="cv" %}</a>{% endif %}
{% if site.links.google_scholar and site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
{% if site.links.github and site.links.github != "" %}<a href="{{ site.links.github }}" class="icon-link" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
{% if site.links.researchgate and site.links.researchgate != "" %}<a href="{{ site.links.researchgate }}" class="icon-link" title="ResearchGate" aria-label="ResearchGate">{% include icon.html name="researchgate" %}</a>{% endif %}
{% if site.links.orcid and site.links.orcid != "" %}<a href="{{ site.links.orcid }}" class="icon-link" title="ORCID" aria-label="ORCID">{% include icon.html name="orcid" %}</a>{% endif %}
{% if site.links.linkedin and site.links.linkedin != "" %}<a href="{{ site.links.linkedin }}" class="icon-link" title="LinkedIn" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
</div>

{% if site.data.pi[0].education %}
<ul class="edu-list">
{% for education in site.data.pi[0].education %}
  {% assign edu_clean = education | replace: "-","–" %}
  {% if edu_clean contains ") " %}
    {% assign year_split = edu_clean | split: ") " %}
    {% assign year_val = year_split[0] | remove_first: "(" %}
    {% assign rest_edu = edu_clean | remove_first: year_split[0] | remove_first: ") " %}
    {% assign rest_edu = rest_edu | replace_first: "Ph.D.", "<span class='edu-degree'>Ph.D.</span>" | replace_first: "M.Eng.", "<span class='edu-degree'>M.Eng.</span>" | replace_first: "M.Sc.", "<span class='edu-degree'>M.Sc.</span>" | replace_first: "B.Sc.", "<span class='edu-degree'>B.Sc.</span>" %}
    <li class="edu-item">
      <span class="edu-year-pill">{{ year_val }}</span>
      <span>{{ rest_edu }}</span>
    </li>
  {% else %}
    <li class="edu-item">{{ edu_clean }}</li>
  {% endif %}
{% endfor %}
</ul>
{% endif %}
</div>
</div>
</div>

<!-- PROFESSIONAL EXPERIENCE -->
<div class="section-card about-blue-card" style="margin-top: 1.5rem; margin-bottom: 1.5rem;">
  <h3>Professional Experience</h3>
  <ul class="exp-list">
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">01/2027 – Present</span>
      <div>
        <span class="exp-title">Lecturer &amp; Principal Investigator (Sanli Research Group)</span> &middot; <span class="exp-org">London South Bank University (LSBU), UK</span>
        <p class="exp-desc">School of Engineering and Design, Electrical and Electronic Engineering. Leading research on next-generation bioelectronics, smart sensing, 2D nanocomposites, skin-conformal wearables, battery-free diagnostics, and autonomous drug delivery.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">04/2026 – Present</span>
      <div>
        <span class="exp-title">Visiting Postdoctoral Research Associate</span> &middot; <span class="exp-org">Queen Mary University of London, UK</span>
        <p class="exp-desc">School of Engineering and Materials Science. Interdisciplinary research on self-healing materials, functional polymers, nanocomposites, and biomaterials for biomedical and engineering sensing platforms.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">11/2022 – 07/2025</span>
      <div>
        <span class="exp-title">Postdoctoral Research Associate</span> &middot; <span class="exp-org">Imperial College London, UK</span>
        <p class="exp-desc">Department of Bioengineering (Güder Research Group). Developed portable NFC-enabled in-field diagnostic platforms (ELLA, published in <em>PNAS</em>) and soft-sensing gamified rehabilitation platforms (SqueezAble).</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">07/2019 – 02/2023</span>
      <div>
        <span class="exp-title">Assistant Professor &amp; Deputy Department Head</span> &middot; <span class="exp-org">Turkish-German University, Türkiye</span>
        <p class="exp-desc">Faculty of Engineering, Mechatronics Engineering. Also served as Director of the Career Center / Industrial Relations Office (2019–2022). Supervised graduate theses and led nationally funded sensor projects.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">06/2018 – 07/2019</span>
      <div>
        <span class="exp-title">Lecturer</span> &middot; <span class="exp-org">Turkish-German University, Türkiye</span>
        <p class="exp-desc">Faculty of Engineering, Electrical and Electronics Engineering. Taught undergraduate and graduate courses in Industrial Automation and Applied Control Technology.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">01/2013 – 02/2018</span>
      <div>
        <span class="exp-title">Research Assistant</span> &middot; <span class="exp-org">Technische Universität Chemnitz, Germany</span>
        <p class="exp-desc">Chair for Measurement and Sensor Technology. Synthesis, electromechanical characterization, and impedance modelling of strain-sensitive MWCNTs/epoxy nanocomposites.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">03/2012 – 08/2012</span>
      <div>
        <span class="exp-title">Researcher (Master Thesis)</span> &middot; <span class="exp-org">ChenYang Technologies GmbH &amp; Co. KG, Germany</span>
        <p class="exp-desc">Measuring error analysis and development of an integrable zero-offset compensation circuit for closed-loop Hall effect current sensors.</p>
      </div>
    </li>
  </ul>
</div>

<div class="about-two-col">
{% if site.data.grants %}
<div class="section-card about-blue-card">
<h3>Grants</h3>
<ul class="about-styled-list">
{% for grant in site.data.grants %}
  {% assign parts = grant.name | split: ", " %}
  {% if parts.size > 1 %}
    {% assign first_part = parts[0] %}
    {% assign rest_part = grant.name | remove_first: first_part %}
    <li><span class="about-role-highlight">{{ first_part }}</span>{{ rest_part }}</li>
  {% else %}
    <li>{{ grant.name }}</li>
  {% endif %}
{% endfor %}
</ul>
</div>
{% endif %}

<div style="display: flex; flex-direction: column; gap: 1.5rem;">
{% if site.data.awards %}
<div class="section-card about-blue-card">
<h3>Awards</h3>
<ul class="about-styled-list">
{% for award in site.data.awards %}
  {% assign award_clean = award.name | replace: "-","–" %}
  {% assign ap_parts = award_clean | split: ", " %}
  {% if ap_parts.size > 1 %}
    {% assign a_first = ap_parts[0] %}
    {% assign a_rest = award_clean | remove_first: a_first %}
    <li><strong style="color: var(--text-primary); font-weight: 700;">{{ a_first }}</strong>{{ a_rest }}</li>
  {% else %}
    <li>{{ award_clean }}</li>
  {% endif %}
{% endfor %}
</ul>
</div>
{% endif %}

<div class="section-card about-blue-card">
<h3>Languages</h3>
<div style="display: flex; flex-wrap: wrap; gap: 0.6rem; margin-top: 0.75rem;">
  <span class="chip"><strong>Turkish</strong> &middot; Native</span>
  <span class="chip"><strong>Kurdish</strong> &middot; Native</span>
  <span class="chip"><strong>English</strong> &middot; Fluent</span>
  <span class="chip"><strong>German</strong> &middot; Fluent</span>
  <span class="chip"><strong>French</strong> &middot; Intermediate</span>
  <span class="chip"><strong>Chinese</strong> &middot; Beginner</span>
</div>
</div>
</div>
</div>

{% if site.data.funders %}
<div class="section-card about-blue-card">
<h4>Sponsors</h4>
<div class="sponsor-logos" style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: var(--space-6);">
{% for funder in site.data.funders %}
<a href="{{ funder.url }}" target="_blank"><img src="{{ funder.image | prepend: '/images/' | relative_url }}" alt="Funder logo" style="max-height: 80px; max-width: 200px; border-radius: 0;" loading="lazy"></a>
{% endfor %}
</div>
</div>
{% endif %}
