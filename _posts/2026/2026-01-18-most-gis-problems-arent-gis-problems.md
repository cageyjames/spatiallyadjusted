---
layout: post
title: "Most GIS Problems Aren’t GIS Problems"
date: 2026-01-18
tags: ["gis", "data infrastructure", "workflows", "metadata", "enterprise systems", "scale"]
permalink: "/most-gis-problems-arent-gis-problems/"
---

After a few decades working around GIS, I’ve come to a fairly reliable conclusion: when something goes wrong, it’s almost never because the GIS “didn’t work.” The map rendered. The analysis ran. The coordinates were fine. The problem is usually everything wrapped around it.

GIS just happens to be where organizational issues finally become visible.

When people say “the GIS is wrong,” what they often mean is that upstream data was late, incomplete, or quietly changed shape. Or that nobody ever agreed on what “correct” meant in the first place. Or that a workflow designed for a single analyst in 2009 is now expected to support an enterprise, real-time decision system. GIS didn’t fail. It faithfully reflected the mess it was handed.

This is why GIS teams so often end up acting as institutional truth serum. Spatial systems have an annoying habit of forcing assumptions into the open. Schema drift shows up immediately. Missing metadata becomes painful instead of theoretical. Conflicting business rules can’t hide behind spreadsheets once you try to overlay them on the same map. GIS doesn’t create these problems; it exposes them.

A lot of this stems from the fact that GIS is frequently treated as a product rather than as infrastructure. Organizations invest heavily in tools and visualization, but far less in the unglamorous work of data ownership, lineage, and operational workflows. The expectation becomes “just make a map,” even when the underlying data pipeline is brittle, undocumented, or owned by three different teams who don’t talk to each other. Unsurprisingly, the map becomes the scapegoat.

If you’ve spent time dealing with [schema drift](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-schema-drift), broken handoffs between systems, or unclear data lineage, you’ve already seen how this plays out. The spatial analysis is usually the easy part. Making the data trustworthy, repeatable, and explainable is where things actually break.

This is also why GIS problems tend to reveal themselves as workflow problems under closer inspection. Data arrives out of order. Updates are manual when they should be automated. Processes depend on tribal knowledge instead of explicit state. When something fails, the recovery path is “rerun it and hope nothing bad happens.” At small scale, this is annoying. At large scale, it’s a liability. The spatial component just amplifies the consequences.

Metadata is another frequent culprit. Not the abstract idea everyone agrees is important, but the practical kind that answers uncomfortable questions: where did this come from, when was it last updated, and what assumptions were baked into it? Without that context, even perfectly accurate spatial data becomes suspect. This is why concepts like [data lineage](https://en.wikipedia.org/wiki/Data_lineage) and the idea of [data contracts](https://www.thoughtworks.com/insights/podcasts/technology-podcasts/data-contracts-what-why) matter far more in practice than most GIS discussions acknowledge.

The slightly uncomfortable truth is that GIS often gets blamed for organizational failures because it sits at the intersection of data, process, and decision-making. It’s where ambiguity turns into something concrete enough to argue about. That makes it an easy target, especially when the real fixes involve governance, incentives, and long-term operational thinking rather than another dashboard.

Over time, I’ve come to see mature GIS systems as a lagging indicator. When they’re struggling, it’s usually because the surrounding systems are struggling. When they’re working well, it’s often because someone invested in boring, foundational things: clear ownership, explicit workflows, and data that behaves like an asset instead of a side effect. GIS didn’t magically get better. The environment around it did.

So when the next “GIS problem” surfaces, it’s worth pausing before diving into symbology, projections, or performance tuning. Those things matter, but they’re rarely the root cause. More often than not, GIS is just doing its job: making it painfully obvious where the real problems live.

And yes, it will continue to get blamed for them anyway.
