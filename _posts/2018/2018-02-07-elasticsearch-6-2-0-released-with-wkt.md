---
layout: post
title: "Elasticsearch 6.2.0 Released with WKT"
date: 2018-02-07
tags: ["elasticsearch", "Thoughts", "wkt"]
permalink: "/elasticsearch-6-2-0-released-with-wkt/"
---

[Good news](https://www.elastic.co/blog/elasticsearch-6-2-0-released) for us Elastic users:

> Several geospatial systems use [Well Known Text (WKT)](https://en.wikipedia.org/wiki/Well-known_text) as their preferred/only format for geospatial objects.  What if you wanted to use Elasticsearch for your geospatial data though?  Until 6.2, Elasticsearch has only provided the option of providing shapes in [GeoJSON](https://geojson.org/) format.   To get your WKT data into Elasticsearch, you may have to go through a complicated export + conversion process.  [No longer](https://www.elastic.co/guide/en/elasticsearch/reference/6.2/geo-shape.html#input-structure)!  You can now index a shape in a WKT string directly to Elasticsearch.

I've been using WKT quite a bit because it supports curves and now I can load WKT natively into Elasticsearch without converting it beforehand.  There is much here to think about for sure!
