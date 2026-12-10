
<h2 id="research-portfolio" class="publications-heading">Research Portfolio</h2>

<div class="publications">
<ol class="bibliography">

{% for link in site.data.portfolio.main %}

<li>
<div class="pub-row">

  <div class="col-sm-3 abbr{% unless link.image %} no-teaser{% endunless %}">
    {% if link.image %}
    <img src="{{ link.image }}" class="teaser img-fluid z-depth-1" alt="{{ link.title | strip_html | escape }}" loading="lazy">
    {% endif %}
  </div>

  <div class="col-sm-9">

    <div class="title">{{ link.title }}</div>

    <div class="author">{{ link.authors }}</div>

    <div class="periodical">
      <em>{{ link.conference }}</em>
    </div>

    <div class="links">

      {% if link.video %}
      <a href="{{ link.video }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">
        &#9654; Video
      </a>
      {% endif %}

      {% if link.notes %}
      <strong><i class="notes">{{ link.notes }}</i></strong>
      {% endif %}

    </div>

  </div>

</div>
</li>
<br>

{% endfor %}

</ol>
</div>
