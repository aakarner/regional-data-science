---
layout: page
title: Calendar
description: >-
    Spring 2027 readings, discussions, R labs, and our class report on Project Connect.
---

# Calendar

In 2022, we asked what it would take to make Project Connect just. Five years later, I'd like us to take stock. Where have we made headway, gotten tripped up, or genuinely gone backwards? And what, if anything, did we get wrong the first time around?

Plan on **6–8 hours a week outside of class**. For our discussions, bring the readings with you. There's no reading response to turn in ahead of time. Starting March 4, you'll spend more of that time working in R, reviewing policy decisions, and writing our report.

[See the semester at a glance]({{ '/syllabus/' | relative_url }}#course-outline) · [The four books]({{ '/syllabus/' | relative_url }}#required-links)

{% for module in site.modules %}
{% assign parts = module.title | split: '&mdash;' %}
<h1 class="fs-4" id="{{ module.title | slugify }}" style="font-weight: bold; text-decoration: underline;">Week {{ forloop.index }} ({{ parts | first }}) &mdash; {{ parts | last }}</h1>
{{ module }}
{% endfor %}
