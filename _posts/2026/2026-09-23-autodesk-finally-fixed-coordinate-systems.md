---
layout: post
title: "Autodesk Finally Fixed Coordinate Systems. Took Them Long Enough."
date: 2026-09-23
tags: ["gis", "aec", "interoperability", "autodesk", "fme", "coordinate-systems"]
permalink: "/autodesk-finally-fixed-coordinate-systems/"
---

Unified geolocation engine.  
One coordinate system across three products.  
No more floating buildings.

What they actually mean is:

> "We fixed the embarrassing part of this problem — the part that was making us look bad internally."

## What "Unified" Is Supposed to Mean

Somewhere in the pile of INTERGEO week announcements — between the fourteenth "AI-powered digital twin" pitch and a booth handing out stress balls shaped like total stations — [Autodesk quietly shipped a unified geolocation engine](https://www.geoweeknews.com/articles/autodesk-quietly-unified-its-coordinate-systems/) linking Forma, Revit, and Civil 3D. Nobody put this one on a keynote slide, which tells you almost everything about how the marketing department ranks "solved a real problem" against "said AI four hundred times." On paper it promises:

- A site address or lat/long that actually propagates
- A Revit model that drops onto a site and stays there
- Civil 3D that understands where a design lives without a re-georeferencing seance
- One shared source of truth instead of three products quietly lying to each other

I have gone without this for basically my entire career, and I've watched perfectly competent engineers torch an afternoon because a DWG carried the wrong local system, or because "NAD83" meant five different things to five different tools in the same building on the same day. I am not exaggerating for the blog. This is just Tuesday in AEC. It has been Tuesday in AEC since before some of you were allowed to vote.

And here's the part that should embarrass everyone involved: this idea didn't come from Autodesk. It came from GIS and surveying, where an entire discipline exists because coordinate reference systems are contested, versioned, and redefined more often than a startup's mission statement. Even there it only works because everyone eventually agrees to point at the same registry instead of arguing from vibes. The PROJ project — the open-source engine quietly doing the actual math under FME, QGIS, and, ironically, a chunk of Autodesk's own stack — has spent decades cataloguing exactly how much of a mess a phrase as innocent-sounding as "NAD83" can be: [PROJ: cartographic projections and coordinate transformations](https://proj.org/en/stable/about.html).

AEC borrowed the vocabulary of geolocation for years without ever borrowing the discipline that makes it trustworthy. Now they've borrowed a little of the discipline too. Slow clap.

## The Silent Role Nobody Talks About

Every project, no matter how modern the tooling gets, quietly runs on a person who does not exist on any org chart. You know the one. The person who knows:

- Which "NAD83" this drawing actually means — 1986, HARN, or 2011, and God help you if it's undocumented
- Which vertical datum the model assumes, versus the one the DOT is quietly expecting
- Which projection a given state agency has used since before GPS was a consumer product
- Why the model is six feet underground, and why that is somehow not considered a bug by whoever shipped it

They're not a surveyor. They're not a GIS admin. Half the time they're not even staffed on the project — they're just the poor soul three people remembered to call.

They're a human index. I have been that person more times than I care to admit, usually unpaid, usually on a Friday afternoon.

No platform scales by quietly depending on a human index. It just scales the number of Fridays that person loses.

## Complexity Didn't Go Away — It Just Went Dark

Old-school CAD and GIS made this complexity visible, whether you liked it or not: `.prj` sidecar files, named EPSG codes, a transformation you had to consciously pick. Ugly, sure. But you couldn't pretend the coordinate system wasn't there, because it was sitting in your face demanding a decision like an unpaid parking ticket.

Modern platforms hide that same complexity behind a nicer coat of paint: auto-detected systems, a pin that drops on a map like magic, a "smart" default nobody in the room actually chose. The [OGC's WKT representation for coordinate reference systems](https://www.ogc.org/standards/wkt-crs/) exists for exactly this reason — because "smart default" and "correct" are two very different claims, and somebody, somewhere, eventually has to write down which one you actually got. Usually that somebody is me, six months later, staring at a model that's underground.

Give Autodesk credit: they reviewed over two thousand mismatched labels to get Forma, Revit, and Civil 3D to stop lying to each other. That's real, thankless, unsexy engineering, and I genuinely respect whoever fought for that over the hundredth roadmap pitch for an AI copilot nobody asked for. But let's be precise about what got fixed, because "unified coordinate systems" is doing a lot of heavy lifting in that press release: it fixed a naming disagreement between three products from one vendor. It did not fix the coordinate system. It fixed the label on the coordinate system. Those are not the same achievement, no matter how the headline reads.

Invisible complexity doesn't reduce the work. It just mails the invoice to whoever finds it next — usually a surveyor, three vendors and two years downstream, long after everyone who could explain it has moved on to a different company.

## Why This Breaks at Scale

Unified geolocation stops helping the second you leave the Autodesk building, which, last I checked, is most of the industry:

- When the vertical datum is assumed instead of stated
- When a custom state-plane projection predates the software that's supposed to understand it, sometimes by decades
- When "located" quietly stops meaning "located correctly" and nobody notices until the concrete's poured
- When the handoff crosses a vendor boundary and the metadata just... doesn't survive the trip

The geospatial community has known how to do this properly for years, we just never got the marketing budget for it. Standards like [STAC](https://stacspec.org/) and the OGC's CRS specs work because they treat coordinate metadata as actual infrastructure — an explicit, machine-readable claim about what a number means — instead of a courtesy note left for whoever's desperate enough to go digging. Most "unified geolocation" features still treat the coordinate system like a UI nicety instead of a contract that has to survive an export, a decade, and at least one intern.

## What Real Interoperability Requires

Real interoperability is boring. That's not a knock, that's the entire point:

- Mandatory, explicit CRS metadata on every dataset, no shrugging allowed
- Vertical datums stated outright, never implied and never guessed
- Transformations you can actually see happen, not silent ones you have to reverse-engineer at 2am
- Someone specific who owns the geodesy, not "whoever complains loudest wins the argument"
- Fewer "smart" defaults, more decisions you can actually point at

That's the difference between a keynote demo — one building landing cleanly on one site, on a good day, with the wind at your back — and a pipeline that survives a DOT handoff, a subcontractor's export, and three years of drift without anyone crying. FME has been living in exactly that gap since 2001, one reader, writer, and reprojector at a time, because somebody has always had to do the part the CAD vendors decided was beneath them.

## The Uncomfortable Truth

Most CAD platforms don't actually want full geospatial interoperability, no matter what the slide deck says. What they want is:

- Fewer support tickets about buildings floating in the Gulf of Guinea
- A clean demo that doesn't blow up on stage
- Fewer awkward questions from surveyors who've seen this movie before
- Users who quietly blame themselves when a model shows up six feet underground

That's not interoperability. That's damage control wearing a nicer shirt.

## A Better Question

Instead of asking "can a Revit model land on the right site," which is a low bar dressed up as an achievement, the industry should be asking: can this model's coordinate system still be verified, three tools and two vendors later, without somebody calling me on a Friday?

Until the answer is yes, "unified coordinate systems" is just a nicer name for the same reprojection headache FME, and the rest of us doing this work by hand, have been quietly cleaning up for twenty-five years.

---

Unified coordinate systems isn't a feature.

It's a promise — and right now, Autodesk has only kept the part of it that stays inside their own product line. The rest of us are still on the hook for everything outside it.
