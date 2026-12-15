---
layout: post
title: "Apple's Map Data is Missing Large Features"
date: 2012-03-07
tags: ["Thoughts"]
permalink: "/apples-map-data-is-missing-large-features/"
---

Taking a deeper look at [Apple’s map tiles reveals](https://spatiallyadjusted.com/apple-shows-new-map-tiles-in-iphoto-for-ios/) much about their source. Here in Tempe, large sections of freeways built in the late 90s are missing.

Take a look at Loop 101 which has been around for over a decade. On Apple’s new maps it is missing:

![](/assets/2012/03-07-Apples-Map-Data-is-Missing-Large-Features/Apple-Tempe-Map.jpg-200x300.webp)

Clearly Google has the road:

![](/assets/2012/03-07-Apples-Map-Data-is-Missing-Large-Features/Google-Tempe-Map.jpg-200x300.webp)

I’m guessing that Apple used older free map data in many places, this might be something like [TIGER 1990](https://web.archive.org/web/20120406224523/http://www.icpsr.umich.edu:80/icpsrweb/TIGER/1990/index.jsp) I suppose. It isn’t just this freeway, most of the Phoenix area is missing large sections of development. For showing the location of photos these map errors aren’t an issue at all, but if we are ever going to navigate, Apple has a ton of work cut out for them.

I’ve you’d like to browse the Apple Map tiles yourself, give this website a try:

[http://www.refnum.com/tmp/apple.html](https://web.archive.org/web/20160816121045/http://www.refnum.com/tmp/apple.html)

and here’s an even better resource. Compare OSM and Apple at the same time!

[http://ivan.sanchezortega.es/leaflet-apple.html](https://ivan.sanchezortega.es/leaflet-apple.html)

In looking at the data closer, at least here in the Phoenix area, I’m sure this is TIGER data. Compare the Apple tiles with OSM.

_Open Street Map Data_

![OSM](/assets/2012/03-07-Apples-Map-Data-is-Missing-Large-Features/Missing-image-232x150-1.png)

_Apple Map Data_

![Apple](/assets/2012/03-07-Apples-Map-Data-is-Missing-Large-Features/Missing-image-232x150-1.png)
