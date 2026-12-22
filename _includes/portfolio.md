
<style>
.research-portfolio .bibliography {
    padding: 0;
    margin: 0;
}

.research-portfolio .bibliography > li {
    list-style: none;
    margin-bottom: 28px;
    padding: 0;
}

.research-portfolio .portfolio-row {
    display: grid;
    grid-template-columns: 32% minmax(0, 1fr);
    gap: 20px;
    align-items: start;
}

.research-portfolio .portfolio-image {
    width: 100%;
    aspect-ratio: 4 / 3;
    overflow: hidden;
    border-radius: 6px;
}

.research-portfolio .portfolio-image img {
    display: block;
    width: 100%;
    height: 100%;
    max-height: none;
    object-fit: cover;
}

.research-portfolio .portfolio-video-button {
    display: inline-block;
    margin-top: 8px;
    padding: 4px 10px;
    border: 1px solid currentColor;
    border-radius: 4px;
    background: transparent;
    color: inherit;
    font: inherit;
    font-size: 0.85em;
    cursor: pointer;
}

.research-portfolio .portfolio-video-button:hover {
    opacity: 0.7;
}

.research-portfolio .portfolio-player {
    margin-top: 16px;
    text-align: center;
}

.research-portfolio .portfolio-player video {
    display: block;
    width: 100%;
    max-height: 70vh;
    margin: 0 auto;
    border-radius: 6px;
    background: #000;
}

@media (max-width: 600px) {
    .research-portfolio .portfolio-row {
        grid-template-columns: 1fr;
        gap: 12px;
    }
}
</style>

<h2 id="research-portfolio" class="publications-heading">Research Portfolio</h2>

<div class="publications research-portfolio">
<ol class="bibliography">
{% for link in site.data.portfolio.main %}
<li>
  <div class="portfolio-row">
    <div class="portfolio-image">
      {% if link.image %}
      <img src="{{ link.image }}"
           alt="{{ link.title | strip_html | escape }}"
           style="object-position: {{ link.image_position | default: '50% 50%' }};"
           loading="lazy">
      {% endif %}
    </div>
    <div class="portfolio-content">
      <div class="title">{{ link.title }}</div>
      <div class="author">{{ link.authors }}</div>
      <div class="periodical">
        <em>{{ link.conference }}</em>
      </div>
      {% if link.description %}
      <p style="font-size: 0.9em; line-height: 1.6; margin-top: 10px; margin-bottom: 8px; font-weight: normal;">
        {{ link.description }}
      </p>
      {% endif %}
      {% if link.video %}
      <button type="button"
              class="portfolio-video-button"
              aria-controls="portfolio-video-{{ forloop.index }}"
              aria-expanded="false"
              onclick="togglePortfolioVideo(this)">
        &#9654; Video
      </button>
      {% endif %}
    </div>
  </div>
  {% if link.video %}
  <div id="portfolio-video-{{ forloop.index }}"
       class="portfolio-player"
       hidden>
    <video controls playsinline preload="none">
      <source src="{{ link.video }}" type="video/mp4">
      Your browser does not support HTML5 video.
    </video>
  </div>
  {% endif %}
</li>
{% endfor %}
</ol>
</div>

<script>
function togglePortfolioVideo(button) {
    const player = document.getElementById(
        button.getAttribute('aria-controls')
    );

    if (player.hidden) {
        player.hidden = false;
        button.setAttribute('aria-expanded', 'true');
        button.textContent = 'Hide Video';
    } else {
        player.querySelector('video').pause();
        player.hidden = true;
        button.setAttribute('aria-expanded', 'false');
        button.textContent = '\u25B6 Video';
    }
}
</script>
