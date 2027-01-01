---
layout: default
title: places
permalink: /places/
description: Map of places I have visited
nav: false
---

<link rel="stylesheet" href="{{ '/assets/leaflet/leaflet.css' | relative_url }}">
<script src="{{ '/assets/leaflet/leaflet.js' | relative_url }}"></script>

<style>
  #places-map {
    border-radius: 8px;
    height: 70vh;
    isolation: isolate;
    min-height: 380px;
    width: 100%;
  }

  html[data-theme="dark"] #places-map {
    background: #1c1c1d;
  }

  html[data-theme="dark"] #places-map .leaflet-tile-pane {
    filter: invert(1) hue-rotate(180deg) brightness(0.9) contrast(0.9);
  }

  html[data-theme="dark"] #places-map .leaflet-bar a {
    background: #2a2a2d;
    border-color: #444;
    color: #e8e8e8;
  }

  html[data-theme="dark"] #places-map .leaflet-control-attribution {
    background: rgba(28, 28, 29, 0.8);
    color: #a8a8ad;
  }

  .place-pin {
    color: #e5484d;
    font-size: 2rem;
    line-height: 1;
    text-align: center;
    text-shadow: 0 1px 4px rgba(0, 0, 0, 0.6);
  }
</style>

<div class="post">
  <header class="post-header">
    <h1 class="post-title">Places I have visited</h1>
  </header>
</div>

<div id="places-map" role="region" aria-label="Map of places I have visited"></div>

<script>
  // One line per pin: [latitude, longitude]. Add a line to add a place.
  const PLACES = [
    [30.03, 31.21], // Egypt (Giza and Cairo)
    [47.218, -1.553], // Nantes
    [48.857, 2.352], // Paris
    [39.953, -75.165], // Pennsylvania (Philadelphia)
    [40.19, -74.67], // New Jersey
    [42.95, -75.53], // New York
    [40.04, -89.2], // Illinois
    [35.78, -78.64], // North Carolina (Raleigh)
    [37.52, -78.85], // Virginia
  ];

  window.addEventListener("load", () => {
    const map = L.map("places-map", { minZoom: 2, worldCopyJump: true });

    L.tileLayer("https://tile.openstreetmap.org/{z}/{x}/{y}.png", {
      maxZoom: 19,
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
    }).addTo(map);

    const icon = L.divIcon({
      className: "place-pin",
      html: '<i class="fa-solid fa-location-dot"></i>',
      iconSize: [24, 32],
      iconAnchor: [12, 32],
    });

    // Clicking a pin zooms in on it.
    PLACES.forEach((place) => {
      L.marker(place, { icon }).addTo(map).on("click", () => map.flyTo(place, Math.max(map.getZoom() + 2, 6)));
    });

    map.fitBounds(PLACES, { padding: [40, 40] });
  });
</script>
