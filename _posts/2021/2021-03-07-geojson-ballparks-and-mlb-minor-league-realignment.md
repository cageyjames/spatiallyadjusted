---
layout: post
title: "GeoJSON Ballparks and MLB Minor League Realignment"
date: 2021-03-07
tags: ["geojson", "geojson ballparks", "github", "json", "Thoughts"]
permalink: "/geojson-ballparks-and-mlb-minor-league-realignment/"
---

**UPDATE** - [See the plan](https://spatiallyadjusted.com/geojson-ballparks-as-json/).

Boy, where to start? First, for those who haven't been following, [this happened over the winter](https://www.mlb.com/news/new-minor-league-baseball-structure).

> Major League Baseball announced on Friday (February 12, 2021) a new plan for affiliated baseball, with 120 Minor League clubs officially agreeing to join the new Professional Development League (PDL). A full list of [Major League teams and their new affiliates](https://www.mlb.com/news/new-minor-league-affiliates-for-2021), one for each level of full-season ball, along with a complex league (Gulf Coast and Arizona) team, can be found below.

![Minor League Baseball](/assets/2021/03-07-GeoJSON-Ballparks-and-MLB-Minor-League-Realignment/MiLB_Logo.png)

What does that mean? Well for [GeoJSON Ballparks](https://github.com/cageyjames/GeoJSON-Ballparks) basically every minor league team is having a modification to it. At a minimum, the old minor league names have changed. Take the Pacific Coast League that existed for over 118 years is now part of [Triple-A West](https://en.wikipedia.org/wiki/Triple-A_West) which couldn't be a more boring name. All up and down the minor leagues, the names now just reflect the level of minor league the teams are. And some teams have moved from AAA to Single A and all around.

I usually wait until Spring Training is just about over to update the minor league teams but this year it almost makes zero sense. I've sort of backed myself into a spatial problem, unintended when I started. Basically, the project initially was just MLB teams and their ballparks. The key to that is that the teams drove the dataset, not the ballparks even though the title of the project clearly said it was. As long as nobody shared a ballpark, this worked out great. The problem now is so many teams, especially in spring training, minor leagues and fall ball, share stadiums, that in GeoJSON-Ballparks, you end up with multiple dots on top of each other. No one-to-many relationship that should happen.

So, I'm going to use this minor league realignment to fix what I should have fixed years ago. There will be two files in this dataset moving forward. One GeoJSON file of the locations of a ballpark and then a CSV (or other format) file containing the teams. Then we'll just do the old fashioned relate between the two and the world is better again.

I'm going to fork GeoJSON-Ballparks into a new project and right the wrongs I have done against good spatial data management. I'm finally ready to play centerfield!

https://youtu.be/Xq3hEMUeBGQ
