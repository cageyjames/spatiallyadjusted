---
layout: post
title: "More Portable GIS"
date: 2006-03-03
tags: ["Thoughts"]
permalink: "/more-portable-gis/"
---

![FWTools Shell](/assets/2006/03-03-More-Portable-GIS/fwtoolsshell.jpg)

Robert Wood liked the sound of the idea of running [GIS from a flash USB drive](https://spatiallyadjusted.com/2006/02/23/gis-in-your-pocket/) for those emergencies so he went out and tried to get the great [FWTools](http://fwtools.maptools.org/) running.

> After playing around a bit with 1.0.0a7 (windows release) I found I could get it to work by doing the following:
> 
> *   Edit the setfw and openev batch files so that instead of a hard coded path, the home directory is set using %cd% to supply the current directory
> *   Copying the shortcuts into the fwtools directory and removing the absolute paths from them (the OpenEV icon gets lost, but that isn’t fatal).

I’ve tried it and its works fairly well. It looks like [Robert’s gotten some responses](http://lists.maptools.org/pipermail/fwtools/2006-March/thread.html#306) on the FWTools mailing list so maybe we’ll see an updated version that takes advantage of the portability. Many developers have [run with this idea of portability](https://portableapps.com/) and given the larger USB 2.0 flash drives out there, why not? Maybe someone can set up a wiki somewhere to list the instructions for various open source programs to run on portable devices.
