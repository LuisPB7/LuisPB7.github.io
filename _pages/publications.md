---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
excerpt: "Research by Luís Pedro Borges on neural information retrieval, learned sparse retrieval, passage re-ranking, and NLP."
---

My research spans neural information retrieval, learned sparse representations, passage re-ranking, and natural language processing. Each title links to a summary. Papers, code and data are linked where available.

{% if site.author.googlescholar %}
See also my [Google Scholar profile]({{ site.author.googlescholar }}).
{% endif %}

{% assign publications = site.publications | sort: 'date' | reverse %}
{% assign current_year = '' %}
{% for post in publications %}
  {% assign publication_year = post.date | date: '%Y' %}
  {% if post.conference_year %}{% assign publication_year = post.conference_year | append: '' %}{% endif %}
  {% if publication_year != current_year %}
<h2>{{ publication_year }}</h2>
    {% assign current_year = publication_year %}
  {% endif %}
<article class="publication-entry">
  <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
  <p>{{ post.authors | escape }}<br>{% if post.status == 'accepted' %}Accepted for {% endif %}<em>{{ post.venue | escape }}</em></p>
  <p>{{ post.excerpt | escape }}</p>
  {% if post.publication_url or post.paperurl or post.codeurl %}
  <p class="publication-links">
    {% if post.publication_url %}<a href="{{ post.publication_url }}">Publisher record</a>{% endif %}
    {% if post.paperurl %}{% if post.publication_url %} · {% endif %}<a href="{{ post.paperurl }}">{{ post.paper_label }}</a>{% endif %}
    {% if post.codeurl %}{% if post.publication_url or post.paperurl %} · {% endif %}<a href="{{ post.codeurl }}">Code and data</a>{% endif %}
  </p>
  {% endif %}
</article>
{% endfor %}
