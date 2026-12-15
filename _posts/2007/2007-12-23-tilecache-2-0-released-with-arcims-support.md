---
layout: post
title: "TileCache 2.0 Released with ArcIMS Support"
date: 2007-12-23
tags: ["Thoughts"]
permalink: "/tilecache-2-0-released-with-arcims-support/"
---

[TileCache](http://tilecache.org/) 2.0 [has been released](https://web.archive.org/web/20100628200404/http://openlayers.org:80/pipermail/tilecache/2007-December/000672.html) with support for ArcIMS AXL requests. This should be of great interest to users of ArcIMS who want to create a tile cache. If you have a server that can run Python CGI and has write access to the hard drive and an ArcIMS Web Service, you can create tiles. Now your ArcIMS site will have the performance of the tile cache and you can even use the cache with the [OpenLayers](https://openlayers.org/) client. I’m really anxious to give this a try when I get back from vacation on some of our older ArcIMS sites.

In addition [Christopher Schmidt says](https://crschmidt.net/blog/archives/289/tilecache-two-announcements/) there is also limited support for [KML Super-Overlays](https://developers.google.com/kml/documentation/kml_21tutorial?csw=1#superoverlays) in Google Earth. We’ve had great luck with Arc2Earth and using super-overlays created directly from ArcMap and using TileCache in Google Earth just as interesting to me. Definitely have to look more into that (just think, ArcIMS in Google Earth using super-overlay). Christopher also mentions that Amazon S3 is available. I’ve really taken to leveraging Amazon S3 with sharing our datasets. The costs are just so inexpensive that I cannot think of hosting data any other way. TileCache just became much more valuable to our workflows with S3 support.

So as Agent J might say from MIB II; you can take your old “old and busted” ArcIMS web service and turn it into new hotness with TileCache.

![Agent J](/assets/2007/12-23-TileCache-20-Released-with-ArcIMS-Support/agent_j.jpg)
