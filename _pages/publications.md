---
layout: page
permalink: /publications/
title: publications
description:
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

<h2>Peer-reviewed publications</h2>

{% bibliography --group_by none --query @*[pubsection=papers] %}

<h2>Datasets</h2>

{% bibliography --group_by none --query @*[pubsection=data] %}

<h2>Workshops and teaching materials</h2>

{% bibliography --group_by none --query @*[pubsection=other] %}

</div>
