---
layout: post
title: "Driving Directions using Virtual Earth"
date: 2005-10-20
tags: ["driving directions", "Thoughts", "virtual earth"]
permalink: "/driving-directions-using-virtual-earth/"
---

Link - [Driving Directions using Virtual Earth](https://web.archive.org/web/20060907065159/http://overlay.viavirtualearth.com:80/Overlay/DrivingDirectionsVE/)

I just saw this very cool Virtual Earth application appear in my PubSub Virtual Earth feed. According to the [programmers blog](https://docs.microsoft.com/en-us/archive/blogs/):

> This demo demonstrates how to leverage the MapPoint Web Service (MWS) in order to do driving directions using the current version of VE. The upcoming version of VE will have driving directions built in but meanwhile you can use this application to get routes using the current version

Pretty cool way to fix a problem with Virtual Earth using another Microsoft product. He uses an asp.NET page talks to the MWS that returns XML that is then parsed by the JavaScript using XMLHttpRequest. That my friends is classic AJAX. It works pretty well and beyond the GUI problems that I think Virtual Earth has, this is a cool mashup.

![Virtual earth directions](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2020/04/virtual_earth_directions.jpg "virtual_earth_directions.jpg")
