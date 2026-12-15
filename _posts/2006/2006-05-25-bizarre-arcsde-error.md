---
layout: post
title: "Bizarre ArcSDE Error"
date: 2006-05-25
tags: ["Thoughts"]
permalink: "/bizarre-arcsde-error/"
---

I’ve been building a Mosaic inside SDE from over 300 individual rasters which of course takes some time. When I came in this morning I saw that ArcCatalog had crashed (no surprise) while running the Mosaic command. I kinda figured it was just trying to do too much at one time so I went ahead and decided to add the rasters in batches. Well when I ran the first batch ArcCatalog threw this error:

_**Underlying DBMS error[ORA-00001: unique constraint (LAKEHURST.SDE_BLK_57_UK) violated]**_

A quick search on ESRI’s support site came up with this Technical Article; [Error: Underlying DBMS error](https://support.esri.com/en/technical-article/000007268)

“This error occurs when the sequence that generates new values for the ID column of SDE.GDB_OBJECTCLASSES becomes out of sync with the values already in that column. This situation does not occur under normal circumstances, but possible causes include improper use of the Oracle import function, an Oracle shutdown during an ArcGIS transaction, or manual manipulation of the ArcSDE metadata tables.”

The solution in the article worked and we are back in business, but none of the causes listed by ESRI happened. Guess they should append “ArcCatalog crashes” to then end. Still it feels kind of sloppy to manually edit SDE tables like this, but what else can you do?

![The Mosaic command actually working....](/assets/2006/05-25-Bizarre-ArcSDE-Error/mosaic.jpg)
