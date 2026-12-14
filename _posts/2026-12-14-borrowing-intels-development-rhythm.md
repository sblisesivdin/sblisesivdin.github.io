---
title: Borrowing Intel’s Development Rhythm
date: 2026-12-14 17:00:00 +0300
author: Sefer Bora Lisesivdin
description: "Intel’s tick–tock and process–architecture–optimization models, and some thoughts on making time for refinement in research and development."
excerpt: "Intel’s tick–tock and process–architecture–optimization models, and some thoughts on making time for refinement in research and development."
tags: [intel, semiconductors, research-and-development, scientific-software]
---

In FIZ5024, Micro and Nanofabrication, we discuss Intel’s tick–tock model. It offers a useful example of how manufacturing technology and processor design can develop together.

A “tick” brought an established processor design to a new manufacturing process. A “tock” introduced a new microarchitecture on that process. Separating these changes helped manage the risks involved. Intel’s [technical publications](https://www.intel.com/content/dam/www/public/us/en/documents/research/2007-vol11-iss-2-intel-technology-journal.pdf) describe this reasoning explicitly.

The rhythm became harder to maintain as manufacturing transitions took longer. In 2016, Intel [described extending the use of its process technologies](https://www.intc.com/filings-reports/annual-reports/content/0000050863-16-000105/0000050863-16-000105.pdf) while continuing to introduce products. The process–architecture–optimization model added a generation focused on improving the existing foundation. Optimization had always been part of the work; it now had an explicit place in the product plan.

I find this relevant to other R&D work. A deposition process may need considerable refinement after it first produces a usable film. Moving immediately to another material or device structure can leave that work unfinished. The research question determines how far to pursue it, but time for refinement needs to be considered when planning the project.

Software presents a similar problem. There is usually another capability to add. Reducing the memory needed by an existing calculation can be postponed, even when it would allow more researchers to run it.

Intel’s model gives us a reason to think about how we allocate that effort. A project needs time to work through the possibilities and problems introduced by its earlier decisions.

Next week, I will look at examples from software development, starting with how the Linux kernel separates the introduction of changes from preparing a release.
