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
    margin-top: -5rem;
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

  @media (min-width: 769px) {
    .post > .post-header .post-title,
    .intro-copy {
      transform: translateX(-1rem);
    }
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
    width: calc(100% + 2rem);
    margin-left: -1rem;
    margin-right: -1rem;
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
    font-size: 1.5rem;
    line-height: 1.4;
  }

  .research-item {
    display: flex;
    gap: 2rem;
    align-items: flex-start;
    margin: 2rem 0;
  }

  .research-media {
    flex: 0 0 360px;
    width: 360px;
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

  .research-video {
    width: 100%;
  }

  .research-video img {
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
    color: #000;
    font-size: 1.5rem;
    line-height: 1.3;
  }

  .research-description h3 a {
    color: #000;
    text-decoration: none;
  }

  .research-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1rem;
    margin-bottom: 0;
  }

  .projects-section {
    margin-top: 3rem;
    width: calc(100% + 2rem);
    margin-left: -1rem;
    margin-right: -1rem;
  }

  .projects-section h2 {
    margin-bottom: 1rem;
  }

  .project-item {
    display: flex;
    gap: 2rem;
    align-items: flex-start;
    margin: 2rem 0;
  }

  .project-media {
    flex: 0 0 360px;
    width: 360px;
    max-width: 100%;
  }

  .project-media img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 0.5rem;
  }

  .project-description {
    flex: 1;
  }

  .project-description h3 {
    margin-top: 0;
    color: #000;
    font-size: 1.5rem;
    line-height: 1.3;
  }

  @media (max-width: 768px) {
    .research-section,
    .projects-section {
      width: 100%;
      margin-left: 0;
      margin-right: 0;
    }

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
      margin-top: 0;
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

    .nureasoning-item .research-media {
      flex-basis: auto;
      width: 100%;
    }

    .project-item {
      flex-direction: column;
      gap: 1rem;
    }

  .project-media {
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
    <p>My research interests span robotic locomotion and manipulation, autonomous navigation, perception, and controls. My long-term goal is to engineer safe and robust embodied systems that act reliably in complex, dynamic physical environments.</p>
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
    <h3>Quadruped Loco-Manipulation</h3>
    <p>Coordinating a quadruped base and mounted arm to reach toward and interact with objects. I investigated reinforcement learning techniques that leverage cooperative policies to extend the manipulation workspace beyond that of a stationary base in a simulated environment.</p>
  </div>
</div>

<div class="research-item">
  <div class="research-media">
    <img src="{{ '/assets/img/research-obstacle-navigation-cropped.gif' | relative_url }}" alt="Quadruped robot navigating around cardboard box obstacles">
  </div>
  <div class="research-description">
    <h3>Quadruped Autonomous Navigation</h3>
    <p>Enabling a quadrupedal robot to localize itself within a pre-mapped environment, safely navigate toward a desired goal and pose, and avoid obstacles. I incorporated curvature-dependent velocity regulation, acceleration ramping, and path smoothing to achieve fluid locomotion. Even in confined spaces, the system achieves navigation of up to 0.6 m/s.</p>
  </div>
</div>

<div class="research-item">
  <div class="research-media">
    <img src="{{ '/assets/img/research-arm-manipulation.gif' | relative_url }}" alt="Quadruped robot using a mounted arm to manipulate a box">
  </div>
  <div class="research-description">
    <h3>Robotic Arm Manipulation</h3>
    <p>Bridging robotic perception and physical interaction. By interpreting visual and depth observations, the system identifies target objects, reconstructs their spatial geometry, generates feasible grasp poses, and executes planned arm trajectories, allowing for autonomous manipulation of objects in its surroundings.</p>
  </div>
</div>

<div class="research-item">
  <div class="research-media research-video">
    <img src="{{ '/assets/img/research-lab-demonstration.gif' | relative_url }}" alt="Lab demonstration with robotic arms and a handheld controller">
  </div>
  <div class="research-description">
    <h3>Robotic Arm Teleoperation</h3>
    <p>Integrating a GELLO leader arm with a PiPER robotic arm to support previously unsupported hardware. This involved establishing CAN communication, implementing a ROS 2 architecture, and calibrating the leader and follower arms for synchronized motion. The system serves as a demonstration-collection platform for training and evaluating various manipulation policies, especially Vision-Language-Action (VLA) models.</p>
  </div>
</div>

<p class="research-subtitle"><a href="https://mobility-lab.seas.ucla.edu/">Mobility Lab</a></p>

<div class="research-item nureasoning-item">
  <div class="research-media">
    <img src="{{ '/assets/img/nureasoning-overview.png' | relative_url }}" alt="Overview of the nuReasoning long-tail autonomous driving dataset and benchmark">
  </div>
  <div class="research-description">
    <h3><a href="https://arxiv.org/abs/2605.31572">nuReasoning: A Reasoning-Centric Dataset and Benchmark for Long-Tail Autonomous Driving</a></h3>
    <p>A large-scale real-world dataset and benchmark for reasoning-centric autonomous driving, with long-tail driving clips and spatial, decision, and counterfactual reasoning annotations.</p>
    <p class="research-links">
      <a href="https://arxiv.org/abs/2605.31572">Paper</a>
      <a href="https://nureasoning.github.io/">Project Page</a>
      <a href="https://huggingface.co/datasets/nureasoning/nuReasoning">Dataset</a>
      <a href="https://nuscenes.org/nureasoning">nuScenes</a>
    </p>
  </div>
</div>

</section>

<section class="projects-section">
  <h2>Projects</h2>
  <div class="project-item">
    <div class="project-media">
      <img src="{{ '/assets/img/x1-bruin-bear-obstacle-avoidance.gif' | relative_url }}" alt="X1 Bruin Bear straight-line obstacle avoidance demonstration">
    </div>
    <div class="project-description">
      <h3>X1 Bruin Bear</h3>
      <p>Simulating quadrupedal locomotion and sensor-based obstacle avoidance in MuJoCo. The robot uses distance measurements from three rangefinders to detect nearby obstacles, adjust its heading, and maneuver through obstacle-filled environments.</p>
      <p class="research-links">
        <a href="https://github.com/UCLAX1/BruinBear" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a href="https://www.asmebruins.com/x1" target="_blank" rel="noopener noreferrer">Project Page</a>
      </p>
    </div>
  </div>
  <div class="project-item">
    <div class="project-media">
      <img src="{{ '/assets/img/robotic-claw-block-picking.gif' | relative_url }}" alt="Robotic claw picking up a block">
    </div>
    <div class="project-description">
      <h3>Gesture-Controlled Robotic Arm</h3>
      <p>Exploring natural human-robot interaction through a simulated robotic arm. I contributed to creating a real-time hand tracking and gesture recognition pipeline that maps palm movements to robot movements and interprets a closed fist as a grasp command.</p>
    </div>
  </div>
  <div class="project-item">
    <div class="project-media">
      <img src="{{ '/assets/img/robotic-arm-manipulation-demos.gif' | relative_url }}" alt="Robotic arm stacking cubes, assembling a nut, and opening a door">
    </div>
    <div class="project-description">
      <h3>PID-Based Robotic Manipuation</h3>
      <p>Applying classical feedback control to robotic manipulation tasks. I developed a reusable PID controller for end-effector pose tracking and designed task-specific policies for block stacking, nut assembly, and door opening across randomized object configurations in simulation.</p>
    </div>
  </div>
  <div class="project-item">
    <div class="project-media">
      <img src="{{ '/assets/img/calibration-demo.gif' | relative_url }}" alt="Robotic system calibration demonstration">
    </div>
    <div class="project-description">
      <h3>Vision-Guided Manipulation</h3>
      <p>Connecting visual perception with robotic manipulation. I estimated rigid transformations between camera and robot coordinate frames using RGB-D observations and known gripper positions.The calibrated system localizes target objects in 3D space and performs autonomous grasping.</p>
    </div>
  </div>
</section>
