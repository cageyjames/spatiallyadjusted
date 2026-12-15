---
layout: post
title: "Sean Gillies Makes \"Fiona for Rasters\""
date: 2013-11-25
tags: ["Thoughts"]
permalink: "/sean-gillies-makes-fiona-for-rasters/"
---

![](/assets/2013/11-25-Sean-Gillies-Makes-Fiona-for-Rasters/rasters.jpg)

I’m a vector guy, I love nodes and even lines that connect nodes.  Don’t even get me started on polygons!  But rasters are still very much part of my life.  I’ve used [FME](https://www.safe.com/fme/) quite a bit to manipulate them because of it’s speed and lack of “legacy” COM madness.  But even it has overhead that I don’t want all the time.  I’ve written quite a bit about [Fiona](https://github.com/Toblerity/Fiona) and how it really simplifies vector workflows so you better believe I sat up when I saw [Sean’s announcement](https://web.archive.org/web/20151121124932/http://sgillies.net:80/blog/2013/11/24/introducing-rasterio.html) of [Rasterio](https://github.com/sgillies/rasterio).

> Ever since I wrote [Fiona](https://github.com/Toblerity/Fiona), I’ve been asked if I have plans to do something similar for geospatial raster data. Having been out of the raster business for a few years, I always said “no serious plans, just blue-sky ideas.” Today, I’m back in satellite image processing and very much want and need something like Fiona-for-rasters. [Rasterio](https://github.com/sgillies/rasterio) is my attempt to write such a Python package.

You’ll remember that [Sean joined MapBox](https://web.archive.org/web/20150331010126/http://sgillies.net/blog/2013/10/24/joining-mapbox.html) a couple months ago and clearly he’s been working on [their cloudless satellite efforts](https://www.wired.com/2013/05/a-cloudless-atlas/).  I’m sure the first thing he needed was better tools for manipulating raster images.  If you use GDAL you’ll be really excited about Rasterio.  Like OGR is to Fiona, GDAL is to Rasterio.  Plus if your a [NumPy](https://numpy.org/) user (if you aren’t, you should be) you can read rasters right into your NumPy arrays.  Let that sink in for a moment.  I’m so looking forward to the 4 day holiday weekend to start playing with Rasterio.
