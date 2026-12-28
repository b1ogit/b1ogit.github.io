---
layout: page
title: About Me
permalink: /about/
---

<nav class="about-nav" aria-label="About sections">
  <a href="{{ '/about/' | relative_url }}"{% if page.url == '/about/' %} aria-current="page"{% endif %}>Quick bio</a>
  <a href="{{ '/about/details/' | relative_url }}"{% if page.url == '/about/details/' %} aria-current="page"{% endif %}>Detailed About</a>
</nav>

## Quick bio

A short bio will be added here.

[Read the detailed About page]({{ '/about/details/' | relative_url }})
