---
title: Using Obsidian + Quartz to Build my Dossier
description: A short look at building my promotion dossier with Obsidian, Quartz, and GitHub, and what the kitchen remodel taught me about it.
date: 2026-12-18
tags:
  - blog
  - quartz
  - obsidian
  - kitchen
draft: false
aliases:
---
I bought a new nailgun this week. The old one stopped working, and as we close out 2026, I'm trying to close out a big project my wife and I undertook in the summer of last year when I had some vacation time built up: a kitchen remodel. We had professional plumbers and electricians set plumbing and electrical service points, but I took the lead on a variety of activities: demolition, installing cabinets, tiling the floor, and now I'm finally getting around to those finicky finishing touches that make up the final 5%. This entails a lot of attaching different pieces of various wooden geometric shapes to one another: flat pieces, rounded edges, parts that are mixes of flat and rounded. A nailgun helps easily attach all of those pieces together. 

For that kitchen project, I designed everything in Sketchup and spent many hours thinking through and iterating on designs, working out how different parts would fit together, and communicating with the skilled trades. I learned a lot, did a lot of good work, and I'm a lot better prepared for future projects, even if I hire out more of it. That project is quite a bit like my Dossier webpage, and in many ways most people would look at both and say "I'm not going to do all of that, I'm going to use the standard approach" instead of building it themselves. So this post is a little bit of why I built the Dossier website myself, and how I did so using this stack: Quartz, Obsidian, and GitHub Pages. 

I'm a professional academic librarian, and part of the structure of that job at my institution is that we submit a "Dossier", a compilation of our work over a given time period that includes narrative and artifacts. When I started here in 2013, these were just starting to be uniformly digital, whereas they had previously been really long documents that were often printed out. My first and second dossiers were basic webpages built on a handed-down HTML and CSS base. I tweaked some things but mainly kept what my colleagues had developed. In 2025, as I was mulling whether to submit for Promotion and prepare my third Dossier, I was also thinking about what form it would take. I decided I wanted to build it in a way that 1) was an easy adaptation from my current setup, particularly Obsidian, and 2) would push my web-publishing skills further. Everything else was secondary.

I'd started using Obsidian in early 2025 and had really loved its features of openly available file format (Markdown), ease of use across devices, and smart interlinking across documents. With the goal of eventually putting more and more of my work into public, I thought the Dossier was a great next project. I just needed to figure out how to host it and get all the finicky bits knitting together nicely. 

Here's what I eventually used to host the Dossier site:
```
┌───────────────────┐
│     OBSIDIAN      │   Write in Markdown (desktop/mobile)
│   (local vault)   │   Fixed-purpose vault for dossier content
└─────────┬─────────┘
          │  Obsidian Git plugin (commit + push)
          ▼
┌───────────────────┐
│      GITHUB       │   Source of truth / version control
│ terenceoneill/    │   
│ dossier           │
└─────────┬─────────┘
          │  git push triggers build
          ▼
┌───────────────────┐
│   QUARTZ (build)  │   Transforms .md → static HTML/CSS/JS
│  runs during CI   │   (npx quartz build)
└─────────┬─────────┘
          │  auto-deploy on push
          ▼
┌───────────────────┐
│ CLOUDFLARE PAGES  │   Hosts + builds the static site
│ dossier-2v4       │   free tier, global edge network
│ .pages.dev        │
└─────────┬─────────┘
          │  custom domain / DNS (CNAME or A records)
          ▼
┌───────────────────┐
│    MSU DOMAINS    │   Friendly public-facing URL
│    oneillt.msu    │   (portable — can repoint elsewhere)
│      .domains     │
└───────────────────┘
```


Quartz is an open-source framework for going from Obsidian to websites. Quartz recommended I use Cloudflare and GitHub pages to manage the files and host the website. 

I used Google Drive to hold my files, and then pointed to their public links (which I had to set and re-set to public again and again so they wouldn't break). I used some custom CSS to provide a little bit of visual intrigue in the form of a Greek meander (like the MSU Spartans use on their basketball jerseys). I never did figure out how to cleanly present beautiful images. I also spent a lot of time getting things like bullet points and drop downs to look and function like I wanted. 

Like the kitchen remodel, there were so many things I thought worked well and that I was proud of. There were also many instances of learning what not-to-do. It all ended up being a great learning experience for standing up this page and this blog, which uses much of the same process and infrastructure, though now I am using PorkBun for my website address, and have cut Domains out of the process. But the Obsidian to GitHub with Quartz infrastructure is rock-solid and so easy to use.

Here's my new setup, working on this site:

```
┌───────────────────┐
│     OBSIDIAN      │   Write in Markdown (desktop/mobile)
│   (local vault)   │   Dedicated vault for the personal site
└─────────┬─────────┘
          │  Obsidian Git plugin (commit + push)
          ▼
┌───────────────────┐
│      GITHUB       │   Source of truth / version control
│  <repo>, <branch> │
└─────────┬─────────┘
          │  git push triggers build
          ▼
┌───────────────────┐
│  QUARTZ (build)   │   Transforms .md → static HTML/CSS/JS
│  GitHub Actions   │   (npx quartz build)
└─────────┬─────────┘
          │  auto-deploy on push
          ▼
┌───────────────────┐
│   GITHUB PAGES    │   Free static hosting, same platform
│                   │   as the repo
└─────────┬─────────┘
          │  custom domain / DNS (CNAME or A records)
          ▼
┌───────────────────┐
│     PORKBUN       │   terenceoneill.me
│  (domain + DNS)   │   Owned domain, no MSU Domains hop
└───────────────────┘
(ASCII Diagram created by Claude)
```

As you maybe can see, I'm looking to remove extra moving parts where I can! Most of the individual parts are straightforward, but getting the systems working together without any issues requires troubleshooting. In my case, I had to consult with LLMs at multiple points to help me understand why things weren't behaving like I wanted. The good news is that with Obsidian, Quartz, and those LLM's, this type of site-building is now easier, and hopefully paves the way for further web-publishing adventures. 

Overall, I would not suggest building a dossier-site this way, unless, like me, you're interested in building off of previous knowledge and looking to grow in ways that this project requires. 