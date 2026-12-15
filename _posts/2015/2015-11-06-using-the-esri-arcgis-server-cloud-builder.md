---
layout: post
title: "Using the Esri ArcGIS Server Cloud Builder"
date: 2015-11-06
tags: ["arcgis server", "arcgis server cloud builder", "azure", "Thoughts"]
permalink: "/using-the-esri-arcgis-server-cloud-builder/"
---

I’ve been playing with ArcGIS for Server 10.3.1 at Matrix and we’re all about running things with hosted services.  So rather than spec out some hardware and install ArcGIS for Server on local legacy machines, we’re doing it all in the cloud.  Because I’m new here there wasn’t any legacy AWS use so I was able to pick Azure for deployment.  My logic:

*   While I’m experienced with AWS, Azure is mostly an unknown world to me.  Given we’re running Windows servers with SQL Server, why not go native.
*   I really want to give SQL Azure a spin.
*   The portal for Azure is much nicer than AWS.  They have those stupid panels in places[1](https://spatiallyadjusted.com/using-the-esri-arcgis-server-cloud-builder/) but mostly it makes logical sense.
*   Esri has Cloud Builder to simplify installation which I though would be great for starting up prototypes quickly.

So logical, no?  Well late yesterday this tweet went out by me.

https://twitter.com/jamesmfee/status/662385499382808576

I was stuck here:

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/cloudbuilder_fail-2.png)

You can literally hear the sad trombone sound.  Now [Sam Libby](https://twitter.com/s_libby) was helping troubleshoot but things were still a bit weird.  Basically as you can see in the error above, I needed to accept an EULA.  Now of course I went into the the Azure Marketplace and followed the instructions to allow the Esri VM to be deployed programmatically which is what Cloud Builder requires.  But each time it errored out the same way.

Sam offered this:

https://twitter.com/s_libby/status/662385714701570048

Basically he hit upon it.  Microsoft did something with the marketplace and for whatever reason the Cloud Builder app won’t install an Esri ArcGIS for Server VM until you actually install it first yourself.

The workaround to get the Cloud Builder app to run is actually just create a VM using the Azure Portal then delete it.

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/create_vm-2.png)

After that, the Esri Cloud Builder app runs perfectly without trouble.

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/cloudbuilder-2.png)

Philip Heede basically confirms everything.

https://twitter.com/pheede/status/662480497788891136

So the ArcGIS for Server Cloud Builder[2](https://spatiallyadjusted.com/using-the-esri-arcgis-server-cloud-builder/) works great.  While I don’t like wizards in general, it automates the processes that take time and let’s you focus on the settings for ArcGIS for Server you want to change.  I honestly haven’t installed ArcGIS for Server since it was ArcGIS Server (without the for) 9.3.1 and it was interesting to see how things have changed and how little has actually changed.

1.  Is that what they’re called? [↩](https://spatiallyadjusted.com/using-the-esri-arcgis-server-cloud-builder/)
    
2.  Seriously, why no “for” in the title, consistency folks! [↩](https://spatiallyadjusted.com/using-the-esri-arcgis-server-cloud-builder/)
