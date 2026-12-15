---
layout: post
title: "The Map Bar Has to Go"
date: 2009-11-13
tags: ["Thoughts"]
permalink: "/the-map-bar-has-to-go/"
---

Why oh why are we seeing this Map/Menu bar on all these new “Web 2.0” mapping applications? Take this beta example from the [USGS National Map Viewer](https://web.archive.org/web/20130213233426/http://tnm2beta.cr.usgs.gov/):

![](/assets/2009/11-13-The-Map-Bar-Has-to-Go/USGS%20TNM%202.0%20Beta%20Viewer.jpg)

So you’ve been sitting back, watching all this great new Web 2.0 stuff and this is what you bring to the table? I know, lets see how much junk we can throw into a JavaScript API. The whiteboard on this one must have been intense… Just take every idea that someone comes up with and toss it into a ribbon interface. Sweet! But this isn’t a complex, specialized, niche application we are talking about. This is our (well if you like me are a tax paying citizen) **national map**. Yes the American Map! It should be something we are proud of, something we would run of a flag pole and salute!

https://www.youtube.com/watch?v=kDA9NbPAK8o

They do expose some other ways to access the data, but don’t be fooled by the names. The Google Maps, Bing Maps and the rest are all just links to the ArcGIS REST API. That is how The National Map should be exposed. “[Here are the services](https://web.archive.org/web/20091223190551/http://tnm2beta.cr.usgs.gov:80/ArcGIS/rest/services), use them and create your own maps”. Might be a better way to handle it because [the future looks bloated](https://web.archive.org/web/20091219073856/http://tnm2beta.cr.usgs.gov:80/documents/).

Of course we can’t completely blame the USGS for this, ESRI’s JavaScript and Flex API sample viewers have a similar abomination. Clearly GIS Analysts shouldn’t be designing user interfaces. Are we really going to use this thing for every web map API?

![](/assets/2009/11-13-The-Map-Bar-Has-to-Go/Rich%20Spatial%20Flex%20Viewer.jpg)

I mean we all love to throw complex concepts under a widget icon of a box with gears on it. Me? I can never remember if I’m supposed to use the compass or the globe to zoom in or out.

The one saving grace is that one day Google will just enable all this in their web map viewer making everything else irrelevant.

![](/assets/2009/11-13-The-Map-Bar-Has-to-Go/Google-maps-layers.jpg)
