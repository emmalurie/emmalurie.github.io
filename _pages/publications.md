---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
selected:
  - /publication/2026-chatgpt-ads
  - /publication/2026-federal-ai-transparency
  - /publication/2020-voter-centered-audits
selected_preprints:
  - /publication/preprint-llm-content-moderation
  - /publication/preprint-doxxing
---

{% include base_path %}

<h2>Selected Papers</h2>
{% for slug in page.selected %}
{% for post in site.publications %}
{% if post.permalink == slug %}
{% include pub-entry.html %}
{% endif %}
{% endfor %}
{% endfor %}

<h2>Selected Preprints</h2>
{% for slug in page.selected_preprints %}
{% for post in site.publications %}
{% if post.permalink == slug %}
{% include pub-entry.html %}
{% endif %}
{% endfor %}
{% endfor %}

<h2>All Publications</h2>
{% if site.publication_category %}
  {% for category in site.publication_category %}
    {% assign title_shown = false %}
    {% assign posts = site.publications | where: "category", category[0] | sort: "date" | reverse %}
    {% for post in posts %}
      {% unless title_shown %}
<h3>{{ category[1].title }}</h3>
        {% assign title_shown = true %}
      {% endunless %}
{% include pub-entry.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% assign posts = site.publications | sort: "date" | reverse %}
  {% for post in posts %}
{% include pub-entry.html %}
  {% endfor %}
{% endif %}
