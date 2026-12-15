---
layout: post
title: "GSS - Style your web maps with CSS client side"
date: 2009-05-22
tags: ["Thoughts"]
permalink: "/gss-style-your-web-maps-with-css-client-side/"
---

As [Steve pointed out](https://twitter.com/TheSteve0/status/1885888229), this is does deserve two exclamation points!!

> Just like CSS for styling web pages, GSS is a specification for designing maps. Adapted for dynamic data sources, GSS can define changing geographic elements, display multiple datasets, and even respond to contextual tags like “condition:poor”.

[Very tasty](https://web.archive.org/web/20120504143142/http://map.cartagen.org:80/)! Just look at this simple GSS and how you can render maps on the client.

    body: {
    fillStyle: "#fff",
    lineWidth: 0,
    },
    
    node: {
    fillStyle: "#ddd",
    strokeStyle: "#090",
    lineWidth: 0,
    radius: 1
    },
    
    way: {
    strokeStyle: function() {
    return "rgba(1,1,1,0.7)"
    //return color_from_string(this.user)
    },
    strokeStyle: "#ccc",
    lineWidth: 3
    },
    
    leisure: {
    fillStyle: "#2a2",
    lineWidth: 3,
    strokeStyle: "#181"
    }

[Previous conversation](https://spatiallyadjusted.com/2009/04/21/sharing-cartography/) about styling GIS data.
