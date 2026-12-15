---
layout: post
title: "PostGIS 2.0 is Here"
date: 2012-04-06
tags: ["Thoughts"]
permalink: "/postgis-2-0-is-here/"
---

![](/assets/2012/04-06-PostGIS-20-is-Here/PostGIS_logo.png)

[PostGIS 2.0](https://web.archive.org/web/20210815065223/http://www.postgis.org/news/20120403/) has hit the shelves (so to speak) this week. One of my projects this weekend is to get it up and running on my MacBook Pro and start working with all the new features. There are a ton of new features, but I’m going to pull these off of the announcement because I do think they are some of the best:

*   Raster data and raster/vector analysis in the database
*   Topological models to handle objects with shared boundaries
*   PostgreSQL typmod integration, for an automagical geometry_columns table
*   3D and 4D indexing
*   Index-based high performance nearest-neighbour searching
*   Many more vector functions including
    *   ST_Split
    *   ST_Node
    *   ST_MakeValid
    *   ST_OffsetCurve
    *   ST_ConcaveHull
    *   ST_AsX3D
    *   ST_GeomFromGeoJSON
    *   ST_3DDistance
*   Integration with the PostgreSQL 9.1 extension system
*   Improved commandline shapefile loader/dumper
*   Multi-file import support in the shapefile GUI
*   Multi-table export support in the shapefile GUI
*   A geo-coder optimized for free US Census TIGER (2010) data

The BostonGIS blog has more details on the new [GUI shapefile loader](http://www.bostongis.com/blog/index.php?/archives/186-PostGIS-2.0.0-Shapefile-GUI-Loader-and-Exporter.html) that has been improved quite a bit. Loading data into PostGIS is as easy as ever these days. You can download and get started [right here](http://postgis.net/install/).
