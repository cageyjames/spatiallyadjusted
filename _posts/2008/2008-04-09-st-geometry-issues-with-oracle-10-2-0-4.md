---
layout: post
title: "ST_Geometry Issues With Oracle 10.2.0.4"
date: 2008-04-09
tags: ["Thoughts"]
permalink: "/st_geometry-issues-with-oracle-10-2-0-4/"
---

[Dave Smith](http://surveying-mapping-gis.blogspot.com/) has [been](http://surveying-mapping-gis.blogspot.com/2008/04/software-alert-for-arcgis-server-92.html) [blogging](http://surveying-mapping-gis.blogspot.com/2008/04/additional-information-on-stgeometry.html) about the issues with ST_Geometry on Oracle 10g.

> Recently two ESRI customers have reported problems to ESRI Technical Support after upgrading to Oracle 10.2.0.4. The Oracle upgrade appears to be deleting some schema elements we require for the spatial type (ST_GEOMETRY). Uninstalling the upgrade to restore the prior version of Oracle does not work. ESRI is in contact with Oracle and we are working together to understand and quickly resolve the problem in this Oracle 10.2.0.4 patch upgrade.

It is a weird issue that came up and a problem on Oracle’s end. What is even more bizzare is that it really hasn’t gotten much play on ESRI’s Support Forums.

There is a [thread in the support forums](https://community.esri.com/welcome?c=158&f=2291&t=250200&mc=8), but it really isn’t that clear to what the problem is and how to fix it (well we know there needs to be a patch, but that isn’t really spelled out on the forums).

I can only speculate that either that there aren’t many Oracle users rushing to upgrade to 10.2.0.4 or there aren’t many Oracle SDE users dealing with ST_Geometry. This is a really weird situation if you ask me if it trickles down from a regional office.

![Jedi Mind Trick](/assets/2008/04-09-ST_Geometry-Issues-With-Oracle-10204/jedi-mind-trick.jpg)

**“This isn’t the support you are looking for”**
