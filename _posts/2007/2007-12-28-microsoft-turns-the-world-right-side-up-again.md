---
layout: post
title: "Microsoft turns the world right side up again"
date: 2007-12-28
tags: ["Thoughts"]
permalink: "/microsoft-turns-the-world-right-side-up-again/"
---

Thanks to [Paul Ramsey](https://web.archive.org/web/20171103235227/http://geotips.blogspot.com/2007/12/lets-call-whole-thing-off.html), [Bill Dollins](https://geobabble.wordpress.com/2007/12/18/sql-server-2008-wkt-xy-switching-illustrated/), [Morten Nielsen](https://web.archive.org/web/20081015202543/http://www.sharpgis.net/2007/12/27/TheCommunityWorks.aspx) and [others](https://web.archive.org/web/20081201141727/http://forums.microsoft.com:80/MSDN/ShowPost.aspx?PostID=2431933&SiteID=1), Microsoft has said that they plan to implement longitude-latitude ordering in WKB and WKT for both the geography and geometry types. Bill put it best IMO as to why this change needed to happen with SQL Server 2008.

> For me, the issue is consistency. Regardless of the mindsets of professionals vs. non-professionals or the imprecision of the OGC spec, the bottom line is that the same call behaves differently for two related data types.

Now sure it would have been possible to work around this, but it makes no sense for Microsoft to do things different from everyone else. Now I still see Microsoft using the GML example of axis order to justify their choice, but given that the standard is long/lat I can’t understand why they’d want to be different.

Now you know why folks such as [Howard Butler](https://hobu.co/) were “unhappy” that Google named their blog [Google LatLong](https://blog.google/products/maps/) rather than the more correct Google LongLat.

![Homer 3D](/assets/2007/12-28-Microsoft-turns-the-world-right-side-up-again/homer3d.jpg)

**Man, this place looks expensive. I feel like I’m wasting a fortune just standing here.**
