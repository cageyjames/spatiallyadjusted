---
layout: post
title: "Multi-cores and 64-bit GIS"
date: 2008-03-12
tags: ["Thoughts"]
permalink: "/multi-cores-and-64-bit-gis/"
---

We’ve hit on this discussion [before](https://spatiallyadjusted.com/2006/09/19/esri-multi-core-and-64-bit-processors/) and with the Developer Summit coming up maybe it is a good time to think about the direction processors and their movement to multi-cores and 64-bit processors.

At 9.3, ArcGIS Server Enterprise (or whatever ArcSDE is called these days) will [move to 64-bit](https://spatiallyadjusted.com/2007/12/17/arcgis-server-and-arcsde-even-microsoft-sql-server-2008-spatial/). This is a huge improvement as I would guess most new database deployments are built on 64-bit servers. But clearly ArcGIS Server itself is not going to be 64-bit at 9.3. When spec’ing out new servers, it is impossible not to go down the 64-bit route and servers going multi-core only in the next year ArcGIS Server will only get slower because it cannot take advantage of new technology. With the focus moving from clock speeds to cores, ArcGIS Server users run the risk of being stuck at a level of performance that is going to be unacceptable in the future.

I’ve been told that ArcGIS 10 will support multi-core/64-bit, but given that it probably won’t go final until at least late 2009/early 2010 that means we’ll be running into trouble way before we can even deploy beta version of ArcGIS 10. But is this really a concern for users? Generally speaking, most folks I’ve talked to don’t seem to really be bothered by this and maybe that is why ESRI is waiting until v10 to ship multi-core support.

Is the lack of 64-bit ArcGIS Server going to impact your business moving forward?

![Lupin](/assets/2008/03-12-Multi-cores-and-64-bit-GIS/lupin.jpeg)

**Moony only runs 64-bit servers, do you?**
