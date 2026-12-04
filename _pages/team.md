---
title: "People"
layout: page
permalink: /people/
---

# Meet the Team

<div class="research-detail-card" markdown="0">
<p style="margin-bottom: 0;"><strong>We are actively looking for new team members!</strong> Motivated Ph.D. candidates, M.Sc. students, and visiting researchers interested in flexible bioelectronics, functional polymers, and point-of-care diagnostics are welcome to get in touch.</p>
</div>

<h2>Principal Investigator</h2>

<div class="research-detail-card" markdown="0">
<div class="pi-card" style="align-items: center;">
<a href="{{ '/about/' | relative_url }}" aria-label="View {{ site.name }} profile">
<img src="{{ site.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ site.name }}" width="140" height="140">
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

<div class="team-card" style="text-align: left; padding: 1.5rem;">
<h3 class="team-name" style="margin-bottom: 0.25rem;">Dr. Dimitrios Papageorgiou</h3>
<p class="team-info" style="color: #1456f1; font-weight: 600; margin-bottom: 0.35rem;">Queen Mary University of London, UK</p>
<p class="team-info" style="font-size: 0.9rem; margin-bottom: 0.85rem;">School of Engineering &amp; Materials Science &middot; Sustainable Polymers</p>
<div class="team-links" style="justify-content: flex-start;">
<a href="mailto:s.lindqvist@qmul.ac.uk" class="icon-link" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>
<a href="https://qmul.ac.uk" target="_blank" class="icon-link" title="Website" aria-label="Website">{% include icon.html name="house" %}</a>
<a href="https://google.com" target="_blank" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>
</div>
</div>

<div class="team-grid" markdown="0">
<div class="team-card" style="text-align: left; padding: 1.5rem;">
<h3 class="team-name" style="margin-bottom: 0.25rem;">Prof. Dr. Elena Vance</h3>
<p class="team-info" style="color: #1456f1; font-weight: 600; margin-bottom: 0.35rem;">Imperial College London, UK</p>
<p class="team-info" style="font-size: 0.9rem; margin-bottom: 0.85rem;">Department of Bioengineering &middot; Wearable &amp; Point-of-Care Diagnostics</p>
<div class="team-links" style="justify-content: flex-start;">
<a href="mailto:e.vance@imperial.ac.uk" class="icon-link" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>
<a href="https://imperial.ac.uk" target="_blank" class="icon-link" title="Website" aria-label="Website">{% include icon.html name="house" %}</a>
<a href="https://google.com" target="_blank" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>
</div>
</div>

<div class="team-card" style="text-align: left; padding: 1.5rem;">
<h3 class="team-name" style="margin-bottom: 0.25rem;">Prof. Dr. Markus Weber</h3>
<p class="team-info" style="color: #1456f1; font-weight: 600; margin-bottom: 0.35rem;">Technische Universität Chemnitz, Germany</p>
<p class="team-info" style="font-size: 0.9rem; margin-bottom: 0.85rem;">Measurement &amp; Sensor Technology &middot; Nanocomposite Sensors</p>
<div class="team-links" style="justify-content: flex-start;">
<a href="mailto:markus.weber@etit.tu-chemnitz.de" class="icon-link" title="Email" aria-label="Email">{% include icon.html name="envelope" %}</a>
<a href="https://tu-chemnitz.de" target="_blank" class="icon-link" title="Website" aria-label="Website">{% include icon.html name="house" %}</a>
<a href="https://google.com" target="_blank" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>
</div>
</div>

</div>

{% if site.data.alumni.size > 0 %}
<h2>Alumni</h2>

<div class="section-card" markdown="0">
<table class="modern-table">
<thead>
<tr><th>Name</th><th>Duration</th><th>Current Position</th></tr>
</thead>
<tbody>
{% for member in site.data.alumni %}
<tr>
<td>{{ member.name }}</td>
<td>{{ member.duration }}</td>
<td>{{ member.info }}</td>
</tr>
{% endfor %}
</tbody>
</table>
</div>
{% endif %}

<h2>Administrative Support</h2>
<div class="section-card" markdown="0">
<p style="margin-bottom: 0;"><a href="mailto:study@lsbu.ac.uk" style="color: #1456f1; font-weight: 600;">Admin staff</a> is helping us with administration.</p>
</div>
