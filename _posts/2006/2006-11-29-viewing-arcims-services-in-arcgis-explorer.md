---
layout: post
title: "Viewing ArcIMS services in ArcGIS Explorer"
date: 2006-11-29
tags: ["Thoughts"]
permalink: "/viewing-arcims-services-in-arcgis-explorer/"
---

One of the biggest “errors” one gets when trying to view ArcIMS services in AGX is the dreaded “Unknown spatial reference” when adding them. This occurs because the projection has not been set for the service and logically AGX cannot display them. The [9.2 ArcDoc](https://www.esri.com/404) should explain how to set the projection withe the AXL files, but way back in Feb 2006, Jeremy Bartley [wrote a blog post](https://www.google.com/) about how many ArcIMS sites had their projection set inside the huge [MapDex](https://www.google.com/) site.

> One of the most disturbing things I have found out from building Mapdex is the lack of proper projection information set for mapservices. It turns out that about 56.5% of mapservices lack a projection or cannot be assumed to be geographic. Only 31.3% of mapservices have a valid projection while 12.2% can be assumed geographic.

Better get cracking all you ArcIMS administrators and update those AXL files. As Jeremy noted back then, there is a great ArcUser article about [Georeferencing ArcIMS Services](https://www.esri.com/news/arcuser/0205/files/georef_arcims.pdf).
