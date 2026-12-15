---
layout: post
title: "ogr2ogr every Shapefile"
date: 2012-12-07
tags: ["Thoughts"]
permalink: "/ogr2ogr-every-shapefile/"
---

Earlier this week I was working on a map in [TileMill](https://docs.mapbox.com/help/glossary/tilemill/) and ran into an issue with a layer. At the time I couldn’t figure out which layer but [Dane](https://twitter.com/springmeyer) was good enough to help track it down. It ended up being an [issue with the shapefile spec being vague](https://github.com/mapnik/mapnik/issues/1621) and the [Natural Earth](https://web.archive.org/web/20191026064522/https://data.trimble.com/) shapefile being problematic. Mapnik and thus TileMill were not at fault, but the shapefile itself.

Shapefiles are used because they basically are the interchange file for GIS information. Others have tried with SpatiaLite and File Geodatabases, but neither has been accepted at large by the community. After spending half a day debugging my [Carto](https://web.archive.org/web/20181003121720/https://www.mapbox.com/tilemill/docs/manual/carto/) for no reason, I’ve come to the conclusion that you must run [ogr2ogr](https://web.archive.org/web/20210907204055/https://gdal.org/ogr2ogr.html) on every shapefile you share and every shapefile you consume.

![Freaking Sweet](/assets/2012/12-07-ogr2ogr-every-Shapefile/peter-gdal.jpg)

    ogr2ogr ne_rail_fixed.shp ne_10m_railroads.shp

Assume every Shapefile is corrupt and your life will be much easier. I’m going to move to KML personally.

https://twitter.com/jamesmfee/status/277164421674057728

Or as a very wise man puts it:

https://twitter.com/kelsosCorner/status/277171937153802240
