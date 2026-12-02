---
title: "Contact"
layout: page
permalink: /contact/
---

<div class="contact-layout" markdown="0">
  <div class="contact-heading">
    <h1 style="margin: 0;">Contact</h1>
  </div>

  <div class="contact-details">
    <ul class="contact-list">
      <li>
        <span class="contact-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"/></svg>
        </span>
        <a href="mailto:{{ site.email }}">{{ site.email }}</a>
      </li>

      <li>
        <span class="contact-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M6.62 10.79a15.05 15.05 0 0 0 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
        </span>
        <a href="tel:+442078157410">+44 (0)20 7815 7410</a>
      </li>

      <li>
        <span class="contact-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5a2.5 2.5 0 0 1 0-5 2.5 2.5 0 0 1 0 5z"/></svg>
        </span>
        <div>
          Tower Block, Division of Electrical and Electronic Engineering,<br>
          <a href="https://lsbu.ac.uk" target="_blank">London South Bank University</a>, London, SE1 0AA, UK
        </div>
      </li>

      <li>
        <span class="contact-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M11.99 2C6.47 2 2 6.48 2 12s4.47 10 9.99 10C17.52 22 22 17.52 22 12S17.52 2 11.99 2zM12 20c-4.42 0-8-3.58-8-8s3.58-8 8-8 8 3.58 8 8-3.58 8-8 8zm.5-13H11v6l5.25 3.15.75-1.23-4.5-2.67z"/></svg>
        </span>
        <div>
          Please email to book an appointment.<br>
          Office Hours: Mon &amp; Wed 09:00–10:00
        </div>
      </li>

      {% if site.links.linkedin and site.links.linkedin != "" %}
      <li>
        <span class="contact-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/></svg>
        </span>
        <a href="{{ site.links.linkedin }}" target="_blank">Connect on LinkedIn</a>
      </li>
      {% endif %}
    </ul>

    <a href="https://google.com" target="_blank" class="contact-map-card" aria-label="Open London South Bank University on Google Maps">
      <svg class="contact-map-bg" viewBox="0 0 800 240" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
        <rect width="800" height="240" fill="#eef3ff"/>
        <!-- River Thames -->
        <path d="M0,55 Q240,25 460,65 T800,45 L800,82 Q460,102 240,62 T0,92 Z" fill="#cfe0ff"/>
        <!-- Street Grid -->
        <g stroke="#ffffff" stroke-width="4" fill="none">
          <path d="M120,0 L190,240"/>
          <path d="M340,0 L390,240"/>
          <path d="M540,0 L490,240"/>
          <path d="M0,145 L800,125"/>
          <path d="M0,195 L800,180"/>
        </g>
        <!-- LSBU Pin -->
        <circle cx="465" cy="142" r="24" fill="#1456f1" fill-opacity="0.16"/>
        <circle cx="465" cy="142" r="9" fill="#1456f1" stroke="#ffffff" stroke-width="3"/>
      </svg>
      <div class="contact-map-badge">
        <span style="font-weight: 700; color: #14151a;">London South Bank University</span>
        <span style="font-size: 0.88rem; color: #4b5563;">Tower Block, 103 Borough Rd, London SE1 0AA</span>
        <span style="font-size: 0.9rem; font-weight: 600; color: #1456f1; margin-top: 0.25rem;">Open in Google Maps &rarr;</span>
      </div>
    </a>
  </div>
</div>
