---
layout: post
title: "GeoRSS in ArcWeb Explorer"
date: 2006-08-04
tags: ["Thoughts"]
permalink: "/georss-in-arcweb-explorer/"
---

As the GeoRSS blog pointed out, [ESRI is now supporting GeoRSS](https://web.archive.org/web/20071118225823/http://www.georss.org/blog/?p=36) with the Javascript API. [Andrea Rosso](http://www.rossoworld.com/) let me know that you don’t even need to go to that extent to load GeoRSS into ArcWeb Explorer. Just use the find widget and paste the GeoRSS url right into the search box.

![georssawx.jpg](/assets/2006/08-04-GeoRSS-in-ArcWeb-Explorer/georssawx.jpg)

ESRI is only supporting points right now and some GeoRSS feeds don’t work exactly right, but at least it is a start. If you want to use the Javascript API on your own use the [location property](https://web.archive.org/web/20070117003805/http://www1.arcwebservices.com:80/awx/apidoc/AWLocation.html) of the AWLocation object that is passed to [findLocation](https://web.archive.org/web/20070208124548/http://www.arcwebservices.com:80/awx/apidoc/AWMap.html). I’ll post some code maybe later if I get a chance.
