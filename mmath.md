---
title: Notes
photo: images/FMAB.jpg
---

## Academic Notes

<ul class="notes-list">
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
