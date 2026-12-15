---
layout: post
title: "Oracle enters the cloud (MySQL Enterprise too)"
date: 2008-09-23
tags: ["Thoughts"]
permalink: "/oracle-enters-the-cloud-mysql-enterprise-too/"
---

[Oracle and Amazon today announced](https://web.archive.org/web/20081029035653/http://www.marketwatch.com:80/news/story/oracle-unveils-new-cloud-computing/story.aspx?guid=%7B14A49720-287E-4EDF-A60D-A3C2F809D8CA%7D&dist=hppr) that Oracle would be offering [some of their products inside Amazon’s EC2 cloud](https://aws.amazon.com/blogs/aws/hello-oracle/).

> The [Oracle Database 11g](https://www.oracle.com/database/technologies/xe-downloads.html), [Oracle Fusion Middleware](https://web.archive.org/web/20100618231825/http://www.oracle.com/products/middleware/index.html), and [Oracle Enterprise Manager](https://www.oracle.com/enterprise-manager/) can now be licensed to run in the cloud on [Amazon EC2](https://aws.amazon.com/ec2/). Customers can even use their existing software licenses with no additional license fees.

While I see nothing specifically about Oracle Spatial, I assume is can be licensed as well on the cloud. The benefit to everyone is outside of licensing costs, the ability to launch the [Oracle AMIs on EC2](https://web.archive.org/web/20100830100209/http://developer.amazonwebservices.com:80/connect/kbcategory.jspa?categoryID=205) and be [up and running in no time](https://web.archive.org/web/20100527180712/http://www.oracle.com:80/technology/tech/cloud/demos/oracle_on_ec2_viewlet_swf.htm). That plus the scaleability of EC2 (and thus Oracle) means that you don’t have to worry about hardware limitations with your applications. RSP Architects uses SQL Server as our database of choice, and while I would have been able to run Oracle in a virtual server, I no longer have to worry about hardware constraints to our development. Just license (which of course I realize is a problem for some people) and start loading the database. I’m anxious to see how [ArcGIS](https://www.esri.com/en-us/arcgis/products/arcgis-enterprise/overview) connects to Oracle Spatial on [EC2](https://aws.amazon.com/ec2/) and what kind of performance I can expect.

**Cloudzilla could be unbeatable with Oracle in his hands**

![Cloudzilla carries Oracle onshore](/assets/2008/09-23-Oracle-enters-the-cloud-%28MySQL-Enterprise-too%29/oracle-godzilla.jpg)

Now for those who want to avoid Oracle, [MySQL Enterprise as well](https://web.archive.org/web/20101202181758/https://aws.amazon.com/solutions/featured-partners/mysql/) in the Amazon Cloud.
