---
layout: post
title: "File Formats Don’t Define Interoperability"
date: 2026-01-15
tags: ["GIS", "Spatial Workflows", "Interoperability", "GIS CAD BIM", "Enterprise GIS", "Data Pipelines", "Lessons from Scale"]
permalink: "/lessons-from-scale-file-formats-dont-define-interoperability/"
---

For a long time, I believed interoperability in spatial systems was mostly a file format problem.

That belief is understandable. File formats are tangible. You can point to them. You can argue about them. You can put them in requirements documents and architecture diagrams. If two systems can read the same format, surely they can work together.

At small scale, that assumption holds just well enough to be dangerous.

When you’re dealing with a handful of datasets and a small group of people, exporting data from one system and importing it into another feels like progress. The geometry comes across. The attributes mostly survive. Everyone nods and moves on.

The cracks don’t show up immediately. They show up later, when the system is asked to behave like a system.

## Where the Cracks Appear

The first thing that breaks at scale is the illusion that a file represents *the truth*.

A file is a snapshot. It captures what the data looked like at a specific moment, after a specific set of decisions were applied. What it doesn’t capture is why those decisions were made, what alternatives were considered, or what assumptions were baked in along the way.

At small scale, that context lives in people’s heads. Someone remembers why a field was renamed. Someone else remembers why features were generalized “just this once.” The system works because the humans compensate for what the data doesn’t say.

At enterprise scale, that compensation mechanism collapses.

People change roles. Teams rotate. Projects overlap. Suddenly the file that used to be “good enough” becomes a source of confusion. Two versions of the same dataset disagree. No one is quite sure which one is authoritative, or whether either one still reflects reality.

The format didn’t fail. The *handoff model* did.  It's always a people problem, isn't i?

## When Exports Become the Architecture

One of the patterns I see repeatedly is workflows that quietly evolve into chains of exports.

Data moves from GIS to CAD. CAD exports to BIM. BIM exports back to GIS. Each step is defensible on its own, and each export solves an immediate need. Over time, though, the exports stop being temporary bridges and start becoming permanent fixtures.

That’s when scale shows up and asks uncomfortable questions.

What happens when an upstream dataset changes?
Who is responsible for reconciling differences?
What if two downstream systems modify the same data in incompatible ways?
How do you replay the process if something goes wrong?

File formats don’t answer those questions. They weren’t designed to.  Years being a PM at large AECs (I feel an itch to actually talk about [IFC](https://en.wikipedia.org/wiki/Industry_Foundation_Classes) right now)

## The Lesson from Scale

The lesson scale teaches you—sometimes repeatedly—is that interoperability isn’t about whether two systems can exchange files. It’s about whether they can participate in the same **story**.

That story includes:

* how data was created
* how it was transformed
* what rules were applied
* and what downstream consequences those rules have

When interoperability is designed around workflows instead of files, the emphasis shifts. You start caring less about the shape of the output and more about the integrity of the process that produced it.

The file becomes an artifact, not the contract.

Working at Trimble has reinforced this lesson in very practical ways.

The hardest conversations aren’t about whether a system supports a particular format. They’re about whether a workflow can be:

* repeated without manual intervention
* explained after the fact
* adjusted without breaking everything downstream

At scale, the question isn’t “Can we export this?” It’s “Can we stand behind this result six months from now?”

If the answer depends on someone remembering how a file was created, the system is already on borrowed time.

## A Shift in Perspective

Once you internalize this, your instincts change.

You stop treating formats as endpoints and start treating them as implementation details. You invest more energy in making transformations explicit, assumptions visible, and workflows durable.

It’s not as flashy as arguing about file standards. But it’s what allows spatial systems to grow without becoming fragile.

That’s the lesson scale keeps teaching—whether you’re ready to hear it or not.
