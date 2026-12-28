---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
  .page__title {
    margin-bottom: 0.5em !important;
  }
  .about-layout {
    display: flex;
    align-items: flex-start;
    gap: 24px;
    margin-top: 4px;
  }
  .about-photo-col {
    flex: 0 0 40%;
    max-width: 295px;
    margin-top: 4px;
  }
  .page__content .about-photo-col img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 6px;
  }
  .about-caption {
    margin-top: 6px;
    font-size: 11.5px;
    line-height: 1.38;
    color: #666;
    text-align: center;
  }
  .about-text-col {
    flex: 1;
    min-width: 0;
    font-size: 0.94em;
    line-height: 1.48;
  }
  .page__content .about-text-col p {
    margin: 0 0 0.8em 0;
  }
  .page__content .about-text-col p:last-child {
    margin-bottom: 0;
  }
  @media (max-width: 680px) {
    .about-layout {
      flex-direction: column;
      gap: 16px;
    }
    .about-photo-col {
      flex: none;
      width: 100%;
      max-width: 340px;
      margin: 0 auto;
    }
    .about-text-col {
      font-size: 1em;
    }
  }
</style>

<div class="about-layout">
  <div class="about-photo-col">
    <img src="{{ '/images/sride_collage.jpeg' | relative_url }}" alt="R/V Sally Ride (SR2620) deck operations">
    <div class="about-caption"><em>R/V Sally Ride</em> (SR2620) departed Golfito, Costa Rica on December 18, 2026, and is scheduled to arrive at MarFac in San Diego, CA on January 17, 2027.</div>
  </div>
  <div class="about-text-col">
    <p>I am a senior undergraduate at Boston College majoring in Geological Sciences. I come from a diverse background, with experience including drone photogrammetry, equatorial Atlantic bathymetry data cleaning, and a summer geology field camp in central Wyoming. For my senior thesis, I am working on a multichannel seismic dataset collected from the subducting Pacific Plate in the central Marianas to decipher the extent of serpentinization along bending-related normal faults in the outer rise.</p>
    <p>I have applied to graduate schools to focus on marine geophysics and start a Ph.D. program in Fall 2027. I am currently on my first-ever research cruise as the only undergraduate in the science party. Through this at-sea field experience building on my field camp in Wyoming, I aim to develop teamwork skills with technicians in deck operations and work directly alongside passive-source seismologists.</p>
  </div>
</div>
