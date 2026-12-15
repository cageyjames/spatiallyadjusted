---
layout: post
title: "The KML Problem"
date: 2012-12-18
tags: ["Thoughts"]
permalink: "/the-kml-problem/"
---

KML is if nothing well supported by many applications. We allow export of it at [WeoGeo](https://data.trimble.com/). But why is it every time I use it I get just a little bit angry? Take this simple OGR command:

    ogr2ogr -where "description LIKE '%chair_lift%'" -f KML chair_lifts.kml output.kml "aerialway_line"

See that _LIKE_? It’s in there because the KML has no database. I’m basically searching the description bubble and finding something. I felt pretty dirty after resorting to that hack. Of course you **COULD** create a KML that had more “fields” but those are few and far between. It might be my database background, but I almost require a database backend for me to actually use spatial files. So how do I interchange GIS?

1.  Shapefile - [No](https://spatiallyadjusted.com/2012/12/07/ogr2ogr-every-shapefile/), I already said I’m leaving.
2.  KML - No database, no bueno (can I have a t-shirt with that?)
3.  File Geodatabase - Non-standard outside of the Esri stack
4.  [WKT](https://en.wikipedia.org/wiki/Well-known_text) - in an alternate timeline we are happy and this is our interchange format.

I could go on, but you get the point. GIS formats are either poor choices from a technological standpoint or they are poorly supported. I’ve joked around quite a bit about [SpatiaLite](http://www.gaia-gis.it/gaia-sins/) being poorly supported, but maybe it is time for me to get back on that wagon. Consider this my goal for 2013, use SpatiaLite as my personal GIS file format of choice.

![GeoMonkey SpatiaLite](/assets/2012/12-18-The-KML-Problem/geomonkey-spatialite.jpg)

_The GeoMonkey is wearing his SpatiaLite jacket waiting for the bandwagon to show up._
