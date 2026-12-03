---
layout: default
title: Color Palette
parent: Resource
banner_image: /assets/images/color-palette-banner.png
---

<section class="banner banner-palette">
  <img src="{{ page.banner_image | relative_url }}" alt="">
  <div class="banner-content">
    <h1 id="color-palette" class="fs-9 mt-0">{{ page.title }}</h1>
    <p class="fs-6 fw-300"><em>@snoidetx</em>'s hues.</p>
  </div>
</section>

Below shows my personal color palette. Click on each color to view its detail.

<div id="palette-page" data-source="{{ '/resource/palette.json' | relative_url }}">
  <p id="palette-status" role="status"></p>
  <div id="palette-bar" class="color-palette-bar" role="group" aria-label="Palette colors" hidden></div>

  <section id="palette-preview" class="color-palette-preview" aria-label="Color preview" hidden>
    <div id="palette-preview-sample" class="color-palette-sample">
      <div class="color-palette-heading">
        <strong id="palette-preview-name" class="fs-6"></strong>
        <button id="palette-copy" type="button" class="btn color-palette-copy" aria-live="polite">Copy HEX</button>
      </div>
      <div class="color-palette-values">
        <strong>HEX</strong><span id="palette-preview-hex"></span>
        <strong>RGB</strong><span id="palette-preview-rgb"></span>
      </div>
      <p id="palette-preview-note" class="color-palette-note" hidden></p>
    </div>
  </section>

  <noscript><p>Enable JavaScript to view the color palette.</p></noscript>
</div>

## Acknowledgments

My color palette is adapted from [the study of Masataka Okabe and Kei Ito](https://jfly.uni-koeln.de/color/). It is colorblind-friendly, so everyone can appreciate its beauty! It is thus also suitable to be used in academic papers.

<p class="fw-500">😁 Fun fact: This page’s banner image is made up of these colors.</p>

<script>{% include js/resource/color_palette.js %}</script>
