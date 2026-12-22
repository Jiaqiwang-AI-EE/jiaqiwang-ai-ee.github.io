<style>
.more-grid {
  display: grid;
  grid-template-columns: minmax(0, 7fr) minmax(0, 3fr);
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

    <strong>MBTI-Inspired Social App Prototype</strong>

    <p>
      I’m not sure how popular MBTI (Myers-Briggs Type Indicator) is as a conversation starter elsewhere, but in China, asking someone about their MBTI type has become almost as natural as asking about their zodiac sign. While I believe human personalities are far too diverse and complex to fit into just 16 categories, I find it interesting how a simple four-letter label can spark conversations between strangers. I’ve heard MBTI come up in all sorts of settings, from events organised by diverse student communities on campus to job interviews, new employee onboarding, and even casual dinners with friends.
    </p>

    <p>
      Out of curiosity, I spent two days using Figma and its built-in AI tools to design an interactive social app prototype inspired by this cultural phenomenon. This was a fun side project exploring UI/UX design and interactive prototyping.
    </p>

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
