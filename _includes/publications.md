<h2 id="publications" style="margin: 2px 0px -15px;">Publications</h2>

<div class="publications">
{% assign publication_groups = site.data.publications.main | group_by: "topic" %}
{% for group in publication_groups %}
{% if site.data.publications.hidden_topics contains group.name %}
{% continue %}
{% endif %}
{% if group.name != "" %}
<h3 id="publications-{{ group.name | slugify }}">{{ group.name | escape }}</h3>
{% endif %}
{% assign accepted_papers = group.items | where_exp: "paper", "paper.accepted != false" %}
{% assign other_papers = group.items | where_exp: "paper", "paper.accepted == false" %}
{% assign ordered_papers = accepted_papers | concat: other_papers %}
<ol class="bibliography">

{% for link in ordered_papers %}

<li>
<div class="pub-row">
  <div class="col-sm-3 abbr" style="position: relative;padding-right: 15px;padding-left: 15px;">
    {% if link.image %} 
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" style="width=100;height=40%">
    {% if link.conference_short %} 
    <abbr class="badge">{{ link.conference_short }}</abbr>
    {% endif %}
    {% endif %}
  </div>
  <div class="col-sm-9" style="position: relative;padding-right: 15px;padding-left: 20px;">
      <div class="title"><a href="{{ link.pdf }}">{{ link.title }}</a></div>
      {% assign authors = link.authors | split: ", " %}
      {% assign displayed_authors = link.authors %}
      {% if authors.size > 6 %}
      {% assign displayed_authors = authors | slice: 0, 6 | join: ", " | append: ", et al." %}
      {% endif %}
      <div class="author">{{ displayed_authors }}</div>
      <div class="periodical"><em>{{ link.conference }}</em>
      </div>
    <div class="links">
      {% if link.pdf %} 
      <a href="{{ link.pdf }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">PDF</a>
      {% endif %}
      {% if link.code %} 
      <a href="{{ link.code }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Code</a>
      {% endif %}
      {% if link.blog %} 
      <a href="{{ link.blog }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Blog</a>
      {% endif %}
      {% if link.page %} 
      <a href="{{ link.page }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">Project Page</a>
      {% endif %}
      {% if link.bibtex %} 
      <a href="{{ link.bibtex }}" class="btn btn-sm z-depth-0" role="button" target="_blank" style="font-size:12px;">BibTex</a>
      {% endif %}
      {% if link.notes %} 
      <strong> <i style="color:#e74d3c">{{ link.notes }}</i></strong>
      {% endif %}
      {% if link.others %} 
      {{ link.others }}
      {% endif %}
    </div>
  </div>
</div>
</li>
<br>

{% endfor %}

</ol>
{% endfor %}
</div>
