---
title: Projects
permalink: /projects/
lede: Things I've built, newest first. Most started as a way to save myself or someone else some time.
---
<div class="card-grid">
{%- for project in site.data.projects %}{% include project-card.html project=project %}{% endfor %}
</div>
