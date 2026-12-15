---
layout: post
title: "GIS without GIS Servers"
date: 2014-09-08
tags: ["agic", "node.js", "postgis", "Thoughts"]
permalink: "/gis-without-gis-servers/"
---

My bandmate, [Sheldon McGee](https://github.com/tooshel), and I presented at [AGIC 2014](http://agicsymposium.org) on how to serve up vector data in Google Maps without using some crazy GIS Server type software. Just a little [node.js](https://nodejs.org/en/) and some [PostGIS](http://www.postgis.org) is all one needs. You can view the presentation by clicking [this link](http://tooshel.github.io/agic2014/#/) and [view the code on Github](https://github.com/tooshel/node-gis-server) which is a fork of Mano Marks’ [fork of Bill Dollins’ original code](https://blog.geomusings.com/2014/02/18/a-little-deeper-with-node-and-postgis/).

Some of our goals with this project are to extend the Node.js to work with SQL Server and possibly Oracle[1](https://www.spatiallyadjusted.com/gis-without-gis-servers/). Possibly even write spatial objects to PostGIS from the app[2](https://www.spatiallyadjusted.com/gis-without-gis-servers/2/). We used Google Maps for this demo but I think the sweet spot is TileMill generated background tiles with Leaflet.js.

1.  I might need beer for that [↩](https://www.spatiallyadjusted.com/gis-without-gis-servers/)
    
2.  Oddly that was a big question from the audience after our presentation [↩](https://www.spatiallyadjusted.com/gis-without-gis-servers/2/)
