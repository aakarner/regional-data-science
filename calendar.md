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

## Table of contents
{: #table-of-contents .fs-5 }

<nav class="calendar-toc" aria-labelledby="table-of-contents">
  <ul class="list-style-none">
  {% for module in site.modules %}
    {% assign parts = module.title | split: '&mdash;' %}
    <li>
      <a class="calendar-toc-link" href="#week-{{ forloop.index }}">
        <span><strong>Week {{ forloop.index }}</strong> {{ parts | first }}</span>
        <span>{{ parts | last }}</span>
      </a>
    </li>
  {% endfor %}
  </ul>
</nav>

{% for module in site.modules %}
{% assign parts = module.title | split: '&mdash;' %}
<section class="calendar-week" id="week-{{ forloop.index }}" aria-labelledby="{{ module.title | slugify }}">
<h2 class="fs-4" id="{{ module.title | slugify }}">Week {{ forloop.index }} ({{ parts | first }}) &mdash; {{ parts | last }}</h2>
{{ module }}
<nav class="week-nav" aria-label="Week {{ forloop.index }} navigation">
  {% unless forloop.first %}
  <a href="#week-{{ forloop.index | minus: 1 }}">← Week {{ forloop.index | minus: 1 }}</a>
  {% endunless %}
  <a href="#calendar">↑ Back to top</a>
  {% unless forloop.last %}
  <a href="#week-{{ forloop.index | plus: 1 }}">Week {{ forloop.index | plus: 1 }} →</a>
  {% endunless %}
</nav>
</section>
{% endfor %}
