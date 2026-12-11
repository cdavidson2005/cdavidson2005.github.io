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
  <div class="contact-icons">{% include social.liquid %}</div>
  <div class="contact-note">{{ site.contact_note }}</div>
</div>