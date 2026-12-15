---
layout: page
title: "Chronicling America Title Essays"
description: "recovering and auditing revisions to Chronicling America's newspaper title essays"
img: assets/img/projects/title_essays_captures.jpg
importance: 1
category: research
---

**Project Title:** Chronicling America Title Essays

**Project Period:** 2026–present

Chronicling America, the Library of Congress's collection of digitized historic newspapers, attaches a short title essay to most of its newspapers. Each essay is a history of the paper written by a state partner. The essays are revised in place, and earlier wording leaves no public trace. This project recovers that history from web archives and asks how library descriptions of collections are written and revised. Its first output is a dataset of 3,057 dated versions of 1,913 essays, recovered from 4,847 Wayback Machine captures made between 2010 and 2025 and described in a data paper in the _Journal of Open Humanities Data_. A workshop paper for CAS #11 tests how precisely web archives can recover a digital library's revisions.

{% include figure.liquid loading="eager" path="assets/img/projects/title_essays_captures.jpg" title="Wayback Machine captures of essay pages by year" class="img-fluid rounded z-depth-1" %}
<div class="caption">Wayback Machine captures of Chronicling America essay pages, and essays first captured, by year. Figure from Oke (2026), CC BY 4.0.</div>

**Research within the project**

Two studies build on this work. AI4TitleEssays compares title essays drafted with AI against those written by specialists. Title Essays in the Wild traces where the essays are quoted and reused beyond Chronicling America, beginning with scholarship.

{% assign subprojects = site.projects | where: "parent", "01_title_essays" | sort: "importance" %}

<div class="projects">
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in subprojects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
</div>

**Outputs**

- Data paper: [Archived Title Essays from Chronicling America, 2010–2025](https://doi.org/10.5334/johd.691), _Journal of Open Humanities Data_ 12 (2026)
- Dataset: [Archived Title Essays from Chronicling America, 2010–2025](https://doi.org/10.5281/zenodo.24097556), Zenodo, version 1.2.0
- Workshop paper: "Auditing Unversioned Archival Description from Outside," [11th Computational Archival Science Workshop](https://ai-collaboratory.net/cas/cas-workshops/ieee-big-data-2026-cas-11/), IEEE Big Data 2026, presented 15 December 2026, proceedings forthcoming ([talk summary](/blog/2026/cas-talk-summary/))
