---
layout: post
title: "This isn't the road network you are looking for"
date: 2012-12-26
tags: ["Thoughts"]
permalink: "/this-isnt-the-road-network-you-are-looking-for/"
---

I have to say, [gis.stackexchange.com](https://gis.stackexchange.com/) is always an interesting read. You see questions from just about every type of location data user; from GIS Professionals to neogeographers (do we still use that term?). [Yesterday there was a question](https://gis.stackexchange.com/questions/44676/where-can-i-download-the-google-road-network-as-shapefile) I hadn’t seen in a while:

> Is there any site from where I can get Google Road network as shapefile? As per my knowledge It is not distributed by google. So anybody can suggest how can I create this road network for a custom use?

So we all know that Google’s road data is proprietary and you can’t use it outside their APIs. [I said this last month](https://data.trimble.com/):

> Clearly, we need to approach OSM differently than just a free slippy map. The value of the data created is immense and we’ve tried to make it as easy as possible to bring that great data source into your GIS applications. When I think of OSM, I think of possibly the greatest mapping resource ever conceived. The depth and breath of OSM still amazes me, even after all these years of being involved with the project. WeoGeo hopes that by providing free and customizable options for using OSM, you’ll be able to not only use OSM data in your projects, but also give back to the OSM community.

Clearly wise beyond my years, but it is time to stop using closed APIs such as [Google’s](https://cloud.google.com/maps-platform/) or [Apple’s](https://web.archive.org/web/20130425174606/https://developer.apple.com/technologies/ios6/) and embrace [OpenStreetMap](https://www.openstreetmap.org/). We’ve got the [whole OSM world up on our market](https://data.trimble.com/market/provider/OpenStreetMap.html) and I can clip out the USA, request only the [highway](https://wiki.openstreetmap.org/wiki/Map_Features#Highway) data and deliver as a shapefile in a matter of minutes.

![WG-Clip-OSM](/assets/2012/12-26-This-isnt-the-road-network-you-are-looking-for/wg-osm-clip-roads.png)

It’s that simple to get the OSM road network at as shapefile. Plus you can use it how you see fit, as long as you credit back the project. Hey, Merry Christmas [Devils Dream](https://gis.stackexchange.com/users/12593/devils-dream)!

[http://market.weogeo.com/datasets/osm-openstreetmap-planet/widget.html?zoom=1&lat=0&lon=0](https://web.archive.org/web/20170502170328/http://market.weogeo.com/datasets/osm-openstreetmap-planet/widget.html?zoom=1&lat=0&lon=0) [OpenStreetMap Planet](https://data.trimble.com/market/provider/OpenStreetMap.html)
