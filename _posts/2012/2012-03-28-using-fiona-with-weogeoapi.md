---
layout: post
title: "Using Fiona with WeoGeoAPI"
date: 2012-03-28
tags: ["Thoughts"]
permalink: "/using-fiona-with-weogeoapi/"
---

Over on the [WeoGeo](https://web.archive.org/web/20130414102948/http://www.weogeo.com:80/blog/), Dan Dye [has a new post](https://data.trimble.com/) about using [Fiona](https://github.com/Toblerity/Fiona) with the [WeoGeoAPI](https://code.google.com/archive/p/weogeo-public-code/downloads).

> Since “JSON objects and Python dictionaries are semantically and syntactically similar”, working with JSON is a pleasure in Python and it is trivial to turn the geographic features returned from the WeoGeo API into GeoJSON. But sometimes you just want a Shapefile. You don’t have to be ashamed. I do too and I’m going to share with you the fastest, most intuitive, and most Pythonic method that exists to turn those geographic features into a Shapefile: enter Fiona.

Using one of the free datasets (TIGER) on [WeoGeo Market](https://data.trimble.com/), Dan was able to convert the JSON to a Shapefile that he could use with other projects. If you’ve been looking at a quick and easy way to get started with the awesome that is Fiona, check out Dan’s tutorial.

[http://market.weogeo.com/datasets/tiger-tiger-conus-coverage/widget.html?zoom=0&lat=36.614452&lon=-95.6242725](https://web.archive.org/web/20120422202042/http://market.weogeo.com/datasets/tiger-tiger-conus-coverage/widget.html?zoom=0&lat=36.614452&lon=-95.6242725)  
[TIGER CONUS Coverage](https://web.archive.org/web/20120824061430/http://market.weogeo.com/datasets/tiger-tiger-conus-coverage.html)

![Dan's Python Script](https://web.archive.org/web/20120910225135/http://www.weogeo.com/files/img/blogs/2012/datasets2shp_via_fiona_script_on_github_500px.png)

_Just a couple lines of python code and you’ve got Shapefiles!_
