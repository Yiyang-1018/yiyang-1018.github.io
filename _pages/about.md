---
layout: about
title: About
permalink: /
subtitle: Undergraduate student · Beijing Foreign Studies University
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

{% assign portrait = site.static_files | where: "path", "/assets/img/yiyang-profile.jpg" | first %}
{% if portrait %}
<style>
  .personal-portrait { float: right; width: 29%; max-width: 240px; margin: 0.2rem 0 1.4rem 1.8rem; border-radius: 6px; height: auto; }
  @media (max-width: 576px) { .personal-portrait { float: none; display: block; width: 60%; max-width: 220px; margin: 0 auto 1.5rem; } }
</style>
<img class="personal-portrait" src="{{ '/assets/img/yiyang-profile.jpg' | relative_url }}" alt="Portrait of Yiyang Chen" width="960" height="1280">
{% endif %}

I am an undergraduate student at Beijing Foreign Studies University. My research interests lie in African politics, political thought, and intellectual history.

I previously studied at Lancaster University and attended a summer school at the University of Nairobi.

<div style="clear: both;"></div>


<section id="home-snapshots" aria-labelledby="snapshots-heading">
  <h2 id="snapshots-heading">Snapshots</h2>
  <figure class="snapshot-figure">
    <div class="snapshot-frame">
      <img id="snapshot-photo" src="{{ '/assets/img/snapshots/addis-presentation.webp' | relative_url }}" alt="Giving an academic presentation" decoding="async">
    </div>
    <div class="snapshot-caption-row">
      <figcaption id="snapshot-caption" aria-live="polite">Addis Ababa, November 2026</figcaption>
      <button type="button" id="snapshot-next" aria-label="Show another photograph" title="Show another photograph" hidden><i class="fa-solid fa-shuffle" aria-hidden="true"></i> Another photo</button>
    </div>
  </figure>
</section>

<style>
  #home-snapshots { clear: both; margin-top: 2rem; padding-top: 1.25rem; border-top: 1px solid var(--global-divider-color, #ddd); }
  #home-snapshots .snapshot-figure { max-width: 500px; margin: 1rem auto 0; }
  #home-snapshots .snapshot-frame { width: 100%; height: 360px; display: flex; align-items: center; justify-content: center; }
  #home-snapshots #snapshot-photo { display: block; width: auto; height: auto; max-width: 100%; max-height: 100%; object-fit: contain; border-radius: 5px; }
  #home-snapshots .snapshot-caption-row { display: flex; align-items: baseline; flex-wrap: wrap; gap: .4rem 1rem; justify-content: space-between; margin-top: .8rem; }
  #home-snapshots figcaption { font-size: .88rem; color: var(--global-text-color-light); flex: 1 1 220px; }
  #home-snapshots button { font-size: .8rem; color: var(--global-text-color); background: transparent; border: 1px solid var(--global-divider-color, #bbb); border-radius: 4px; padding: .3rem .55rem; cursor: pointer; }
  #home-snapshots button[hidden] { display: none !important; }
  #home-snapshots button:focus-visible { outline: 2px solid currentColor; outline-offset: 2px; }
  @media (max-width: 576px) { #home-snapshots .snapshot-frame { height: 310px; } }
</style>

<script>
(() => {
  const photos = [
    {src: "{{ '/assets/img/snapshots/addis-presentation.webp' | relative_url }}", caption: "Addis Ababa, November 2026", alt: "Giving an academic presentation"},
    {src: "{{ '/assets/img/snapshots/smara-tindouf.webp' | relative_url }}", caption: "Smara, Tindouf, March 2026", alt: "A photograph taken in Smara"},
    {src: "{{ '/assets/img/snapshots/samara-sunset.webp' | relative_url }}", caption: "Samara, Occupied Western Sahara, November 2025", alt: "Portrait at sunset"},
    {src: "{{ '/assets/img/snapshots/adadi-maryam.webp' | relative_url }}", caption: "Adadi Maryam Church, Ethiopia, November 2026", alt: "Visiting Adadi Maryam Church"},
    {src: "{{ '/assets/img/snapshots/mathare.webp' | relative_url }}", caption: "Mathare, Nairobi, July 2026", alt: "Holding a book in Mathare"}
  ];
  const image = document.getElementById('snapshot-photo');
  const caption = document.getElementById('snapshot-caption');
  const next = document.getElementById('snapshot-next');
  const key = 'yiyang-home-snapshot';
  let previous = -1;
  try {
    const saved = localStorage.getItem(key);
    if (saved !== null && /^\d+$/.test(saved)) previous = Number(saved);
  } catch (_) {}
  function showAnother() {
    const options = photos.map((_, i) => i).filter(i => i !== previous);
    const index = options[Math.floor(Math.random() * options.length)];
    const photo = photos[index];
    image.src = photo.src;
    image.alt = photo.alt;
    caption.textContent = photo.caption;
    previous = index;
    try { localStorage.setItem(key, String(index)); } catch (_) {}
  }
  showAnother();
  next.hidden = false;
  next.addEventListener('click', showAnother);
  window.addEventListener('pageshow', event => { if (event.persisted) showAnother(); });
})();
</script>
