---
title: "People"
layout: page
permalink: /people/
---

<!-- Özelleştirilmiş mavi kart stilleri ve dikey sıralama için CSS kodları -->
<style>
  .people-blue-card {
    background: linear-gradient(180deg, rgba(20, 86, 241, 0.055) 0%, rgba(20, 86, 241, 0.025) 100%) !important;
    border: 1px solid rgba(20, 86, 241, 0.16) !important;
    border-radius: 16px !important;
  }
  .collab-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-bottom: 2rem;
  }
  .collab-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
    padding: 1.25rem 1.5rem !important;
    width: 100%;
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
        {% if site.email %}<a href="mailto:{{ site.email }}" class="icon-link" title="Email">{% include icon.html name="envelope" %}</a>{% endif %}
        {% if site.links.google_scholar %}<a href="{{ site.links.google_scholar }}" class="icon-link" title="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
        {% if site.links.cv %}<a href="{{ site.links.cv | prepend: '/' | relative_url }}" class="icon-link" title="CV">{% include icon.html name="cv" %}</a>{% endif %}
        {% if site.links.github %}<a href="{{ site.links.github }}" class="icon-link" title="GitHub">{% include icon.html name="github" %}</a>{% endif %}
        {% if site.links.researchgate %}<a href="{{ site.links.researchgate }}" class="icon-link" title="ResearchGate">{% include icon.html name="researchgate" %}</a>{% endif %}
        {% if site.links.linkedin %}<a href="{{ site.links.linkedin }}" class="icon-link" title="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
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
    {% if member.email %}<a href="mailto:{{ member.email }}" class="icon-link" title="Email">{% include icon.html name="envelope" %}</a>{% endif %}
    {% if member.website %}<a href="{{ member.website }}" class="icon-link" title="Website">{% include icon.html name="house" %}</a>{% endif %}
    {% if member.scholar %}<a href="{{ member.scholar }}" class="icon-link" title="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
    {% if member.github %}<a href="{{ member.github }}" class="icon-link" title="GitHub">{% include icon.html name="github" %}</a>{% endif %}
  </div>
</div>
{% endfor %}
</div>
{% endif %}

<h2>Collaborators</h2>
<div class="collab-list" markdown="0">
  <div class="people-blue-card collab-row">
    <div>
      <h3 class="team-name" style="margin-bottom: 0.2rem;">Dr. Dimitrios Papageorgiou</h3>
      <p style="margin-bottom: 0.2rem; font-weight: 600; color: var(--text-primary, #1e293b); font-size: 0.94rem;">Queen Mary University of London, UK</p>
      <p style="margin-bottom: 0; font-size: 0.88rem; color: var(--text-secondary, #4b5563);">Reader in Functional Polymers and Composites</p>
    </div>
  </div>
  <div class="people-blue-card collab-row">
    <div>
      <h3 class="team-name" style="margin-bottom: 0.2rem;">Prof. Dr.-Ing. Olfa Kanoun</h3>
      <p style="margin-bottom: 0.2rem; font-weight: 600; color: var(--text-primary, #1e293b); font-size: 0.94rem;">Technische Universität Chemnitz, Germany</p>
      <p style="margin-bottom: 0; font-size: 0.88rem; color: var(--text-secondary, #4b5563);">Chair of Measurement and Sensor Technology</p>
    </div>
  </div>
  <div class="people-blue-card collab-row">
    <div>
      <h3 class="team-name" style="margin-bottom: 0.2rem;">Prof. Firat Güder</h3>
      <p style="margin-bottom: 0.2rem; font-weight: 600; color: var(--text-primary, #1e293b); font-size: 0.94rem;">Imperial College London, UK</p>
      <p style="margin-bottom: 0; font-size: 0.88rem; color: var(--text-secondary, #4b5563);">Professor of Intelligent Interfaces</p>
    </div>
  </div>
</div>

{% if site.data.alumni.size > 0 %}
<h2>Alumni</h2>
<div class="section-card people-blue-card" markdown="0">
  <table class="modern-table">
    <thead>
      <tr><th>Name</th><th>Duration</th><th>Current Position</th></tr>
    </thead>
    <tbody>
    {% for member in site.data.alumni %}
      <tr>
        <td><strong>{{ member.name }}</strong></td>
        <td>{{ member.duration }}</td>
        <td>{{ member.info }}</td>
      </tr>
    {% endfor %}
    </tbody>
  </table>
</div>
{% endif %}

<h2>Administrative Support</h2>
<div class="section-card people-blue-card" markdown="0">
  <p style="margin-bottom: 0;"><a href="mailto:study@lsbu.ac.uk" style="color: #1456f1; font-weight: 600;">Admin staff</a> is helping us with administration.</p>
</div>
