---
last_modified_at: 2026-12-24
title: Projects
layout: default
permalink: /projects/
published: true
---

<div class="ProjectContainer">
{%- assign categories = "Software|Research|Robotics, AV & Media|Minecraft Mods & Plugins|AI-Assisted Experiments" | split: "|" -%}
{%- for category in categories %}
<h2 class="category">{{ category | escape }}</h2>
<div class="gallery">
{%- assign items = site.projects | where: "category", category | sort: "weight" -%}
{%- for project in items %}
<div class="projectTile">
<a href="{{ project.url | relative_url }}">
<span><h2>{{ project.title }}</h2><p>{{ project.description }}</p></span>
</a>
</div>
{%- endfor %}
</div>
{%- endfor %}
</div>
