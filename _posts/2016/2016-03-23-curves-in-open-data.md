---
layout: post
title: "Curves in Open Data"
date: 2016-03-23
tags: ["curves", "geojson", "Thoughts", "wkt"]
permalink: "/curves-in-open-data/"
---

Last week I [talked about data formats](https://spatiallyadjusted.com/data-formats-and-the-datastore/) and we continued it on Twitter.

https://twitter.com/williamscraigm/status/712460815866015744

No curves. It’s a good point. [GeoJSON](https://geojson.org/) and [TopoJSON](https://github.com/topojson/topojson) don’t support curves. But neither does Shapefiles. All three formats are meant to handle simple features. Points, polygons and line. Whereas TopoJSON handles topology, it still can’t draw true curves. But what’s the implication here? To share data that requires curves (it’s an edge case but still an important one) you have to use a proprietary format? Enter [WKT](https://en.wikipedia.org/wiki/Well-known_text). Well-known text supports much more vector types than the previous including curves. Following up on sharing data in common file formats, WKT fits the bill perfectly. Share your data as GeoJSON/TopoJSON, KML and Shapefile if needed, then use WKT for complex features. Still open completely and it is well supported with most open and proprietary software packages.

Sometimes you need to use curves and generally it does work out.

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/curveball.gif)
