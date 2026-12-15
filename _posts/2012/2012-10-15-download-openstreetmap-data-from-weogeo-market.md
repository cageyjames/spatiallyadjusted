---
layout: post
title: "Download OpenStreetMap Data from WeoGeo Market"
date: 2012-10-15
tags: ["Thoughts"]
permalink: "/download-openstreetmap-data-from-weogeo-market/"
---

Last Friday, in preparation for the [State of the Map](https://2020.stateofthemap.us/) conference [we released the OSM planet dataset on WeoGeo](https://data.trimble.com/) where you can download OSM Planet data in your favorite formats.

> WeoGeo is pleased to announce that we have started to make [OpenStreetMap (OSM) data available through the WeoGeo Market](https://data.trimble.com/market/provider/OpenStreetMap.html). With the OpenStreetMap Conference, [State of the Map USA](https://2020.stateofthemap.us/), approaching we decided to make an effort to make OpenStreetMap’s valuable, but often difficult to access data more easily available for download.

[http://market.weogeo.com/datasets/osm-openstreetmap-planet/widget.html?zoom=2&lat=0&lon=0](https://web.archive.org/web/20130624213436/http://market.weogeo.com/datasets/osm-openstreetmap-planet/widget.html?zoom=2&lat=0&lon=0)  
[OpenStreetMap Planet](https://data.trimble.com/market/provider/OpenStreetMap.html)

Now there are lots of ways to download OSM data on the web. Some of them are fun XML formats that make the hair stand up on the back of your neck. Some are in SHP format that while usable on many different platforms, are stuck with all the stupid limitations of DBF. Well we think we have a better way.

OSM data is on the WeoGeo Market and you can download it just how you do any WeoGeo dataset. Zoom to an area you want, define the area you wish to clip out. Re-project the data if you don’t like WGS84. Deliver it in one of many formats. We default to the FGDB because it gives us the flexibility to deliver the data without having to screw with field names or such. But you can also request the data in DWG, KML, GML (yea, who doesn’t want OSM data in GML), FFS (for use with Safe FME) and CSV (no spatial data obviously). We do plan to add SHP and TAB soon, but in a way that doesn’t cause too many compromises with the database.

![OSM-JMF](/assets/2012/10-15-Download-OpenStreetMap-Data-from-WeoGeo-Market/OSM-WG-JMF.png)

_Hey look, I’m extracting data using my initials! Now that’s professional GIS!_

We’re building the tiles worldwide to support this so please check back often if the tileset isn’t complete in your neck of the world. We started with the Western USA and then moved east, so use that as a guide. We going to update this dataset monthly, but we might increase that depending on how things work out.

You can also select only the [Map Features](https://wiki.openstreetmap.org/wiki/Map_Features) you are interested in. Today we have Amenities, Boundaries, Buildings, Places, and Highways with the rest arriving soon. This should make it much easier to use only the features you need, rather than having to parse them out after a download.

![OSM-Layers](/assets/2012/10-15-Download-OpenStreetMap-Data-from-WeoGeo-Market/OSM-WG-Layers.png)

_Don’t waste map features, use only the ones you need_

We’re excited about having all the OSM data available and up to date on WeoGeo Market for free. I encourage you all to give it a shot and download what you need in the format you need. If you’ve got suggestions, we are all ears, just let us know what you think.
