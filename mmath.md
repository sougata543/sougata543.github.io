---
title: Notes
photo: images/FMAB.jpg
---

## Academic Notes

<ul>
{% for note in site.data.notes %}
  <li>
    {% if note.file %}
      <a href="{{ note.file | relative_url | uri_escape }}">{{ note.title | escape }}</a>{% if note.instructor %} (Instructor: {% if note.instructor_url %}<a href="{{ note.instructor_url | escape }}">{{ note.instructor | escape }}</a>{% else %}{{ note.instructor | escape }}{% endif %}){% endif %}
    {% else %}
      {{ note.title | escape }}
      <ul>
      {% for doc in note.documents %}
        <li><a href="{{ doc.file | relative_url | uri_escape }}">{{ doc.title | escape }}</a></li>
      {% endfor %}
      </ul>
    {% endif %}
  </li>
{% endfor %}
</ul>

## Examination Papers

### PhD — ISI Bangalore

Exam papers from my PhD coursework at ISI Bangalore.
{% for sem in site.data.archive %}{% if sem.program == 'PhD' %}{% assign base = '/Archive/PhD/' | append: sem.path | append: '/' %}
<details class="sem">
<summary>{{ sem.label }}</summary>
<table class="subject-table"><tbody>
{%- for course in sem.courses %}{% assign dir = base | append: course %}
<tr><td>{{ course }}</td><td><div class="doc-links">
<a href="{{ dir | append: '/midsem_' | append: sem.year | append: '.pdf' | relative_url | uri_escape }}">midsem</a>
<a href="{{ dir | append: '/endsem_' | append: sem.year | append: '.pdf' | relative_url | uri_escape }}">endsem</a>
</div></td></tr>
{%- endfor %}
</tbody></table>
</details>
{% endif %}{% endfor %}

### MMath — ISI Kolkata

Exam papers from my master's coursework at ISI Kolkata.
{% for sem in site.data.archive %}{% unless sem.program == 'PhD' %}{% assign base = '/Archive/MMath/' | append: sem.path | append: '/' %}
<details class="sem">
<summary>{{ sem.label }}</summary>
<table class="subject-table"><tbody>
{%- for course in sem.courses %}{% assign dir = base | append: course %}
<tr><td>{{ course }}</td><td><div class="doc-links">
<a href="{{ dir | append: '/midsem_' | append: sem.year | append: '.pdf' | relative_url | uri_escape }}">midsem</a>
<a href="{{ dir | append: '/endsem_' | append: sem.year | append: '.pdf' | relative_url | uri_escape }}">endsem</a>
</div></td></tr>
{%- endfor %}
</tbody></table>
</details>
{% endunless %}{% endfor %}
