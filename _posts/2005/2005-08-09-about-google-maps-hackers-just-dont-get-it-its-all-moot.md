---
layout: post
title: "About Google Maps hackers just don't get it - \"It's all moot\""
date: 2005-08-09
tags: ["google maps", "Thoughts"]
permalink: "/about-google-maps-hackers-just-dont-get-it-its-all-moot/"
---

From [the comments](https://spatiallyadjusted.com/2005/08/08/google-maps-hackers-just-dont-get-it/#comments) about Google Maps Hackers:

> It’s all moot. Hardly anyone, including the GIS professionals, attaches metadata anyways. Even when you do, nobody else knows what do with it.

Actually ESRI does include metadata with their ArcWeb Services datasets. Take a look at the [U.S Street Map](https://web.archive.org/web/20131221214042/http://www.geographynetwork.com:80/explorer/explorer.jsp?goTo=details&docId=%7Bccfad7a6-1dd1-11b2-ad9e-c04bf54cbc66%7D&hasMap=true) Service metadata page. This information is available for [every ArcMap service](https://web.archive.org/web/20060107101145/http://www.geographynetwork.com:80/explorer/explorer.jsp?goTo=details&docId={5DFB388F-0C33-11D9-A59C-080020F7DF07}&hasMap=true). But it isn’t just ESRI. Geodata.gov has [extensive metadata](https://web.archive.org/web/20051107040058/http://www.geodata.gov:80/gos) as well as other providers of data (when you get satellite imagery from DigitalGlobe, they give it to you).

Before the API was released, it really wasn’t a big deal to know how up to date the information is on these web mapping services, but now that they have opened up the API, publishers need to know how relevant the information is before investing time in Google Maps. Do the hackers care? Maybe not, but if they expect professionals to ever develop using the Google Maps API, this will have to change. ESRI’s ArcWeb does offer this and I suspect when AWS 2005 is released will reap the benefits of having their metadata available for every data layer they offer.
