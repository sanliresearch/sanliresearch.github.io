---
title: "Flexible Bioelectronics & Wearable Sensors"
layout: page
permalink: /research/bioelectronics/
---

<div markdown="0">
  <p style="margin-bottom: 1.5rem;">
    <a href="{{ '/research/' | relative_url }}">&larr; Back to All Research Areas</a>
  </p>

  <h1 style="margin-top: 0; margin-bottom: 1.5rem;">Flexible Bioelectronics &amp; Wearable Sensors</h1>

  <div style="background: rgba(20, 86, 241, 0.05); border: 1px solid rgba(20, 86, 241, 0.14); border-radius: 16px; padding: 2rem;">
    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 2rem; align-items: center;">
      <div>
        <p style="margin-top: 0;">
          We engineer <strong style="color: #1456f1;">skin-conformal, stretchable</strong> and <strong style="color: #1456f1;">biodegradable bioelectronic patches</strong> alongside wearable electrochemical sensors for continuous health monitoring.
        </p>

        <h3 style="margin-top: 1.25rem; margin-bottom: 0.75rem;">Key Focus Areas</h3>
        <ul style="margin-bottom: 0; padding-left: 1.25rem;">
          <li style="margin-bottom: 0.5rem;">
            <strong style="color: #1456f1;">Degradable bioelectronic patches</strong> for ECG/EMG recording and gesture-controlled robotics
          </li>
          <li style="margin-bottom: 0.5rem;">
            <strong style="color: #1456f1;">Electrospun soft sensors</strong> (<em>SqueezAble</em>) for pediatric rehabilitation and motion tracking
          </li>
          <li style="margin-bottom: 0;">
            <strong style="color: #1456f1;">Wearable &amp; NFC biosensors</strong> for rapid, non-invasive monitoring of clinical biomarkers
          </li>
        </ul>
      </div>

      <div style="display: flex; justify-content: center; align-items: center;">
        <img src="{{ '/images/research/flexible-bioelectronics.png' | relative_url }}" alt="Flexible Bioelectronics and Wearable Sensors" style="width: 100%; max-height: 250px; object-fit: contain; border-radius: 10px;">
      </div>
    </div>
  </div>
</div>

<h2>Related Publications</h2>
<div class="section-card">
{% bibliography --query @*[topic~=bioelectronics] %}
</div>
