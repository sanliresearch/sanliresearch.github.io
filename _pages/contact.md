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
          <a href="https://www.lsbu.ac.uk" target="_blank">London South Bank University</a>, London, SE1 0AA, UK
        </div>
      </li>

      <li>
        <span class="contact-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M11.99 2C6.47 2 2 6.48 2 12s4.47 10 9.99 10C17.52 22 22 17.52 22 12S17.52 2 11.99 2zM12 20c-4.42 0-8-3.58-8-8s3.58-8 8-8 8 3.58 8 8-3.58 8-8 8zm.5-13H11v6l5.25 3.15.75-1.23-4.5-2.67z"/></svg>
        </span>
        <div>
          Book a slot online below or email to schedule a meeting.<br>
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

    <div id="lsbu-map-container" class="contact-map" style="height: 290px; width: 100%;"></div>

    <!-- Google Calendar Randevu ve Müsaitlik Alanı -->
    <div style="background: linear-gradient(120deg, #edf2fc 45%, #e1ebff 100%); border: 1px solid rgba(20, 86, 241, 0.16); border-radius: 16px; padding: 1.35rem; margin-top: 1.75rem;">
      <div style="display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 0.85rem; margin-bottom: 1rem;">
        <div>
          <h2 style="margin: 0; font-size: 1.2rem; color: #0f172a;">Meeting Schedule &amp; Booking</h2>
          <p style="margin: 0.25rem 0 0 0; font-size: 0.9rem; color: #475569;">
            Select an available time slot below to book a meeting directly.
          </p>
        </div>
        <a href="BURAYA_GOOGLE_CALENDAR_LINKINI_YAPISTIRIN" target="_blank" rel="noopener" style="background-color: #1456f1; color: #ffffff; padding: 0.5rem 1rem; border-radius: 10px; font-weight: 600; font-size: 0.88rem; text-decoration: none;">
          Open in Google Calendar &rarr;
        </a>
      </div>

      <div style="border-radius: 12px; overflow: hidden; border: 1px solid rgba(20, 86, 241, 0.14); background: #ffffff;">
        <iframe src="BURAYA_GOOGLE_CALENDAR_LINKINI_YAPISTIRIN" style="border: 0; width: 100%; height: 540px;" frameborder="0"></iframe>
      </div>
    </div>
  </div>
</div>

<script>
(function() {
  var css = document.createElement("link");
  css.rel = "stylesheet";
  css.href = "https://" + "cdnjs.cloudflare.com" + "/ajax/libs/leaflet/1.9.4/leaflet.min.css";
  document.head.appendChild(css);

  var js = document.createElement("script");
  js.src = "https://" + "cdnjs.cloudflare.com" + "/ajax/libs/leaflet/1.9.4/leaflet.min.js";
  js.onload = function() {
    var map = L.map("lsbu-map-container").setView([51.4982, -0.1023], 15);
    L.tileLayer("https://" + "tile.openstreetmap.org" + "/{z}/{x}/{y}.png", {
      maxZoom: 19,
      attribution: "&copy; OpenStreetMap"
    }).addTo(map);
    L.marker([51.4982, -0.1023]).addTo(map)
      .bindPopup("<strong>London South Bank University</strong><br>Tower Block, London SE1 0AA")
      .openPopup();
    setTimeout(function() { map.invalidateSize(); }, 300);
  };
  document.head.appendChild(js);
})();
</script>
