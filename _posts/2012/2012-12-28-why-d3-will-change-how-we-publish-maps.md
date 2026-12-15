---
layout: post
title: "Why d3 Will Change How We Publish Maps"
date: 2012-12-28
tags: ["Thoughts"]
permalink: "/why-d3-will-change-how-we-publish-maps/"
---

Publishing maps to the web. Simple right? Just reproject all your data to web mercator and be done with it. Have we all learned to live with the crazy distortion? Do we need mercator to help us get our galleons from the Spanish Main back to the king? Of course not, but we’ve all learned the world is not flat since then.

![Bill Gates](/assets/2012/12-28-Why-d3-Will-Change-How-We-Publish-Maps/Bill-Gates-Flat-Earth.jpg)

Five years ago [I complained](https://www.spatiallyadjusted.com/mapping-the-poles/) about [polar projections](https://spatiallyadjusted.com/2008/01/31/problems-with-mapping-around-the-poles/) because of a project I was working on. I even offered up a SVG example from Esri’s ArcWeb project (that’s how desperate I was!). What I ended up doing is using web mercator and then “transitioning” to Bipolar Oblique Conic Conformal as needed. It was ugly but the client was happy.

Well I’ve never really abandoned this quest. SVG has always seemed to hold a promise for client side projections of data, but support has been weak. This fall a new project has really gotten my attention, [D3](https://github.com/d3/d3).

> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.

Bingo, D3 takes the browser out of the equation so you can just focus on the visualization. The really cool thing about D3 is that it [gives you geographic projections](https://github.com/d3/d3/wiki). You can even add your own [custom projections](https://github.com/d3/d3-plugins/tree/master/geo/projection). Finally a library that gives you the ability to publish the data the way you want, rather than shoehorning it into some [crazy projection](http://docs.openlayers.org/library/spherical_mercator.html) named after a guy who probably thought there were sea monsters.

The [examples are great](https://github.com/d3/d3/wiki/Gallery) and this [sick D3 satellite view](http://dev.geosprocket.com/d3/sat/) from [@vtcraghead](https://twitter.com/vtcraghead)

![D3 Sat](/assets/2012/12-28-Why-d3-Will-Change-How-We-Publish-Maps/d3-sat.png)
