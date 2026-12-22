---
title: "Featured Research"
permalink: /blog/
layout: archive
author_profile: true
---
{% include base_path %}
{% for post in site.posts %}
  {% unless post.personal %}
    {% include archive-single.html type="list" %}
  {% endunless %}
{% endfor %}

<h1 class="page__title">Beyond Research</h1>

{% for post in site.posts %}
  {% if post.personal %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}