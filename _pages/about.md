---
title: "Abdulkadir Sanli"
layout: page
permalink: /about/
---

<style>
  .about-blue-card {
    background: linear-gradient(120deg, #edf2fc 45%, #e1ebff 100%) !important;
    background-color: #e8effd !important;
    border: 1px solid rgba(20, 86, 241, 0.16) !important;
    border-radius: 16px !important;
  }

  [data-bs-theme="dark"] .about-blue-card,
  html.dark .about-blue-card {
    background: linear-gradient(120deg, #161b26 50%, #152547 100%) !important;
    background-color: #161b26 !important;
    border-color: rgba(96, 165, 250, 0.22) !important;
  }

  .about-blue-card h3,
  .about-blue-card h4 {
    margin-top: 0;
    margin-bottom: 1rem;
  }

  .about-pi-layout {
    display: flex;
    align-items: flex-start;
    gap: 1.75rem;
    flex-wrap: wrap;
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

  [data-bs-theme="dark"] .edu-year-pill,
  html.dark .edu-year-pill {
    background-color: rgba(96, 165, 250, 0.15);
    color: #60a5fa;
    border-color: rgba(96, 165, 250, 0.3);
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

  [data-bs-theme="dark"] .about-role-highlight,
  html.dark .about-role-highlight {
    color: #60a5fa;
  }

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

  [data-bs-theme="dark"] .exp-org,
  html.dark .exp-org {
    color: #60a5fa;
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

<p><a href="{{ '/people/' | relative_url }}" style="color: #1456f1; font-weight: 600; text-decoration: none;">&larr; Back to People</a></p>

<h1>Abdulkadir Sanli</h1>

<div class="research-detail-card about-blue-card">
  <div class="about-pi-layout">
    <img src="{{ site.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ site.name }}" width="160" height="160" style="border-radius: 14px; border: 2px solid rgba(20, 86, 241, 0.18); flex-shrink: 0;">
    <div style="flex: 1; min-width: 260px;">
      <p style="font-size: 1.05rem; font-weight: 600; color: var(--text-primary, #1e293b); margin: 0 0 0.75rem 0;">
        {{ site.title }}, <span style="color: #1456f1;">{{ site.institution }}</span>
      </p>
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
        {% if education contains ") " %}
          {% assign year_split = education | split: ") " %}
          {% assign year_val = year_split[0] | remove_first: "(" %}
          {% assign rest_edu = education | remove_first: year_split[0] | remove_first: ") " %}
          {% assign rest_edu = rest_edu | replace_first: "Dr.-Ing.", "<span class='edu-degree'>Dr.-Ing.</span>" | replace_first: "Ph.D.", "<span class='edu-degree'>Ph.D.</span>" | replace_first: "M.Eng.", "<span class='edu-degree'>M.Eng.</span>" | replace_first: "M.Sc.", "<span class='edu-degree'>M.Sc.</span>" | replace_first: "B.Sc.", "<span class='edu-degree'>B.Sc.</span>" %}
          <li class="edu-item">
            <span class="edu-year-pill">{{ year_val }}</span>
            <span>{{ rest_edu }}</span>
          </li>
        {% else %}
          <li class="edu-item">{{ education }}</li>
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
        <p class="exp-desc">School of Engineering and Design, Electrical and Electronic Engineering.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">04/2026 – Present</span>
      <div>
        <span class="exp-title">Visiting Postdoctoral Research Associate</span> &middot; <span class="exp-org">Queen Mary University of London, UK</span>
        <p class="exp-desc">School of Engineering and Materials Science.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">11/2022 – 07/2025</span>
      <div>
        <span class="exp-title">Postdoctoral Research Associate</span> &middot; <span class="exp-org">Imperial College London, UK</span>
        <p class="exp-desc">Department of Bioengineering (Güder Research Group).</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">07/2019 – 02/2023</span>
      <div>
        <span class="exp-title">Assistant Professor &amp; Deputy Department Head</span> &middot; <span class="exp-org">Turkish-German University, Türkiye</span>
        <p class="exp-desc">Faculty of Engineering, Mechatronics Engineering. Director of the Career Center / Industrial Relations Office (2019–2022).</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">06/2018 – 07/2019</span>
      <div>
        <span class="exp-title">Lecturer</span> &middot; <span class="exp-org">Turkish-German University, Türkiye</span>
        <p class="exp-desc">Faculty of Engineering, Electrical and Electronics Engineering.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">01/2013 – 02/2018</span>
      <div>
        <span class="exp-title">Research Assistant</span> &middot; <span class="exp-org">Technische Universität Chemnitz, Germany</span>
        <p class="exp-desc">Chair for Measurement and Sensor Technology.</p>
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
Kodun ortasındaki üçlü tırnak işaretleri (```) kod kutusunu erken böldüğü için tek seferde kopyalayamıyordunuz. Aşağıdaki kutuda hiçbir bölünme olmadan sağ üst köşedeki Kopyala (Copy) düğmesine basarak tüm _pages/about.md dosyasını tek tıkla kopyalayabilirsiniz:
html
---
title: "Abdulkadir Sanli"
layout: page
permalink: /about/
---

<style>
  .about-blue-card {
    background: linear-gradient(120deg, #edf2fc 45%, #e1ebff 100%) !important;
    background-color: #e8effd !important;
    border: 1px solid rgba(20, 86, 241, 0.16) !important;
    border-radius: 16px !important;
  }

  [data-bs-theme="dark"] .about-blue-card,
  html.dark .about-blue-card {
    background: linear-gradient(120deg, #161b26 50%, #152547 100%) !important;
    background-color: #161b26 !important;
    border-color: rgba(96, 165, 250, 0.22) !important;
  }

  .about-blue-card h3,
  .about-blue-card h4 {
    margin-top: 0;
    margin-bottom: 1rem;
  }

  .about-pi-layout {
    display: flex;
    align-items: flex-start;
    gap: 1.75rem;
    flex-wrap: wrap;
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

  [data-bs-theme="dark"] .edu-year-pill,
  html.dark .edu-year-pill {
    background-color: rgba(96, 165, 250, 0.15);
    color: #60a5fa;
    border-color: rgba(96, 165, 250, 0.3);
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

  [data-bs-theme="dark"] .about-role-highlight,
  html.dark .about-role-highlight {
    color: #60a5fa;
  }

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

  [data-bs-theme="dark"] .exp-org,
  html.dark .exp-org {
    color: #60a5fa;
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

<p><a href="{{ '/people/' | relative_url }}" style="color: #1456f1; font-weight: 600; text-decoration: none;">&larr; Back to People</a></p>

<h1>Abdulkadir Sanli</h1>

<div class="research-detail-card about-blue-card">
  <div class="about-pi-layout">
    <img src="{{ site.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ site.name }}" width="160" height="160" style="border-radius: 14px; border: 2px solid rgba(20, 86, 241, 0.18); flex-shrink: 0;">
    <div style="flex: 1; min-width: 260px;">
      <p style="font-size: 1.05rem; font-weight: 600; color: var(--text-primary, #1e293b); margin: 0 0 0.75rem 0;">
        {{ site.title }}, <span style="color: #1456f1;">{{ site.institution }}</span>
      </p>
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
        {% if education contains ") " %}
          {% assign year_split = education | split: ") " %}
          {% assign year_val = year_split[0] | remove_first: "(" %}
          {% assign rest_edu = education | remove_first: year_split[0] | remove_first: ") " %}
          {% assign rest_edu = rest_edu | replace_first: "Dr.-Ing.", "<span class='edu-degree'>Dr.-Ing.</span>" | replace_first: "Ph.D.", "<span class='edu-degree'>Ph.D.</span>" | replace_first: "M.Eng.", "<span class='edu-degree'>M.Eng.</span>" | replace_first: "M.Sc.", "<span class='edu-degree'>M.Sc.</span>" | replace_first: "B.Sc.", "<span class='edu-degree'>B.Sc.</span>" %}
          <li class="edu-item">
            <span class="edu-year-pill">{{ year_val }}</span>
            <span>{{ rest_edu }}</span>
          </li>
        {% else %}
          <li class="edu-item">{{ education }}</li>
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
        <p class="exp-desc">School of Engineering and Design, Electrical and Electronic Engineering.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">04/2026 – Present</span>
      <div>
        <span class="exp-title">Visiting Postdoctoral Research Associate</span> &middot; <span class="exp-org">Queen Mary University of London, UK</span>
        <p class="exp-desc">School of Engineering and Materials Science.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">11/2022 – 07/2025</span>
      <div>
        <span class="exp-title">Postdoctoral Research Associate</span> &middot; <span class="exp-org">Imperial College London, UK</span>
        <p class="exp-desc">Department of Bioengineering (Güder Research Group).</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">07/2019 – 02/2023</span>
      <div>
        <span class="exp-title">Assistant Professor &amp; Deputy Department Head</span> &middot; <span class="exp-org">Turkish-German University, Türkiye</span>
        <p class="exp-desc">Faculty of Engineering, Mechatronics Engineering. Director of the Career Center / Industrial Relations Office (2019–2022).</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">06/2018 – 07/2019</span>
      <div>
        <span class="exp-title">Lecturer</span> &middot; <span class="exp-org">Turkish-German University, Türkiye</span>
        <p class="exp-desc">Faculty of Engineering, Electrical and Electronics Engineering.</p>
      </div>
    </li>
    <li class="exp-item">
      <span class="edu-year-pill exp-date-pill">01/2013 – 02/2018</span>
      <div>
        <span class="exp-title">Research Assistant</span> &middot; <span class="exp-org">Technische Universität Chemnitz, Germany</span>
        <p class="exp-desc">Chair for Measurement and Sensor Technology.</p>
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
Verwende Code mit Vorsicht.
{% assign award_clean = award.name | replace: "-","–" %}
{% assign ap_parts = award_clean | split: ", " %}
{% if ap_parts.size > 1 %}
{% assign a_first = ap_parts[0] %}
{% assign a_rest = award_clean | remove_first: a_first %}
• 
{{ a_first }}{{ a_rest }}
{% else %}
• 
{{ award_clean }}
{% endif %}
{% endfor %}


{% endif %}
Languages

Turkish · Native
Kurdish · Native
English · Fluent
German · Fluent
French · Intermediate
Chinese · Beginner

{% if site.data.funders %}

Sponsors

{% for funder in site.data.funders %}

{% endfor %}
{% endif %}

