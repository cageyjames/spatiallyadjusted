---
layout: post
title: "Simple Layer List from the ArcGIS Server Using the JavaScript API"
date: 2008-07-16
tags: ["Thoughts"]
permalink: "/simple-layer-list-from-the-arcgis-server-using-the-javascript-api/"
---

Jason Harris of ROK Technologies [describes how easy](https://web.archive.org/web/20090311063158/http://www.roktech.net:80/devblog/index.cfm/2008/7/15/Creating-a-Simple-Layer-List-With-The-ArcGIS-Server-Javascript--REST-api) it is to work with the new ESRI ArcGIS JavaScript API.

> I thought it was time to put my money where my mouth has been these past couple of months. I have been yapping about how easy the new ArcGIS javascript api is to work with, so I thought I’d share a very simple example.

The ease and speed of developing with the JavaScript/REST API at 9.3 will probably pull many developers back into ESRI who have left over the WebADF. [I predicted](https://spatiallyadjusted.com/2008/03/18/2008-esri-developer-summit-using-the-arcgis-server-rest-api/) that we’d see many ArcIMS developers finally move off of working with those wacky AXL XML files and to a very RESTful process.

**Even Indiana Gilles likes what ESRI has done! Careful when you grab it though, rocks may still fall on your head…**

![Indiana Esri](/assets/2008/07-16-Simple-Layer-List-from-the-ArcGIS-Server-Using-the-JavaScript-API/Indy-ESRI.jpg)

Speaking of AXL being a PITA, ESRI’s REST[ful] API uses JSON which in my humble opinion is enough reason to switch off of ArcIMS, I noticed today that Safe Software is now supporting [GeoJSON](https://geojson.org/) 1.0 in FME. ESRI isn’t supporting GeoJSON with ArcGIS Server, but maybe they will in the future. JSON with ArcGIS Server REST[ful] API is a least a step in the right direction.
