---
title: "Home"
layout: homelay
permalink: /
---

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}" style="color: #1456f1; font-weight: 600;">All publications &rarr;</a></p>
</div>
{% endif %}
