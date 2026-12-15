---
layout: post
title: "Open Environments and Digital Twins"
date: 2020-08-16
tags: ["azure", "bim", "digital twin", "DTDL", "GLTF", "IFC", "MAXIMO", "microsoft", "open data", "Salesforce", "SAP", "Thoughts"]
permalink: "/open-environments-and-digital-twins/"
---

The GIS world has no idea how hard it is to work with data in the digital twin/BIM world. Most GIS formats are open, or at works readable to import into a closed system. But in the digital twin/BIM space, there is too many close data sets that makes it so hard to work with the data. The loops one must go through to import a Revit model are legendary and mostly are how you get your data into [IFC](https://en.wikipedia.org/wiki/Industry_Foundation_Classes) without giving up all the intelligence. At Cityzenith, we were able to work with tons of open formats, but dealing with Revit and other closed formats was very difficult to the point it required a team in India to handle the conversions.

All the above is maddening because if there is one thing a digital twin should do, is be able to talk with as many other systems as possible. IoT messages, GIS datasets, APIs galore and good old fashioned CAD systems. That's why open source data formats are best, those that are understood and can be extended in any way someone needs. One of the biggest formats that we worked with was [glTF](https://en.wikipedia.org/wiki/GlTF). It is widely supported these days but it really isn't a great format for BIM models or other digital twin layers because it is more of a visual format than a data storage model. Think of it similar to a JPEG, great for final products, but you don't want to work with it for your production data.

IFC, which I mentioned before, is basically a open BIM standard. IFC is actually a great format for BIM, but companies such as Autodesk don't do a great job supporting it, it becomes more of interchange file, except where governments require it's use. I also dislike the format because it is unwieldy, but it does a great job of interoperability and is well supported by many platforms.

IFC and GLTF are great, but they harken back to older format structures. They don't take advantage of modern cloud based systems. I've been looking at [DTDL (Digital Twins Definition Language)](https://github.com/Azure/opendigitaltwins-dtdl/blob/master/DTDL/v2/dtdlv2.md) from Microsoft. What I do like about DLDT is that it is based on [JSON-LD](https://en.wikipedia.org/wiki/JSON-LD) so many of those IoT services you are already working with take advantage of it. [Microsoft's Digital Twin](https://azure.microsoft.com/en-us/services/digital-twins/) platform was slow to take off but many companies, [including Bentley Systems](https://channel9.msdn.com/Shows/Internet-of-Things-Show/Bentley-iTwin-and-iModeljs-Integration-with-Azure-Digital-Twins), are leveraging it to help their customers get a cloud based open platform which is what they all want. Plus you can use services such as [Azure Functions](https://azure.microsoft.com/en-us/services/functions/) (very underrated service IMO) to work with your data once it is in there.

![Azure Digital Twins](/assets/2020/08-16-Open-Environments-and-Digital-Twins/azure-digital-twins-explorer.png)

The magic of digital twins is when you can connect messaging (IoT) services to your digital models. That's the holy grail, have the real world connected to the digital world. Sadly, most BIM and digital twin systems aren't open enough and require custom conversion work or custom coding to enable even simple integration with SAP, Salesforce or MAXIMO. That's why these newer formats, based mostly on JSON, seem to fit the bill and we will see exponential growth in their use.
