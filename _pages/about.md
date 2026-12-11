---
layout: profiles
title: About
nav: true
nav_order: 3
permalink: /about/

profiles:
  - align: right
    image: profile_pic.PNG
    content: profile.md
    image_circular: false # crops the image to make it circular
    more_info: >
      <p>555 your office number</p>
      <p>123 your address street</p>
      <p>Your City, State 12345</p>
  - align: left
    image: profile_pic.PNG
    content: profile.md
    image_circular: false # crops the image to make it circular
    more_info: >
      <p>555 your office number</p>
      <p>123 your address street</p>
      <p>Your City, State 12345</p>
---

<div class="social">
  <div class="contact-icons">
    {% if site.data.socials.email %}
    <a href="mailto:{{ site.data.socials.email }}" title="Email"><i class="fa-solid fa-envelope"></i></a>
    {% endif %}
    {% if site.data.socials.linkedin_username %}
    <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}" title="LinkedIn"><i class="fa-brands fa-linkedin"></i></a>
    {% endif %}
    {% if site.data.socials.github_username %}
    <a href="https://github.com/{{ site.data.socials.github_username }}" title="GitHub"><i class="fa-brands fa-github"></i></a>
    {% endif %}
  </div>
  <div class="contact-note">{{ site.contact_note }}</div>
</div>
