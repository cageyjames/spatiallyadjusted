---
layout: post
title: "Arrays in GeoJSON"
date: 2021-04-06
tags: ["geojson", "qgis", "Thoughts"]
permalink: "/arrays-in-geojson/"
---

So my [last post was very positive](https://spatiallyadjusted.com/geojson-ballparks-as-json/). I figured out how to relate the teams that share a stadium with the stadium itself. This was important because I wanted to eliminate the redundant points that were on top of each other. For those who don't recall, I have an [example in this gist](https://gist.github.com/cageyjames/3cc595d5523058d89f094b43072af75d):

![](/assets/2021/04-06-Arrays-in-GeoJSON/ballparkarray.png)

Now I mentioned that there were issues displaying this in GIS applications and was promptly told I was doing this incorrectly:

https://twitter.com/sfkeller/status/1378765482581458947?s=20

If you click on that tweet you'll see basically that you can't do it the way I want and I have to go back to the way I was doing it before:

https://twitter.com/alexgleith/status/1378826009122807809?s=20

I had a conversation with [Bill Dollins](https://twitter.com/billdollins) about it and he sums it up susinctly:

> I get it, but "Do it this way because that's what the software can handle" is an unsatisfying answer.

So I'm stuck, I honestly don't care if QGIS can read the data, because it can. It just isn't optimal. What I do care about is an organized dataset in GeoJSON. So my question that I can't get a definitive answer, "is the array I have above valid GeoJSON code?". From what I've seen, yes. But nobody wants to go on record as saying absolutely. I could say, hell with it I'm moving forward but I don't want to go down a dead end road.
