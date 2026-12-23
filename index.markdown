---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: single 
title: "Randy Zhu"
excerpt: "Randy Zhu is a computer science student at UBC and a software engineering intern at Nexthop, interested in systems software, compilers, networking, and developer tooling."
header:
    image: "/assets/glacier-vistas-fullsize.avif"
    
author_profile: true
---
I am Randy Zhu, a student studying computer science at the University of British Columbia. I finish my degree in May 2028.

I've been captivated by computers since I can remember, but these days,
my interests are in systems software, compilers, networking, and developer tooling.

Outside of work, I enjoy hiking and cycling around Vancouver. I also love drinking and making a great cup of coffee.
I care about denser, more walkable, cycle-able and transit-oriented cities.

## Industry experience

Right now, I am interning at [Nexthop](https://nexthop.ai) on the customer engineering team.
One project I can share publicly that I worked on was a disaggregated edge routing setup where the routing software ran on a separate
device from the data plane (i.e., where all the ports and actual packet forwarding is done). This project would make it easier
for peering operators to upgrade (aka scale-up) their data planes, or control planes independently of each other. This involved implementing a gRPC-based protocol called
[gRIBI](https://github.com/openconfig/gribi) in Go on our devices.

Previously, I worked at Netgear on a new mobile hotspot device, where I re-wrote our device UI using C and LVGL and worked on a Linux kernel driver for a display controller.
Since the display driver work is under the GPL, I will likely write a blog post about that code that I worked on.

Before Netgear, I worked at a mining company called Teck Resources on software to help improve the processes behind copper mining.
Fun fact: I have core samples of pyrite from Peru, and a [**literal lump of coal** from one of our old metallurgical coal sites in the Elk Valley](./assets/teck_coal.avif).

## Academic work

When I'm in school, I am a teaching assistant (TA), and a decent one according to the department; in May 2026 I was awarded the Undergraduate Teaching Assistant Award for excellence in teaching.

This coming term (January 2027), I will be TAing UBC's compilers course (CPSC 411).
Previously, I TA'd two courses: [Introduction to Computer Systems (CPSC 213)](/cpsc213),
and Introduction to Software Engineering (CPSC 210).

I have also done undergraduate research! I did a summer internship in the [Software Practices Lab](https://spl.cs.ubc.ca/), where I worked with Dr. Caroline Lemieux and [Kevin Liu](https://wevie.dev)
on a unit test generation tool called [ExploTest](/projects/explotest). Similarly, my [undergraduate thesis](/assets/thesis.pdf) was about unit test generation, and was an empirical evaluation
on the style of unit test generation that ExploTest uses.

## Projects

You can find posts about [non-proprietary/non-embargoed projects I've worked on](/projects/) in this website.

Currently, I am working on adding support for operating system virtualization in XNU in the style of
[FreeBSD jails](https://freebsdfoundation.org/resource/an-introduction-to-freebsd-jails/), kind of like
Docker.
