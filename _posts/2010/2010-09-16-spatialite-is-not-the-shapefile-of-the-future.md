---
layout: post
title: "SpatiaLite is not the Shapefile of the Future"
date: 2010-09-16
tags: ["Thoughts"]
permalink: "/spatialite-is-not-the-shapefile-of-the-future/"
---

So we’ve got [yet another blog](https://web.archive.org/web/20160417134912/http://slashgeo.org/2010/09/15/FOSS4G-2010-Notes-SpatiaLite-Shapefile-Future/) touting the future of the SpatiaLite format as being the next [Shapefile](https://www.esri.com/library/whitepapers/pdfs/shapefile.pdf). Now, don’t you dare look over at that search feature on the right side of my blog and type in [SpatiaLite](http://www.gaia-gis.it/gaia-sins/) because you’ll probably see the same thing (though honestly, I can’t recall if I was of sound mind when writing it)? The simple fact is SpatiaLite is a favorite format for those of us with nothing better to do than tell the rest of the world what they should be looking at.

Ah! But like most things, just because a bunch of bloggers thinks it is a good idea doesn’t mean it will actually matter. In this case, SpatiaLite is dying a slow death because no one is actually implementing it. Now yes [OGR](https://web.archive.org/web/20190515223120/https://www.gdal.org/ogr/), [FDO](http://fdo.osgeo.org/), and other libraries support it, but you don’t see that making its way into mainline software ([QGIS](http://qgis.com) aside, but even its support is poor) and in turn, you rarely see it in the real world. Offhand I can only think of the “beta” format that [GeoCommons](https://web.archive.org/web/20101118083323/http://blog.fortiusone.com:80/2009/12/15/better-know-a-geocommons-feature-spatialite/) has on their service (and they’ve had beta attached to it for almost a year).

Now yes, I think we all need a better format than the venerable shapefile (and it’s three amigos) which as a transmission format fails miserably. But there doesn’t seem to be any indication that this is a problem people actually want to be solved. I’ve seen much more effort put into [KML](https://www.ogc.org/standards/kml/), [GeoJSON](https://geojson.org/), and [LAS](https://web.archive.org/web/20100702055110/http://www.asprs.org:80/society/committees/standards/lidar_exchange_format.html) by the community than SpatiaLite or even [SQLite](https://www.sqlite.org/index.html). This isn’t because the SpatiaLite project hasn’t given tools to us to implement, it has been the community could care less about it. SHP works for them and there isn’t any reason to change.

So what is going to change things? Well, it will be web services, not GIS formats that matter for users moving forward. So I say let's stop focusing on SpatiaLite as a consumer format and actually work harder at making better web services for these users (like stop it already with the WxS please). SpatiaLite still has its place in the world, but does anyone really want to bother downloading GIS files anymore? Of course not…

Shapefile can’t #FAIL!

https://www.youtube.com/watch?v=uEK9oK02D1M

Oh and the FGDB API - just assume it is dead as well. ESRI can’t get it out the door and in reality, no one gives a hoot other than federal agencies that have to provide open data, but are locked into the ESRI stack.
