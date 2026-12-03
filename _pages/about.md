---
layout: about
title: about
permalink: /
subtitle: Computer Science @ <a href="https://www.cs.ubc.ca/">UBC</a> · Vancouver, BC

profile:
  align: right
  image: birdpicture.avif
  image_circular: true

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: true
  scrollable: true
  limit: 3
---
Hello, I am Randy Zhu, a student studying computer science at the University of British Columbia.

I've been captivated by computers since I can remember, but these days,
my interests are in systems software, compilers, networking, and developer tooling.

Currently, I am thinking about starting a project to add support for operating system virutalization in XNU in the style of
[FreeBSD jails](https://freebsdfoundation.org/resource/an-introduction-to-freebsd-jails/).

Speaking of projects, you can find posts about [non-proprietary/non-embargoed projects I've worked on](/projects/) in this website.
Unfortunately, most of my low-level work is paid and under NDAs/corporate IP, so I cannot put it on this website.

Right now, I am interning at [Nexthop](https://nexthop.ai) on the customer engineering team.
While a lot of my work is under NDA, one project that isn't under NDA that I worked on was creating a disaggregated edge routing setup where the routing software ran on a seperate
device from the data plane (i.e., where all the ports and actual packet forwarding is done). This project would make it easier
for peering operators to upgrade (aka scale-up) their data planes, or control planes independently of each other. This involved implementing a gRPC based protocol called
[gRIBI](https://github.com/openconfig/gribi) on our devices.

Previously, I worked at Netgear on a new mobile hotspot device, where I re-wrote our device UI using C and LVGL and worked on a Linux kernel driver for a display controller.
Since the display driver work is under the GPL, I will likely write a blog post about that code that I worked on.

Before Netgear, I worked at a mining company called Teck Resources on software to help improve the proceesses behind copper mining.
Fun fact: I have core samples of Pyrite from Peru, and a [**literal lump of coal** from one of our old metallurgic coal sites in the Elk Valley](./assets/teck_coal.avif).

When I'm in school, I am a teaching assistant (TA), and a decent one according to the department; in May 2026 I was awarded the Undergraduate Teaching Assistant Award for excellence in teaching.
This coming term January 2027, I will be TAing UBC's compilers course. Previously, I TA'd two courses: [Introduction to Computer Systems (CPSC 213)](/cpsc213/),
and Introduction to Software Engineering (CPSC 210).

I have also done undergraduate research! I did a summer internship in the [Software Practices Lab](https://spl.cs.ubc.ca/), where I worked with Dr. Caroline Lemieux and [Kevin Liu](https://wevie.dev)
on a unit test generation tool called [ExploTest](/project/explotest). Similarly, my [undergraduate thesis](/assets/thesis.pdf) was about unit test generation, and was an empirical evaluation
on the style of unit test generation that ExploTest uses.

I complete my degree in May 2028.
