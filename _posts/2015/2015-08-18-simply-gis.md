---
layout: post
title: "Simply GIS"
date: 2015-08-18
tags: ["Thoughts", "turf.js"]
permalink: "/simply-gis/"
---

I had some endpoints of a lines that I needed to convert to GeoJSON today.  Before I started I do what every GIS professional does, take inventory of the multitude of ways to actually accomplish this.  I mentally jotted down the following:

*   Esri ArcGIS
*   QGIS
*   Online tools (csv -> json)
*   R
*   Python

I started to realize that these are all pretty heavy tools to just accomplish something as simple as a line string to line.  We literally pull out a chainsaw when all we want it to trim a little piece of paper.  Nothing simple about converting some coordinates into JSON.  Enter [Turf.js](http://turfjs.org).

> [turf.linestring](https://web.archive.org/web/20160506142022/http://turfjs.org:80/static/docs/module-turf_linestring.html) - Creates a [LineString](https://web.archive.org/web/20160513221651/http://turfjs.org:80/static/docs/global.html) based on a coordinate array. Properties can be added optionally.

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/turfjs.png?w=140)

[https://gist.github.com/cageyjames/400f050b24db613f83a3.js](https://gist.github.com/cageyjames/400f050b24db613f83a3.js)

So simple, plus it’s JavaScript already.  Honestly I need to keep coming back to Turf.js, [the docs cover](https://web.archive.org/web/20160525192935/http://turfjs.org:80/static/docs/) easily 90% of what we mostly do with GIS every day.  I just run Turf.js on my laptop and now I don’t even have to open up QGIS to get my work done.  The best part, [all JavaScript](https://web.archive.org/web/20150510152109/http://www.spatiallyadjusted.com:80/2014/06/10/6908/)!  So who is writing the Turf.js book right now?
