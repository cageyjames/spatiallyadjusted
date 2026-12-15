---
layout: post
title: "ArcGIS Server Javascript API Example"
date: 2008-02-06
tags: ["Thoughts"]
permalink: "/arcgis-server-javascript-api-example/"
---

ESRI has [posted an example](https://www.esri.com/about/newsroom/overview/?rmedium=NewsFallback&rsource=blogs.esri.com/Dev/blogs/arcgisserver/archive/2008/02/06/ArcGIS-JavaScript-and-REST-APIs_3A00_-Super-Tuesday-results.aspx) of the Javascript API on their blog:

> Today, we just want to talk a bit about the new ArcGIS JavaScript and REST APIs. We built this new JavaScript API because many of you have asked for a simple way to share your GIS data and tools over the internet. Here is an [example](https://web.archive.org/web/20150112021009/http://serverx.esri.com:80/ArcGISJavaScriptAPI/SuperTuesday.html) built on top of the ArcGIS JavaScript API.

Of course you’ll probably “view source” on the page to see what is up as I did. I see they used the Google Chart API for the charting as was noted on their blog page. A simple application for sure, but definitely a step in the right direction from what we are used to using on the ArcGIS Server platform.

![HTTP Goodness](/assets/2008/02-06-ArcGIS-Server-Javascript-API-Example/http-goodness.jpg)

Taking orders for HTTP Goodness Thongs for the DevSummit

**More**: Digging deeper into the example we can see the url to the map layer: [SuperTuesdaySample](https://web.archive.org/web/20080412124152/http://sampleserver1.arcgisonline.com:80/arcgis/rest/services/Speciality/SuperTuesdaySample/MapServer/1) with all its metadata and supported operations. If you click on [query](https://web.archive.org/web/20080422105406/http://sampleserver1.arcgisonline.com:80/ArcGIS/rest/services/Speciality/SuperTuesdaySample/MapServer/1/query) you see an HTML form. Pretty slick. If you click on the breadcrumbs at the top you can see the [service description](https://web.archive.org/web/20080412213352/http://sampleserver1.arcgisonline.com:80/ArcGIS/rest/services/Speciality/SuperTuesdaySample/MapServer) as well as its supported interfaces (REST or SOAP) and supported operations ([Export Map Image](https://web.archive.org/web/20080422105411/http://sampleserver1.arcgisonline.com:80/ArcGIS/rest/services/Speciality/SuperTuesdaySample/MapServer/export?bbox=-183.632589290561,28.1749727181313,-64.5027888702601,73.4648669073254), [identify](https://web.archive.org/web/20080422105436/http://sampleserver1.arcgisonline.com:80/ArcGIS/rest/services/Speciality/SuperTuesdaySample/MapServer/identify), [find](https://web.archive.org/web/20080422105418/http://sampleserver1.arcgisonline.com:80/ArcGIS/rest/services/Speciality/SuperTuesdaySample/MapServer/find) and [Generate KML](https://web.archive.org/web/20080422105431/http://sampleserver1.arcgisonline.com:80/ArcGIS/rest/services/Speciality/SuperTuesdaySample/MapServer/generatekml). All well thought out and very well done. Alas the help and the API Reference links do not work at the top of the page, but I really like what I see here. We’ll have to wait until they show us more, but I am impressed.

**Update 2:** [Sean appears](http://zcologia.com/news/675/esris-restful-api/) to have been doing the same thing as me, but as always he sounds smarter when talking about it. Check his thoughts out.
