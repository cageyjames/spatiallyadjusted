---
layout: post
title: "Rendering Spatial Data Without Having to Generalize Beforehand"
date: 2015-09-02
tags: ["geojson", "geojson-vt", "mapbox", "Thoughts"]
permalink: "/rendering-spatial-data-without-having-to-generalize-beforehand/"
---

Yesterday I posted about Chris Hogan’s walk-through of generalizing data in PostGIS to make it usable in a web app.  Basically he went through the process of finding out what is the sweet spot of quality vs speed.  But there are other ways to accomplish this.  [Mapbox happened to post about](https://blog.mapbox.com/rendering-big-geodata-on-the-fly-with-geojson-vt-4e4d2a5dd1f2?gi=3c1c1318ebc8) a new library called [geojson-vt](https://github.com/mapbox/geojson-vt).

> Let’s see if [Mapbox GL JS](https://github.com/mapbox/mapbox-gl-js) can handle loading a 106 MB GeoJSON dataset of US ZIP code areas with 33,000+ features shaped by 5.4+ million points directly in the browser (without server support):

https://www.vimeo.com/137819760

[Mapbox GL JS and GeoJSON-VT](https://vimeo.com/137819760) from [Mapbox](https://vimeo.com/mapbox) on [Vimeo](https://vimeo.com).

Wait, what?! A few seconds loading the data, and you can browse the whole data set smoothly and seamlessly. But how exactly does that work? Let’s find out

So that’s actually pretty amazing.  We all know what GeoJSON does in the browser and how it impacts the speed of maps drawing.  100 MB+ data rendering so quickly?  Impressive.  Read the whole post to see how they do it and the details on how to start using it.  The only limitation is that it requires [mapbox-gl-js](https://github.com/mapbox/mapbox-gl-js) or  
[Mapbox Mobile](https://www.mapbox.com/mobile/)[footnote]which is actually a big limitation if you think about it[/footnote]. **UPDATE:** Per Tom MacWright:

https://twitter.com/jamesmfee/status/639163210659041280

![Mapbox-Graphic](/assets/2015/09-02-Rendering-Spatial-Data-Without-Having-to-Generalize-Beforehand/mapbox-graphic.jpg)

Still this comes down to using tools that make your mapping products better.  Maybe Mapbox does that cheaper and quicker than you could on your own.  This kind of on-the-fly simplification is what we’ve all been asking for and Mapbox is really pushing the envelope.  This could be what gets people to start using their platform.
