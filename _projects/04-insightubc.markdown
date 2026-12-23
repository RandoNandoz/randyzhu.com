---
title: InsightUBC
excerpt: "InsightUBC is a UBC campus explorer built for CPSC 310: scraped room data, a custom query language and interpreter, an Express.js API, and a React frontend."
layout: single
permalink: /projects/insightubc
collection: projects
header:
    teaser: /assets/insightubc.avif
---

InsightUBC is a project built for a software engineering course at UBC, built to help students navigate UBC. The project is hosted at [insightubc.randyzhu.com](https://insightubc.randyzhu.com), with the API running on Google Cloud Run (GCR) at [insightubc-api.randyzhu.com](https://insightubc-api.randyzhu.com/rooms/rooms?q=WOOD&limit=5). We used the HTML parsing library `parse5` to scrape data from UBC Scheduling Services' website for all rooms at UBC, then designed a custom data-query DSL and implemented a simple tree-descent interpreter for said DSL. Finally, we implemented a RESTful backend API using express.js and the frontend using React.js, Microsoft's Fluent UI toolkit and Vite.

A video of our technical presentation is below:

<iframe width="1785" height="840" src="https://www.youtube.com/embed/5wqSMgVnB6w" title="CPSC 310 Insight UBC Campus Explorer Take 2" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>