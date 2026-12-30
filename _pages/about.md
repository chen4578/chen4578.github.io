---
layout: about
title: about
permalink: /

profile:
  align: right
  image: jiali-chen-profile.jpg
  image_circular: false # crops the image to make it circular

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

  .post {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 30%;
    column-gap: 2rem;
    align-items: start;
  }

  .post > .post-header {
    grid-column: 1;
    grid-row: 1;
  }

  .post > .post-header .post-title {
    font-weight: 700;
  }

  .post > article {
    display: contents;
  }

  .post > article > .profile {
    grid-column: 2;
    grid-row: 1;
    float: none;
    width: auto;
    margin: 0;
  }

  .post > article > .clearfix {
    grid-column: 1;
    grid-row: 2;
  }

  .post > article > .social {
    grid-column: 2;
    grid-row: 2;
    margin-top: 1rem;
    text-align: center;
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
    display: flex;
    flex-direction: column;
    gap: 1rem;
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
    .post {
      grid-template-columns: 1fr;
    }

    .post > .post-header,
    .post > article > .profile,
    .post > article > .social,
    .post > article > .clearfix {
      grid-column: 1;
    }

    .post > .post-header {
      grid-row: 1;
    }

    .post > article > .profile {
      grid-row: 2;
      justify-self: center;
      max-width: 320px;
    }

    .post > article > .social {
      grid-row: 3;
    }

    .post > article > .clearfix {
      grid-row: 4;
    }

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
    <img src="{{ '/assets/img/research-reach-manipulation.gif' | relative_url }}" alt="Simulated quadruped robot reaching toward a ball with a mounted arm">
  </div>
  <div class="research-description">
    <h3>Simulated Quadruped Mobile </h3>
    <p>A mobile manipulator coordinates a quadruped base and mounted arm to reach toward and interact with objects. These experiments explore robust loco-manipulation in both simulated and constrained, real-world environments.</p>
  </div>
</div>

<div class="research-item">
  <div class="research-media">
    <img src="{{ '/assets/img/research-obstacle-navigation.gif' | relative_url }}" alt="Quadruped robot navigating around cardboard box obstacles">
  </div>
  <div class="research-description">
    <h3>Quadruped Autonomous Obstacle Avoidance and Navigation</h3>
    <p>A quadruped robot moves through an indoor obstacle course formed by cardboard boxes, demonstrating legged locomotion and navigation around changing obstacles.</p>
  </div>
</div>

<div class="research-item">
  <div class="research-media">
    <img src="{{ '/assets/img/research-arm-manipulation.gif' | relative_url }}" alt="Quadruped robot using a mounted arm to manipulate a box">
  </div>
  <div class="research-description">
    <h3>Robotic Arm Manipulation</h3>
    <p>A mobile manipulator coordinates a quadruped base and mounted arm to reach toward and interact with a box on an elevated platform. This work explores robust loco-manipulation in constrained, real-world environments.</p>
  </div>
</div>
