---
layout: post
title: "ESRI ArcGIS JavaScript API Memory Leak + Fix"
date: 2009-05-11
tags: ["Thoughts"]
permalink: "/esri-arcgis-javascript-api-memory-leak-fix/"
---

[Doron does a great job](https://web.archive.org/web/20110922013924/http://beta.blogs.microsoft.co.il/blogs/dorony/archive/2009/05/09/arcgis-javascript-api-ie-memory-leak-fix.aspx) outlining the problem and links to the fix so if you want to know more about the issue, check out his blog.

> Since version 1.2 of the ArcGIS Javascript API, we’ve noticed a strange issue in both IE6 and IE7. When zooming in, memory consumption of the iexplore.exe process takes a huge jump and reaches up to 800-900 megabytes. When the operation ends, it goes back down to 50-60 megabytes. This has caused us a great deal of sorrow, as it sometimes caused our users’ systems to hang.

You can track the bug [here](https://support.esri.com/en/?rsource=indexWithoutQuerystring&rmedium=redirects02) if you wish.

**Those JSAPI Bugs come right at you!**

![Those JSAPI Bugs come right at you!](/assets/2009/05-11-ESRI-ArcGIS-JavaScript-API-Memory-Leak-%2B-Fix/airplane.jpg)
