---
layout: about
title: about
permalink: /
subtitle: <a href='#'>Affiliations</a>. Address. Contacts. Motto. Etc.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>555 your office number</p>
    <p>123 your address street</p>
    <p>Your City, State 12345</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<style>
  body > header {
    display: none;
  }

  body.fixed-top-nav {
    padding-top: 0;
  }

  .research-item {
    display: flex;
    gap: 2rem;
    align-items: flex-start;
    margin: 2rem 0;
  }

  .research-media {
    flex: 0 0 36%;
    max-width: 320px;
  }

  .research-media img {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    object-fit: cover;
    border-radius: 0.5rem;
  }

  .research-description {
    flex: 1;
  }

  .research-description h3 {
    margin-top: 0;
  }

  @media (max-width: 768px) {
    .research-item {
      flex-direction: column;
      gap: 1rem;
    }

    .research-media {
      flex-basis: auto;
      max-width: none;
      width: 100%;
    }
  }
</style>

I am a fourth-year Electrical Engineering student with a minor in Data Science Engineering at UCLA, in the [Trustworthy Autonomous Mobility Systems (TAMS) Lab](https://chentangmark.github.io/lab/) under [Chen Tang](https://chentangmark.github.io/). At TAMS Lab, I have the honor of working on autonomous navigation and legged loco-manipulation. I was also a researcher at the [Mobility Lab](https://mobility-lab.seas.ucla.edu/) at UCLA, contributing to the nuReasoning, a large-scale dataset and benchmark for long-tail autonomous driving.

My research interests span robotic locomotion and manipulation, autonomous navigation, perception, and controls. My long-term goal is to develop safe, robust, and adaptable embodied systems that act reliably in complex, dynamic physical environments.

## Research

<div class="research-item">
  <div class="research-media">
    <img src="{{ '/assets/img/research-placeholder.svg' | relative_url }}" alt="Replace with a photo or GIF for this research project">
  </div>
  <div class="research-description">
    <h3>Research project title</h3>
    <p>Replace this text with a short description of your research project, its goal, and your contribution.</p>
    <p><strong>Lab:</strong> Add the lab, collaborators, or project link here.</p>
  </div>
</div>
