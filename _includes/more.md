<style>
.more-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 28px;
  margin-bottom: 25px;
}

.more-grid h3 {
  margin-top: 0;
  margin-bottom: 12px;
}

.more-video {
  width: 100%;
  max-height: 450px;
  border-radius: 6px;
  margin-top: 10px;
}

.more-demo summary {
  cursor: pointer;
  width: fit-content;
  margin-top: 8px;
}

.more-facts {
  list-style: none;
  padding-left: 0;
}

.more-facts li {
  margin-bottom: 12px;
}

@media (max-width: 600px) {
  .more-grid {
    grid-template-columns: 1fr;
    gap: 18px;
  }
}
</style>

<h2 id="more">More</h2>

<div class="more-grid">

  <div>
    <h3>Fun Projects</h3>

    <strong>MBTI App Design</strong>

    <p>A personal project exploring mobile app
    design and interactive user experiences.</p>

    <details class="more-demo">
      <summary>Video Demo</summary>

      <video class="more-video" controls
             preload="none" playsinline>
        <source src="{{ '/assets/videos/mbti_app_design.mp4' | relative_url }}"
                type="video/mp4">
      </video>

    </details>
  </div>

  <div>
    <h3>Fun Facts</h3>

    <ul class="more-facts">
      <li>🥋 Taekwondo Black Belt</li>
      <li>🎵 Music Lover</li>
    </ul>
  </div>

</div>
