---
layout: post
title: "Tiled Vectors in Virtual Earth"
date: 2008-02-01
tags: ["Thoughts"]
permalink: "/tiled-vectors-in-virtual-earth/"
---

Bill Thorp’s [great idea](https://web.archive.org/web/20081229125728/http://mapwrecker.wordpress.com:80/2007/08/24/rational-vector-delivery-pre-game/) becomes a Microsoft Research Project. [Bill notes](https://web.archive.org/web/20090511121728/http://mapwrecker.wordpress.com:80/2008/02/01/well-known-vs-rational-vector-delivery-part-3/):

> Their demo makes one thing obvious, however. Douglas-Peucker just doesn’t cut it for topologies. This becomes a non-issue with a pixel-level of detail, but just looks bad in their demo. Their implementation doesn’t seem to preserve existing points between zooms; it’s probably just as efficient this way.

Read [about it](https://www.microsoft.com/en-us/download/details.aspx?id=52546&from=http%3A%2F%2Fresearch.microsoft.com%2Fmapcruncher%2Ftiledvectors%2Ftiledvectorsdemo-1.1%2Fdescription.html) and then [view the demo](https://www.microsoft.com/en-us/download/details.aspx?id=52546&from=http%3A%2F%2Fresearch.microsoft.com%2Fmapcruncher%2Ftiledvectors%2Ftiledvectorsdemo-1.1%2F). When you think about the performance here of the polyline data set with 50,000 segments in it you really start to see why this is impressive. Vish has [even more thoughts](https://viswaug.wordpress.com/2008/01/21/tiling-vector-data-for-virtualearth-applications/) on the project.
