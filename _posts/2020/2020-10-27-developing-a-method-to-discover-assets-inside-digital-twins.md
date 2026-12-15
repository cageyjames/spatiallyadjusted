---
layout: post
title: "Developing a Method to Discover Assets Inside Digital Twins"
date: 2020-10-27
tags: ["Apple Glass", "digital twin", "Google Glass", "H3", "iot", "pixel8", "Placekey", "POI", "Thoughts", "uber", "UBID"]
permalink: "/developing-a-method-to-discover-assets-inside-digital-twins/"
---

On Monday I had a bit of a tweetstorm to get some thoughts on paper.

> Thinking about addressing but inside buildings.
>
> — James Fee (@jamesmfee) October 26, 2020

In there I laid out what I thought addressing inside a building should look like. A couple of responses came to the "why" or "this isn't an issue" but the important thing here is with smart buildings, they need to be able to route people not only to offices for "business" but workers to IoT devices to act upon issues that might occur (like a water valve leaking in a utility closet). Sure one, could just pull out an as-built drawing and navigate, or in the case of visiting a company, the guard at the front door, but if things such as Apple Glass and Google Glass start becoming a real thing, we'll need a true addressing system to get people where they need to be.

Apple and Google are working this out themselves inside their ecosystems but there needs to be an open standard that people can use inside their applications to share data. I mentioned [Placekey](http://www.placekey.io) as a good starting point with their what@where.

![](/assets/2020/10-27-Developing-a-Method-to-Discover-Assets-Inside-Digital-Twins/Screen-Shot-2020-10-27-at-3.19.35-PM.png)

The what is an address - poi encoding and the where is based on [Uber's H3 system](https://eng.uber.com/h3/). As great as all this is, it doesn't help us figure out where the leaky valve is in the utility closet. This all is much better than other systems and is a great way to get close. I've not seen any way to create extensions to Placekey to do this but we'll punt the linking problem for now.

The other problem with addressing inside a building is the digital twin might not be in any projection that our maps understand. So we'll need to create a custom grid to figure out where the IoT and other interesting features are located. But there seems to be a standard being created that solves just this problem, [UBID](https://www.energy.gov/eere/buildings/unique-building-identifier-ubid).

> UBID builds on the open-source grid reference system and is essentially the north axis-aligned "bounding box" of the building's footprint represented as a centroid along with four cardinal extents.

I really like this, it might even compete with Placekey, but that's not my battle, I'm more concerned with buildings in this use case. There is so much to UBID to digest and I encourage you to [read the Github](https://github.com/pnnl/buildingid/blob/master/FAQ.md) to learn more.

But if we can link these grids of buildings, with a Placekey, we have a superb method of navigating to a building POI and then drilling down into navigating to that location using all the great work that companies like [Pixel8](https://web.archive.org/web/20210625210805/https://pixel8.earth/) are doing. But all that navigation stuff is not my battle, just a location of an IoT sensor in a digital twin that may or may not be in a project we can use.

Working toward that link, a unique grid of a digital twin to a Placekey would solve all problems with figuring out where an asset inside a building is and what is going on at that location. The ontologies to link this could open up whole new methods of interrogation of IoT devices and so much more. e911 and similar systems could greatly benefit from this as well.
