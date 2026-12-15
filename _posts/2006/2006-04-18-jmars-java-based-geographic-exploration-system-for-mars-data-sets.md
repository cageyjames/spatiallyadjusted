---
layout: post
title: "JMARS - Java based Geographic Exploration System for Mars data sets"
date: 2006-04-18
tags: ["Thoughts"]
permalink: "/jmars-java-based-geographic-exploration-system-for-mars-data-sets/"
---

Hmm, yea I used Geographic Exploration System again in one of my posts. Once you start using the term you can’t stop (kinda like “consume web services”).

Well beyond all that I saw that Arizona State University has a Java program called [JMARS](https://jmars.mars.asu.edu/) (Java Mission-planning and Analysis for Remote Sensing) which “provides easy access to many different Mars data sets, including [MOC](http://www.mars.asu.edu/data/moc_256/), [MOLA](http://www.mars.asu.edu/data/mola_color/) and [THEMIS](http://themis.asu.edu/), and allows the user to combine these into a single image”. JMARS supports Java Web Start so you can launch right from your web browser. In typical Java frustration though it requires J2SE 1.4.2 and of course I had 1.5.x only. Once you [get that figured out](https://web.archive.org/web/20090221154429/http://jmars.asu.edu:80/requirements.html) is a really impressive way to view raster information from Mars.

One really interesting feature is that new datasets are constantly being added to JMARS because the [Mars Odyssey spacecraft](https://web.archive.org/web/20130614135554/http://www.jpl.nasa.gov/missions/current/2001marsodyssey.html) is [still taking THEMIS pictures](http://themis.asu.edu/latest.html) of the surface. You can also load shapefiles, GML or even ASCII (assuming you have such files for Mars).

![JMARS map window - Go Sun Devils!](/assets/2006/04-18-JMARS--Java-based-Geographic-Exploration-System-for-Mars-data-sets/JMARS.jpg)
