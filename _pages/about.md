---
layout: about
title: about
permalink: /

profile: false

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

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

  .post > .post-header .post-title {
    font-weight: 700;
    margin-bottom: 1rem;
  }

  .intro-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 30%;
    gap: 2rem;
    align-items: start;
  }

  .intro-aside {
    grid-column: 2;
    grid-row: 1;
    transform: translateY(-3rem);
  }

  .intro-aside img {
    display: block;
    width: 100%;
    border-radius: 0.5rem;
  }

  .intro-copy {
    grid-column: 1;
    grid-row: 1;
  }

  .intro-social {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 0.75rem;
    margin-top: 0.75rem;
    white-space: nowrap;
  }

  .intro-social a {
    font-size: 2.0rem;
    margin: 0;
    color: #000;
  }

  .research-section {
    margin-top: 0;
    padding-top: 0.0rem;
  }

  .research-heading {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    margin-bottom: 2rem;
  }

  .research-heading h2,
  .research-subtitle {
    margin: 0;
  }

  .research-subtitle {
    font-size: 1.1rem;
    line-height: 1.4;
  }

  .research-item {
    display: flex;
    gap: 2rem;
    align-items: flex-start;
    margin: 2rem 0;
  }

  .research-media {
    flex: 0 0 320px;
    width: 320px;
    max-width: 100%;
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .research-media img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 0.5rem;
  }

  .research-description {
    flex: 1;
  }

  .research-description h3 {
    margin-top: 0;
  }

  @media (max-width: 768px) {
    .intro-layout {
      grid-template-columns: 1fr;
    }

    .intro-aside,
    .intro-copy {
      grid-column: 1;
    }

    .intro-aside {
      grid-row: 1;
      justify-self: center;
      max-width: 320px;
      transform: none;
    }

    .intro-copy {
      grid-row: 2;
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

<div class="intro-layout">
  <aside class="intro-aside">
    <img src="{{ '/assets/img/jiali-chen-profile.jpg' | relative_url }}" alt="Portrait of Jiali Chen">
    <div class="intro-social">
      <a href="mailto:{{ site.data.socials.email }}" aria-label="Email"><i class="fa-solid fa-envelope"></i></a>
      <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}/" aria-label="LinkedIn"><i class="fa-brands fa-linkedin"></i></a>
      <a href="{{ site.data.socials.custom_social.url }}" aria-label="GitHub"><i class="fa-brands fa-github"></i></a>
    </div>
  </aside>
  <div class="intro-copy">
    <p>I am a fourth-year Electrical Engineering student with a minor in Data Science Engineering at UCLA, in the <a href="https://chentangmark.github.io/lab/">Trustworthy Autonomous Mobility Systems (TAMS) Lab</a> under <a href="https://chentangmark.github.io/">Chen Tang</a>. At TAMS Lab, I have the honor of working on autonomous navigation and legged loco-manipulation. I was also a researcher at the <a href="https://mobility-lab.seas.ucla.edu/">Mobility Lab</a> at UCLA, contributing to the nuReasoning, a large-scale dataset and benchmark for long-tail autonomous driving.</p>
    <p>My research interests span robotic locomotion and manipulation, autonomous navigation, perception, and controls. My long-term goal is to develop safe, robust, and adaptable embodied systems that act reliably in complex, dynamic physical environments.</p>
  </div>
</div>

<section class="research-section">
<div class="research-heading">
  <h2>Research</h2>
  <p class="research-subtitle"><a href="https://chentangmark.github.io/lab/">Trustworthy Autonomous Mobility Systems (TAMS) Lab</a></p>
</div>

<div class="research-item">
  <div class="research-media">
    <img src="{{ '/assets/img/research-reach-manipulation.gif' | relative_url }}" alt="Simulated quadruped robot reaching toward a ball with a mounted arm">
  </div>
  <div class="research-description">
    <h3>Quadruped Mobile Manipulation</h3>
    <p>A mobile manipulator coordinates a quadruped base and mounted arm to reach toward and interact with objects. These experiments explore robust loco-manipulation in both simulated and constrained, real-world environments.</p>
  </div>
</div>

<div class="research-item">
  <div class="research-media">
    <img src="{{ '/assets/img/research-obstacle-navigation-cropped.gif' | relative_url }}" alt="Quadruped robot navigating around cardboard box obstacles">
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

</section>
