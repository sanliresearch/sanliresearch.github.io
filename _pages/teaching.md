---
title: "Teaching"
layout: page
permalink: /teaching/
---

# Teaching

{% if site.data.teaching.size > 0 %}
<div class="section-card" markdown="0">
<ul class="teaching-list">
{% for course in site.data.teaching %}
<li>
<strong>{{ course.course }}</strong>{% if course.title %}: {{ course.title }}{% endif %}{% if course.term %} ({{ course.term }}){% endif %}{% if course.role %}, {{ course.role }}{% endif %}{% if course.url %} &middot; <a href="{{ course.url }}">Link</a>{% endif %}
{% if course.description %}<br><span class="text-muted">{{ course.description }}</span>{% endif %}
</li>
{% endfor %}
</ul>
</div>
{% else %}
<p class="text-muted">No courses listed yet. Add entries to <code>_data/teaching.yml</code>.</p>
{% endif %}

<h2>Thesis Supervision</h2>
<div class="section-card">
<ul>
<li><strong>L. Hu</strong>, "Resilient, Repairable and Recyclable Electronics Based on Natural Polymers", Ph.D. (Co-supervisor), Queen Mary University of London, Expected Jan. 2027.</li>
<li><strong>I. F. Ertas</strong>, "Characterization of Carbon Nanotube/Polymer Based Electrospun Nanofibers for Pressure Sensor Applications", M.Sc. (Co-supervisor), Marmara University, Oct. 2024.</li>
<li><strong>L. Li</strong>, "Implantable Soft-Actuator for Drug Delivery Applications", M.Res. (Co-supervisor), Imperial College London, Sept. 2023.</li>
<li><strong>T. Baktiroglu</strong>, "Infection-Detecting Sternal Wires", M.Sc. (Co-supervisor), Imperial College London, Sept. 2023.</li>
<li><strong>F. Cenciarelli</strong>, "NFC-Enabled Electrochemical Lateral Flow Assay Platform for In-Field Diagnostics", M.Sc. (Co-supervisor), Imperial College London, June 2023.</li>
<li><strong>Ş. P. Cinfer</strong>, "Synthesis of Force Sensitive Carbon Nanotube/Polymer Based Electrospun Flexible Nanofibers and Investigation of Electromechanical Performance", M.Sc. (Co-supervisor), Yıldız Technical University, Jan. 2022.</li>
<li><strong>T. Frick</strong>, "Development of a New Reconstruction Algorithm for Electrical Impedance Tomography Based on EIDORS", M.Sc. (Co-supervisor), Technische Universität Chemnitz, 2017.</li>
<li><strong>C. K. Gundavaram</strong>, "Piezoresistive Simulation of CNTs/Polymer-Based Nanocomposites by COMSOL Multiphysics", M.Sc. (Co-supervisor), Technische Universität Chemnitz, 2016.</li>
</ul>
</div>

