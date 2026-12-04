---
title: "People"
layout: page
permalink: /people/
---

<style>
  .people-blue-card {
    background: linear-gradient(180deg, rgba(20, 86, 241, 0.055) 0%, rgba(20, 86, 241, 0.025) 100%) !important;
    background-color: rgba(20, 86, 241, 0.04) !important;
    border: 1px solid rgba(20, 86, 241, 0.16) !important;
    border-radius: 16px !important;
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  }

  .people-blue-card:hover {
    border-color: rgba(20, 86, 241, 0.34) !important;
    box-shadow: 0 8px 20px -8px rgba(20, 86, 241, 0.14) !important;
  }

  .collab-card {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    text-align: left !important;
    padding: 1.5rem !important;
  }

  .collab-role-badge {
    display: inline-block;
    font-family: 'DM Sans', sans-serif;
    font-size: 0.74rem;
    font-weight: 700;
    padding: 0.2rem 0.65rem;
    border-radius: 999px;
    background-color: rgba(20, 86, 241, 0.1);
    color: #1456f1;
    border: 1px solid rgba(20, 86, 241, 0.25);
    margin-bottom: 0.65rem;
  }
</style>

<h1>Meet the Team</h1>

<div class="research-detail-card people-blue-card" markdown="0">
  <p style="margin-bottom: 0; color: var(--text-primary, #1e293b); line-height: 1.6;">
    <strong style="color: #1456f1;">We are actively looking for new team members!</strong> Motivated Ph.D. candidates, M.Sc. students, and visiting researchers interested in flexible bioelectronics, functional polymers, and point-of-care diagnostics are welcome to get in touch.
  </p>
</div>

<h2>Principal Investigator</h2>

<div class="research-detail-card people-blue-card" markdown="0">
  <div class="pi-card" style="align-items: center;">
    <a href="{{ '/about/' | relative_url }}" aria-label="View {{ site.name }} profile">
      <img src="{{ site.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ site.name }}" width="140" height="140" style="border-radius: 14px; border: 2px solid rgba(20, 86, 241, 0.18);">
    </a>
    <div>
      <h3 class="pi-name" style="margin-bottom: 0.35rem;">
        <a href="{{ '/about/' | relative_url }}" style="color: inherit; text-decoration: none;">{{ site.name }}</a>
      </h3>
      <p style="font-style: italic; color: var(--text-secondary); margin-bottom: 0.85rem;">{{ site.title }}, {{ site.institution }}</p>
      <div class="pi-links" style="margin-bottom: 0.95rem;">
        {% if site.email %}<a href="mailto:{{ site.email }}" class="icon-link" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>{% endif %}
        {% if site.links.google_scholar and site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
        {% if site.links.cv and site.links.cv != "" %}<a href="{{ site.links.cv | prepend: '/' | relative_url }}" class="icon-link" title="CV" aria-label="CV">{% include icon.html name="cv" %}</a>{% endif %}
        {% if site.links.github and site.links.github != "" %}<a href="{{ site.links.github }}" class="icon-link" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
        {% if site.links.researchgate and site.links.researchgate != "" %}<a href="{{ site.links.researchgate }}" class="icon-link" title="ResearchGate" aria-label="ResearchGate">{% include icon.html name="researchgate" %}</a>{% endif %}
        {% if site.links.linkedin and site.links.linkedin != "" %}<a href="{{ site.links.linkedin }}" class="icon-link" title="LinkedIn" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
      </div>
      <p style="margin-bottom: 0;">
        <a href="{{ '/about/' | relative_url }}" style="color: #1456f1; font-weight: 600; text-decoration: none;">View full biography, education &amp; awards &rarr;</a>
      </p>
    </div>
  </div>
</div>

{% if site.data.team_members.size > 0 %}
<h2>Researchers</h2>

<div class="team-grid">
{% for member in site.data.team_members %}
<div class="team-card">
<img src="{{ member.photo | prepend: '/images/' | relative_url }}" class="team-photo" alt="{{ member.name }}" width="100" height="100" loading="lazy">
<h3 class="team-name">{{ member.name }}</h3>
<p class="team-info">{{ member.info }}</p>
<div class="team-links">
{% if member.email %}<a href="mailto:{{ member.email }}" class="icon-link" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>{% endif %}
{% if member.website %}<a href="{{ member.website }}" class="icon-link" title="Website" aria-label="Website">{% include icon.html name="house" %}</a>{% endif %}
{% if member.scholar %}<a href="{{ member.scholar }}" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
{% if member.github %}<a href="{{ member.github }}" class="icon-link" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
</div>
</div>
{% endfor %}
</div>
{% endif %}

<h2>Collaborators</h2>
<div class="team-grid" markdown="0">
  <!-- Dr. Dimitrios Papageorgiou, Prof. Dr.-Ing. Olfa Kanoun ve Prof. Firat Güder iş birliği kartları -->
  <div class="team-card people-blue-card collab-card">
    <div>
      <h3 class="team-name">Dr. Dimitrios Papageorgiou</h3>
      <p class="team-info" style="font-weight: 600;">Queen Mary University of London, UK</p>
    </div>
  </div>
  <div class="team-card people-blue-card collab-card">
    <div>
      <h3 class="team-name">Prof. Dr.-Ing. Olfa Kanoun</h3>
      <p class="team-info" style="font-weight: 600;">Technische Universität Chemnitz, Germany</p>
    </div>
  </div>
  <div class="team-card people-blue-card collab-card">
    <div>
      <h3 class="team-name">Prof. Firat Güder</h3>
      <p class="team-info" style="font-weight: 600;">Imperial College London, UK</p>
    </div>
  </div>
</div>

{% if site.data.alumni.size > 0 %}
<h2>Alumni</h2>
<div class="section-card people-blue-card" markdown="0">
  <table class="modern-table">
    <thead><tr><th>Name</th><th>Duration</th><th>Current Position</th></tr></thead>
    <tbody>
    {% for member in site.data.alumni %}
      <tr><td><strong>{{ member.name }}</strong></td><td>{{ member.duration }}</td><td>{{ member.info }}</td></tr>
    {% endfor %}
    </tbody>
  </table>
</div>
{% endif %}

<h2>Administrative Support</h2>
<div class="section-card people-blue-card" markdown="0">
  <p><a href="mailto:study@lsbu.ac.uk" style="color: #1456f1; font-weight: 600;">Admin staff</a> is helping us with administration.</p>
</div>
