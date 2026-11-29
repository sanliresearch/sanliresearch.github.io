---
title: "Sponsors & Funding"
layout: page
permalink: /sponsors/
---

# Sponsors & Funding

We gratefully acknowledge the generous support from funding agencies, research councils, and institutions that make our research possible.

{% if site.data.funders %}
<div class="section-card">
<div class="sponsor-logos" style="display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: var(--space-6);">
{% for funder in site.data.funders %}
<a href="{{ funder.url }}" target="_blank"><img src="{{ funder.image | prepend: '/images/' | relative_url }}" alt="Funder logo" style="max-height: 80px; max-width: 200px; border-radius: 0;" loading="lazy"></a>
{% endfor %}
</div>
</div>
{% endif %}

<div class="section-card">
<h3>Funding Agencies &amp; Partners</h3>
<ul>
<li><strong>UK Research and Innovation (UKRI)</strong> – Impact Acceleration Accounts (IAA)</li>
<li><strong>Innovate UK</strong> – Biomedical Catalyst</li>
<li><strong>Research England</strong> – International Science Partnerships Fund (ISPF)</li>
<li><strong>DEVCOM Army Research Laboratory</strong></li>
<li><strong>The Scientific and Technological Research Council of Türkiye (TÜBİTAK)</strong> – ARDEB 3501 Career Development Program</li>
<li><strong>Ministry of Industry and Technology, Türkiye</strong></li>
<li><strong>European Social Fund (ESF)</strong> – Young Research Group (PrinDASA)</li>
<li><strong>German Academic Exchange Service (DAAD)</strong></li>
</ul>
</div>
