---
title: "Home"
layout: homelay
permalink: /
---

<div class="modern-hero" markdown="0">
  <h1 class="modern-hero-title">Sanli Research Group</h1>
  <p class="modern-hero-lead">
    We are based at <strong>London South Bank University</strong> and develop <strong>next-generation bioelectronics and smart sensing platforms</strong> that integrate functional polymers, nanomaterials, and flexible electronics.
  </p>
  <p class="modern-hero-lead" style="margin-top: -0.5rem;">
    Our work spans <strong>skin-conformal wearable sensors</strong>, sustainable electrospun and 2D nanocomposites, <strong>battery-free point-of-care digital diagnostics</strong>, and autonomous drug delivery systems. We design scalable materials and validate them on real-world healthcare and structural monitoring applications.
  </p>
  <div class="chip-container">
    <a href="{{ '/research/bioelectronics/' | relative_url }}" class="chip">Flexible Bioelectronics <span class="chip-arrow">&rarr;</span></a>
    <a href="{{ '/research/polymers/' | relative_url }}" class="chip">Functional Polymers <span class="chip-arrow">&rarr;</span></a>
    <a href="{{ '/research/diagnostics/' | relative_url }}" class="chip">Point-of-Care Digital Diagnostics <span class="chip-arrow">&rarr;</span></a>
    <a href="{{ '/research/smart-systems/' | relative_url }}" class="chip">Autonomous Drug Delivery <span class="chip-arrow">&rarr;</span></a>
  </div>
</div>

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}" style="color: #1456f1; font-weight: 600;">All publications &rarr;</a></p>
</div>
{% endif %}
