---
layout: post
title: "What web archives can tell us about revised description: my CAS #11 talk"
date: 2026-12-15 17:00:00
description: a summary of my talk at the 11th Computational Archival Science Workshop, IEEE Big Data 2026
related_posts: false
---

Today I presented "Auditing Unversioned Archival Description from Outside" at the [11th Computational Archival Science Workshop](https://ai-collaboratory.net/cas/cas-workshops/ieee-big-data-2026-cas-11/) at [IEEE Big Data 2026](https://bigdataieee.org/BigData2026/), in Session 4, "Affordances and Limitations." I joined remotely. Thank you to the organizers for making room for remote speakers.

The talk asked a simple question. When a digital library rewrites its descriptions without keeping public versions, how much of that history can an outsider recover, and how precisely?

My case is the title essays in the Library of Congress's [Chronicling America](https://www.loc.gov/collections/chronicling-america/). Each essay is a short history of a digitized newspaper, written by a state partner or the Library. The essays are credited to an institution, with no writer and no date, and when one is revised the old text is replaced. Essay 628, on _The Langston City Herald_, shows what this means. Between [March 2021](https://web.archive.org/web/20210304201923/https://chroniclingamerica.loc.gov/essays/628/) and [February 2025](https://web.archive.org/web/20250202213144/https://chroniclingamerica.loc.gov/essays/628/) its opening paragraph changed ("blacks" became "African Americans," for example), but nothing on the page records the change.

To see what the archive record holds, I followed every [Wayback Machine](https://web.archive.org/) capture of the essays. Of 4,847 captures, 2,291 recorded a change in content. Most of those changes were to the page around an unchanged essay. Only 54, or 2.4%, were edits to an essay's text, in 53 essays. Counting every recorded change as a revision would overstate revision about 42-fold. Edits were also seldom repeated and never reversed. Among the 610 essays with three or more distinct captures, no edit was later undone.

The captures also turned up a different problem. Nine essay addresses came to serve a different newspaper's essay. [In 2011](https://web.archive.org/web/20110123195155/http://chroniclingamerica.loc.gov/essays/249/), essay 249 described a Washington farm paper. [By 2021](https://web.archive.org/web/20210608031203/https://chroniclingamerica.loc.gov/essays/249/), the same address held the essay for the _Natchitoches Spectator_, a Louisiana paper. A citation to that address no longer points to what its author read.

Dating is where the method reaches its limit. An edit can only be placed between the last capture of the old text and the first capture of the new one. The median window is 3.7 years, and only 2 of the 54 edits can be placed within a year. That precision belongs to the archive's crawl schedule, not to the method.

Outside auditing can show how much description changed, what kind of change it was, and roughly when. It cannot show who made a change or why. A small public record would answer most of the rest: a date for each version, a version number, a one-line change note, and a persistent identifier that never moves to another essay. The platform already stores much of this. Publishing it would cost little, since revision is rare.

The data and code are on [Zenodo](https://doi.org/10.5281/zenodo.24097556), and the dataset is described in my [data paper](https://doi.org/10.5334/johd.691) in the _Journal of Open Humanities Data_. More on the project is on the [research page](/projects/01_title_essays/).
