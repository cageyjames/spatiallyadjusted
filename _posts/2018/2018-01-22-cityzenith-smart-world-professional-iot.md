---
layout: post
title: "Cityzenith Smart World Professional IoT"
date: 2018-01-22
tags: ["aws", "iot", "rabbitmq", "Thoughts"]
permalink: "/cityzenith-smart-world-professional-iot/"
---

I know, I used the buzzword IoT in my title above.  _Stay with me though!_  We think about IoT as a link between a physical device (your Nest thermostat for example) and the digital world (your Nest app on your iPhone), but it is so much more.  While we have been working with many IoT providers such as [Current by GE](https://www.gecurrent.com/) we've also fundamentally changed how our backend APIs work to embrace this messaging and communication platform.

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/awsiot.png?w=150)

Using [AWS IoT Services](https://aws.amazon.com/iot/) everything that happens in our backend API can alert our front end apps to their status.  This ties very nicely into our Unity front-end Smart World Professional application because it can tell you exactly what is happening to your data.  Uploading a detailed [Revit](https://en.wikipedia.org/wiki/Autodesk_Revit) model?  The conversion to [glTF](https://en.wikipedia.org/wiki/GlTF) occurs in the background, but you know exactly where the process is and exactly what is going on.  Those throbber graphics web apps throw up while they wait for a response from the API are worthless.  Is the conversion process two thirds the way through or just 10%?  Makes a big difference don't you think?

Where this really starts to matter is our analytics engine, Mapalyze.  If I'm running a line of sight analysis for a project in downtown Chicago, there is a ton that is going on from the 3D models of all the buildings to trees, cars and the rest that can affect what you can see and can't see.  Or detailed climate analysis where there are so many variables from the sun, weather (wind, temperature, rain) and human impacts that these models can take a very long time to run.  By building the AWS IoT platform into our backend, we can provide updates on the status of any app, not just ours.  So if you want to call Smart World Professional Mapalyze from within [Grasshopper](https://www.grasshopper3d.com/) or [QGIS](https://www.qgis.org/en/site/), you won't get a black box.

![](https://wp-s52f10mjtl.pairsite.com/wp-content/uploads/2019/09/rabbitmq.jpg?w=150)

In the end what this means is Smart World Professional is "just another IoT device" that you will be able to bring into your own workflows.  Really how this is all supposed to work, isn't it?  For those who want to get deeper on how we're doing this, [read up on MQTT](https://github.com/rabbitmq), there is a standard under here that everyone can work with even if you're not on the AWS platform.
