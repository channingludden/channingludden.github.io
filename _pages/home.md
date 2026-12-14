---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/research' | relative_url }}" class="chip">Guidance, Navigation, & Control</a>
<a href="{{ '/research' | relative_url }}" class="chip">Vehicle Dynamics</a>
<a href="{{ '/research' | relative_url }}" class="chip">Embedded Computing</a>
<a href="{{ '/research' | relative_url }}" class="chip">Numerical Optimization</a>
</div>

I am a Ph.D. candidate in Aerospace Engineering at the University of Florida at the Spacecraft Technology and Research (STAR) Laboratory.

My research interests encompass dynamics, control, computational methods, and aerospace systems. My current research emphasizes spacecraft autonomy and the integration of control algorithms with onboard computational resources.

## About Me

I worked as a systems engineer at Raytheon supporting internal research and development, proposal development, systems integration, and testing on effectors and sensors in missile defense.

My current research combines mathematical modeling, numerical simulation, control synthesis, and hardware deployment for experimental validation.

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected Publications
<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}
