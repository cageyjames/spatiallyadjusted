---
layout: post
title: "Amazon Hosting TIGER is nice, OpenStreetMap would be interesting"
date: 2009-06-06
tags: ["Thoughts"]
permalink: "/amazon-hosting-tiger-is-nice-openstreetmap-would-be-interesting/"
---

I’m sure most of you have seen the news of [Amazon hosting TIGER shapefiles](https://www.developmentseed.org/blog/2009/may/19/hosting-tiger-us-census-data-amazons-cloud/) in [S3](https://aws.amazon.com/s3/) and now in [EBS](https://aws.amazon.com/ebs/). Sure I like TIGER being available for [EC2 instances](https://aws.amazon.com/ec2/), but the real amazing stuff happens when you can work with OpenStreetMap XML data. That mounted up to either [FME Server](https://www.safe.com/about/news/press/archive/128/) or some [great open source tools](https://mapsfromscratch.com/) running on EC2 really would whole open worlds up. TIGER is the low hanging fruit here, but OSM would be the icing. My mouth waters thinking about what people could do with EC2 instances chomping on [OSM data](https://wiki.openstreetmap.org/wiki/Planet.osm). One could do the lifting yourself, but Amazon’s rates are lower than what it would cost to host it yourself and since you are already on AWS, the benefit would be huge.

**Update:** A couple people have asked, yes you need to have an EC2 instance to leverage the EBS TIGER data.
