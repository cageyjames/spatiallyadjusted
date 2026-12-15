---
layout: post
title: "The Lie of “Self-Service” GIS"
date: 2026-02-03
tags: ["gis", "self-service", "data-platforms", "workflows", "metadata", "cloud-native"]
permalink: "/the-lie-of-self-service-gis/"
---

Every modern GIS platform claims to support *self-service*.

Self-service analytics.  
Self-service data access.  
Self-service publishing.

What they usually mean is:

> “You are now responsible for everything we didn’t productize.”

## What Self-Service Is Supposed to Mean

In theory, self-service GIS promises:
- Less friction
- Faster insight
- Fewer gatekeepers
- More autonomy for users

This idea didn’t originate in GIS. It came from analytics and platform engineering, where teams tried to remove centralized bottlenecks by pushing capability closer to domain users. But even there, self-service only works when it’s paired with **clear ownership and explicit data contracts**.

Zhamak Dehghani (who kicked off the modern “data mesh” conversation) is explicit about that responsibility model in her revisit of the original thesis: [Data mesh: the beginning, revisited](https://www.nextdata.com/our-pov/data-mesh-the-beginning-revisited).

GIS adopted the *language* of self-service without adopting the *responsibility model* that makes it viable.

## The Silent Role Nobody Talks About

Every “self-service” GIS platform quietly depends on a role that isn’t on the org chart:

The person who knows:
- Which dataset is *actually* current
- Which field can be trusted
- Which job runs nightly (except when it doesn’t)
- Which dashboard is lying — and why

They’re not a developer.  
They’re not an analyst.  
They’re not an admin.

They’re a **human index**.

And no platform scales by relying on human indexes.

## Complexity Didn’t Go Away — It Just Went Dark

Older GIS systems made complexity visible:
- Explicit ETL
- Named pipelines
- Documented schemas
- Known failure points

Modern platforms hide that complexity behind:
- Friendly UIs
- Auto-generated joins
- “Smart” defaults
- Sync buttons with no lineage

This mirrors a well-understood failure mode in distributed systems. Google’s SRE book is blunt about what monitoring *is* and *isn’t* in a distributed environment: [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/).

Invisible complexity doesn’t reduce work.  
It just postpones understanding until the cost is higher.

## Why This Breaks at Scale

Self-service GIS fails when:
- Metadata is optional
- Lineage is implicit
- Failures are silent
- Ownership is unclear

The geospatial community already knows how to do better. Standards like [STAC](https://stacspec.org/) work precisely because they treat metadata as **operational infrastructure**, not documentation — making intent, structure, and expectations explicit and machine-readable. :contentReference[oaicite:2]{index=2}

Most “self-service” platforms still treat metadata as a courtesy, not a contract.

## What Real Self-Service Requires

Real self-service GIS is boring — and that’s why it works:
- Mandatory metadata
- Observable workflows
- Explicit failure states
- Clear ownership boundaries
- Fewer “magic” defaults, more visible decisions

This is what separates demo-friendly platforms from production systems.

## The Uncomfortable Truth

Most platforms don’t want true self-service.

They want:
- Lower support costs
- Faster demos
- Fewer integration questions
- Users who blame themselves when things break

That’s not empowerment.
That’s abdication.

## A Better Question

Instead of asking:
> “Can users do this themselves?”

We should ask:
> “Can they understand what the system is doing *without asking a human*?”

Until the answer is yes, self-service is just a nicer name for unpaid labor.

---

Self-service isn’t a feature.

It’s a promise — and most GIS platforms haven’t earned the right to make it.
