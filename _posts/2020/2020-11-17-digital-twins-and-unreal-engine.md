---
layout: post
title: "Digital Twins and Unreal Engine"
date: 2020-11-17
tags: ["digital twin", "photorealistic", "Thoughts", "Twinmotion", "unreal engine"]
permalink: "/digital-twins-and-unreal-engine/"
---

I've had a ton of experience with Unity and Digital Twins but I have been paying attention to Unreal Engine. I think the open nature of Unity is probably more suited for the current Digital Twin market, but competition is so important for innovation. [This project where Unreal Engine was used to create a digital clone of Adelaide](https://www.unrealengine.com/en-US/spotlights/a-virtual-clone-of-adelaide-for-digital-twin-and-smart-city-applications) is striking but the article just leaves me wanting for so much more.

> A huge city environment results in a hefty 3D model. Having strategies in place to ease the load on your workstation is essential. “Twinmotion does not currently support dynamic loading of the level of detail, so in the case of Adelaide, we used high-resolution 3D model tiles over the CBD and merged them together,” says Marre. “We then merged a ring of low-resolution tiles around the CBD and used the lower level of detail tiles the further away we are from the CBD.”

Well, that's how we did it at Cityzenith. Tiles are the only way to have the detail one needs in these 3D worlds and one that geospatial practitioners are very used to dealing with their slippy maps. The eye-candy that one sees in that Adelaide project is amazing. Of course, scaling one city out is hard enough but doing so across a country or the globe is another. Still, this is an amazing start.

https://vimeo.com/473279460

Seeing Epic take [Twinmotion](https://www.unrealengine.com/en-US/get-now/twinmotion) and scale it out this way is very exciting because as you can see from that video above, it really does look photorealistic.

But this gets at the core of where Digital Twins have failed. It is so very easy to do the above, crate an amazing looking model of a city, and drape imagery across it. It is a very different beast to actually create a Digital Twin where these buildings are not only linked up to external IoT devices and services but they should import BIM models and generalize as needed. They do so some rudimentary analysis of shadows which is somewhat interesting, but this kind of stuff is so easy to do and there are so many tools to do it that all this effort to create a photorealistic city seems wasted.

https://youtu.be/ScvvfMOpmno

I think users would trade photorealistic cities for detailed IoT services integration but I will watch [Aerometrex](https://aerometrex.com.au/) continue to develop this out. Digital Twins are still stuck in sharing videos on Vimeo and YouTube, trying to create some amazing realistic city when all people want is visualization and analysis of IoT data. That said, Aerometrex has done an amazing job building this view.
