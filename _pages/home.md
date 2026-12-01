---
title: "Home"
layout: homelay
permalink: /
---

<div class="modern-hero" markdown="0">
  <h1 class="modern-hero-title">Sanli Research Group</h1>
  <p class="modern-hero-lead">
      <p class="modern-hero-lead">
    Engineering <strong>next-generation bioelectronics &amp; smart sensing</strong> by combining functional polymers, nanomaterials, and flexible electronics for <strong>wearable healthcare</strong> and <strong>point-of-care diagnostics.</strong>
  </p>
   </p>
  <div class="chip-container">
    <a href="{{ '/research/bioelectronics/' | relative_url }}" class="chip">Flexible Bioelectronics &amp; Wearable Sensors <span class="chip-arrow">&rarr;</span></a>
    <a href="{{ '/research/polymers/' | relative_url }}" class="chip">Functional Polymers &amp; Nanocomposites <span class="chip-arrow">&rarr;</span></a>
    <a href="{{ '/research/diagnostics/' | relative_url }}" class="chip">Point-of-Care Digital Diagnostics <span class="chip-arrow">&rarr;</span></a>
    <a href="{{ '/research/smart-systems/' | relative_url }}" class="chip">Autonomous Drug Delivery &amp; Smart Instrumentation <span class="chip-arrow">&rarr;</span></a>
  </div>

</div>


<!--At the **Sanli Research Group**, we design and engineer next-generation functional polymers, nanocomposites, and flexible bioelectronic devices at the intersection of materials science, nanotechnology, and biomedical engineering. Our research focuses on translating sustainable, skin-conformal, and biodegradable materials into multifunctional physical and electrochemical sensors, autonomous drug delivery systems, and point-of-care digital diagnostics. By bridging fundamental electromechanical and impedance characterization with scalable fabrication techniques such as electrospinning and printed electronics, we aim to create practical, accessible healthcare and environmental monitoring technologies.

<!-- İleride laboratuvar veya araştırma görseli eklemek isterseniz aşağıdaki bloğun başındaki ve sonundaki yorum işaretlerini kaldırıp görsel adını değiştirebilirsiniz:
<div class="banner-frame" markdown="0">
<img src="{{ '/images/banner.webp' | relative_url }}" alt="Sanli Research Group Research Overview" width="1400" height="449" loading="lazy">
<div class="banner-caption">Overview of flexible bioelectronics and nanocomposite sensing platforms developed in our group.</div>
</div>
-->

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

<!--## About me

Experienced researcher specializing in bioelectronics, functional polymers, and nanocomposites, with expertise in designing sustainable, high-performance materials for multifunctional sensing, autonomous drug delivery, and digital diagnostics. Integrates nanotechnology and polymer science to develop biodegradable, recyclable, and multifunctional materials for advanced biomedical and healthcare applications.-->
