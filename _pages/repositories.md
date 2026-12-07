---
layout: page
permalink: /repositories/
title: repositories
description: Open data and code accompanying my publications.
nav: true
nav_order: 4
---

{% if site.data.repositories.data_repos.size > 0 %}

## Data and code

{% for repo in site.data.repositories.data_repos %}

<div class="mb-4">
  <h3 class="mb-1"><a href="{{ repo.url }}" target="_blank" rel="noopener">{{ repo.title }}</a> <small class="text-muted">· {{ repo.host }}</small></h3>
  <p class="mb-1">{{ repo.description }}</p>
  {% if repo.paper %}<p class="mb-0"><small>Accompanies: <a href="{{ '/publications/' | relative_url }}#{{ repo.paper }}">{{ repo.paper_label }}</a></small></p>{% endif %}
</div>
{% endfor %}
{% endif %}

{% if site.data.repositories.github_users.size > 0 %}

## GitHub users

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for user in site.data.repositories.github_users %}
    {% include repository/repo_user.liquid username=user %}
  {% endfor %}
</div>

---

{% if site.repo_trophies.enabled %}
{% for user in site.data.repositories.github_users %}
{% if site.data.repositories.github_users.size > 1 %}

  <h4>{{ user }}</h4>
  {% endif %}
  <div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% include repository/repo_trophies.liquid username=user %}
  </div>

---

{% endfor %}
{% endif %}
{% endif %}

{% if site.data.repositories.github_repos.size > 0 %}

## GitHub Repositories

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
