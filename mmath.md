---
title: Notes
photo: images/FMAB.jpg
---

## Notes

<ul class="notes-list" style="list-style-type: disc;">
{% for note in site.data.notes %}
  {% unless note.type == 'lecture' %}
  <li style="display: list-item;">
    {% if note.file %}
      <a href="{{ note.file | relative_url | uri_escape }}">{{ note.title | escape }}</a>
    {% else %}
      {{ note.title | escape }}
      <ul>
      {% for doc in note.documents %}
        <li><a href="{{ doc.file | relative_url | uri_escape }}">{{ doc.title | escape }}</a></li>
      {% endfor %}
      </ul>
    {% endif %}
    {% if note.description and note.description != empty %}
      <div class="note-description">{{ note.description | markdownify }}</div>
    {% endif %}
  </li>
  {% endunless %}
{% endfor %}
</ul>

## Lecture Notes

<ul class="notes-list" style="list-style-type: disc;">
{% for note in site.data.notes %}
  {% if note.type == 'lecture' %}
  <li style="display: list-item;">
    <a href="{{ note.file | relative_url | uri_escape }}">{{ note.title | escape }}</a>{% if note.instructor %} [{% if note.instructor_url %}<a href="{{ note.instructor_url | escape }}">{{ note.instructor | escape }}</a>{% else %}{{ note.instructor | escape }}{% endif %}]{% endif %}
    {% if note.description and note.description != empty %}
      <div class="note-description">{{ note.description | markdownify }}</div>
    {% endif %}
  </li>
  {% endif %}
{% endfor %}
</ul>

## Exam Papers

{% for sem in site.data.archive %}
{% assign program = sem.program | default: 'MMath' %}
{% assign base = '/Archive/' | append: program | append: '/' | append: sem.path | append: '/' %}
<details class="sem">
<summary>{{ program | escape }} · {{ sem.label | escape }}</summary>
<table class="subject-table"><tbody>
{%- for course in sem.courses %}{% assign dir = base | append: course %}
<tr><td>{{ course | escape }}</td><td><div class="doc-links">
<a href="{{ dir | append: '/midsem_' | append: sem.year | append: '.pdf' | relative_url | uri_escape }}">Midsem</a>
<a href="{{ dir | append: '/endsem_' | append: sem.year | append: '.pdf' | relative_url | uri_escape }}">Endsem</a>
</div></td></tr>
{%- endfor %}
</tbody></table>
</details>
{% endfor %}
