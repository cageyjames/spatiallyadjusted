---
layout: post
title: "Plus Codes; Another Attempt at Addressing Places Without Street Addresses"
date: 2018-03-14
tags: ["google", "Plus codes", "Thoughts", "what3words"]
permalink: "/plus-codes-another-attempt-at-addressing-places-without-street-addresses/"
---

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/what3wordslogo.png?w=150)

Yes everyone knows about [What3Words](https://what3words.com/).  It was an attempt to come up with an easy way to assign addresses for places where there are none.  In the end, a proprietary addressing system will never gain traction, and of course the [inevitable eventually happened](https://github.com/github/dmca/blob/master/2016/2016-07-05-what3words.md). My personal feeling is that What3Words never really got us beyond x/y numbering and the logic behind an addressing system was not there.  Enter [**Plus codes**](https://plus.codes) which comes at this problem from a different perspective.  There is a [very detailed analysis](https://github.com/google/open-location-code/wiki/Evaluation-of-Location-Encoding-Systems) of existing methods and why they choose to go this direction that I'll leave it up to you to read.

Probably the biggest reason to pay attention is that this open addressing system was developed by Google.  In fact, [they are already implementing it in India](https://india.googleblog.com/2018/03/searching-for-indian-addresses-on.html) as we speak which goes a very long way to making this happen.

All these systems are built on the idea the world is a grid, and how deeply you drill down into that grid is your address so things need not be a single point, they can be an area which opens up many exciting ideas for addressing, especially outside of North America and Europe.  [Check out the Github](https://github.com/google/open-location-code) project to learn more.
