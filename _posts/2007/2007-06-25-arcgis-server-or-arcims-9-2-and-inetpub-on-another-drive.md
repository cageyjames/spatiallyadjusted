---
layout: post
title: "ArcGIS Server or ArcIMS 9.2 and inetpub on another drive"
date: 2007-06-25
tags: ["Thoughts"]
permalink: "/arcgis-server-or-arcims-9-2-and-inetpub-on-another-drive/"
---

OK, so most of us have their inetpub directories at “c:inetpub”, but not all. I’m one of those people. For reasons I cannot recall, my inetpub directory is on my “d:” drive. But that isn’t a problem is it? Well if you try and install either ArcGIS Server or ArcIMS 9.2 you’ll notice that ESRI assumes that everyone has their inetpub directory at “c:”. I figured this out after a couple minutes of a blank ArcGIS Server Manager page. I went into IIS Manager and noticed that Manager was pointing to “d:InetpubwwwrootArcGISManager” which of course didn’t exist. The post install was nice enough to create “c:InetpubwwwrootArcGISManager” but that isn’t where my inetpub directory is located.

So I went back into the GIS Server Post Install just to double check and make sure that I didn’t miss something.

![](/assets/2007/06-25-ArcGIS-Server-or-ArcIMS-92-and-inetpub-on-another-drive/GIS-Server-Post-Install-Spe.jpg)

And the Install Summary doesn’t reveal much.

> GIS Server Post Install Summary
> -------------------------------
> 
> Input config file: C:Documents and SettingsFeeMy Documentsagspostinstall.xml
> 
> Configure as server object manager. Configure as server object container.
> 
> ArcGIS SOM account: ArcGISSOM ArcGIS SOC account: ArcGISSOC ArcGIS WebServices account: ArcGISWebServices
> 
> Server directories: Output directory: c:arcgisserverarcgisoutput Cache directory: c:arcgisserverarcgiscache Jobs directory: c:arcgisserverarcgisjobs
> 
> Virtual directories: Output virtual directory: http://localhost/arcgisoutput Cache virtual directory: http://localhost/arcgiscache Jobs virtual directory: http://localhost/arcgisjobs

And heaven forbid if you try and install to a computer that doesn’t have a “c:” drive. Anyway, this probably needs to be address at some point. So if this happens to you, just copy the “c:InetpubwwwrootArcGIS” folder to your IIS drive.

**Update: **JT points out a [KB article](https://web.archive.org/web/20081026050604/http://support.esri.com:80/index.cfm?fa=knowledgebase.techarticles.articleShow&d=32546) that explains the why and how to fix the issue. Yea, its a huge PITA.

**Update 2: **Word from ESRI is that this will be fixed at the next release.
