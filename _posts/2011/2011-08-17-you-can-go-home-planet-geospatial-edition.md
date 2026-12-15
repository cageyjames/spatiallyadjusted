---
layout: post
title: "You Can Go Home -- Planet Geospatial Edition"
date: 2011-08-17
tags: ["Thoughts"]
permalink: "/you-can-go-home-planet-geospatial-edition/"
---

So about a year ago, something happened with my old hosting service. They made some backend change where they switched out the version of Python that worked with all my websites, to a weird flavor that basically broke everything. So I had a decision to make, I had to move [Planet Geospatial](https://spatiallyadjusted.com/planetgs/) to a new host and get everything set up again. The only mistake I made back then was thinking I was smarter than I am. Rather than just migrate the code of Planet Geospatial, I’d convert the service into a [Wordpress](https://wordpress.org/) site using [FeedWordPress](https://fwpplugin.com/). I exported the feeds and easily got Wodpress working as well as the plugin. Everything looked great…

![BBQ](/assets/2011/08-17-You-Can-Go-Home--Planet-Geospatial-Edition/bbqpitdisaster.gif)

You many have noticed a couple things about Planet Geospatial in the past year. First off the site was slow as a dog, basically PHP ran every time you accessed the site and checked to see if any of the hundreds of feeds needed to be updated. If so it updated the feed in the database which by itself wasn’t too slow, but coupled with people accessing the site, things were very pokey. On top of it, the entries in Planet Geospatial sometimes pointed to the Planet Geospatial website itself and not the actual blog location. This meant that you couldn’t get to whatever article you wanted to read. The feed parser choked on a couple feeds and generally these were the ones that were updated often.

Last week I decided I couldn’t take it more. The Wordpress version of Planet Geospatial had been under my skin for months and people started noticing that it wasn’t working right. Clearly something had to be done. So I did what I should have done a year ago, moved Planet Geospatial back to running on the [Planet Venus](http://intertwingly.net/code/venus/) aggregator. As of this morning, the DNS has been updated[ref]I would appear I brought down both [Planet Geospatial](https://spatiallyadjusted.com/planet-geospatial-and-the-dns/) and the [NY Times](http://allthingsd.com/20110816/nytimes-com-homepage-down/) last night[/ref] and things appear to be running perfectly.

This all taught me a lesson. Never use a [CMS](https://en.wikipedia.org/wiki/Content_management_system) for anything that is important to you. Wordpress, Drupal, SharePoint, etc will do nothing but disappoint you. That’s why I’m going to convert my blog here in the next month or two away from Wordpress to a flat file [Markdown](https://daringfireball.net/projects/markdown/) formatted system built using either [Blosxom](https://web.archive.org/web/20190512193011/http://www.blosxom.com/)[ref]Going back to my roots with Perl[/ref] or [Marco’s](https://marco.org/) [Second Crack](https://web.archive.org/web/20151207104823/http://www.marco.org:80/secondcrack) if he ever releases it. Blogging will be nothing but zen…

**Update:** [@tooshel](https://twitter.com/tooshel) points out that [Octopress](http://octopress.org/) might just be what I’m looking for.
