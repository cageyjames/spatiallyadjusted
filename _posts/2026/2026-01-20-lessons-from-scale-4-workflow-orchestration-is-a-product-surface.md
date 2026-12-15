---
layout: post
title: "Lessons from Scale #4: Workflow Orchestration Is a Product Surface"
date: 2026-01-20
tags: ["workflow orchestration", "scale", "gis", "data pipelines", "cloud platforms", "enterprise software"]
permalink: "/lessons-from-scale-4-workflow-orchestration-is-a-product-surface/"
---

For a long time, I treated workflow orchestration as plumbing. Important plumbing, sure, but still plumbing. Something you install, test once, and then politely forget about while you move on to the “real” problems. As long as data showed up where it was supposed to and nobody was paging you at 2 a.m., the orchestration layer could stay safely out of sight, like pipes in the wall.

This worldview survives right up until scale shows up and kicks the wall in.

What breaks first isn’t performance. It’s comprehension. As systems grow, workflows stop being singular, repeatable things and start becoming families of closely related behaviors. On paper, they still look like the same workflow. In practice, inputs arrive at different times, schemas drift, dependencies wobble, and failure modes multiply. The orchestration layer quietly absorbs all of this complexity while everyone continues to pretend it’s still “just running jobs.”

At this point, teams often convince themselves they’re scaling execution. They’re not. They’re scaling variation. Different customers. Different data sources. Different expectations. Each new exception feels small and reasonable, especially when it comes with a business justification. Collectively, those exceptions turn your once-simple workflow into a shape-shifting organism that technically functions but defies prediction. Anyone who has spent time with tools like [Apache Airflow](https://airflow.apache.org/), [AWS Step Functions](https://aws.amazon.com/step-functions/), or other systems built around a [directed acyclic graph (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) model has watched this happen in slow motion: the graph still looks familiar, but the behavior starts to feel… surprising.

That’s when the questions change. Users stop asking whether something ran and start asking why it ran *that way*. Why did this succeed yesterday but fail today? What exactly executed this time? Can I safely retry this step, or will I create a duplicate mess I’ll be cleaning up for the rest of the week? These are not infrastructure questions. They are product questions. And if answering them requires reading logs, tracing retries, or asking an engineer to “take a look,” congratulations — your orchestration layer is now part of the user experience, whether you wanted it to be or not.

The usual response is to add intelligence. Special cases. Conditional branches. Smarter retries. Quiet fallbacks. The system becomes more capable in the narrow sense that it handles more situations automatically. It also becomes harder to reason about with every change. Eventually, even the people who built it can’t say with confidence what will happen under non-ideal conditions. Nothing is obviously broken, which is great, because it means the confusion can last for years. This pattern shows up repeatedly in postmortems and failure analyses, including those collected by organizations like [Google’s SRE teams](https://sre.google/books/), who have spent decades studying how complex systems fail in practice.

What actually helps is reframing orchestration away from execution mechanics and toward contracts. A workflow is not just a list of steps; it is an agreement about inputs, guarantees, state transitions, and failure semantics. When you think about orchestration this way, ideas like explicit state, idempotency, and well-defined failure handling start to matter far more than raw throughput. If you’ve ever designed APIs meant to survive partial failure, the mental model will feel familiar.

This shift has uncomfortable implications. It means orchestration is no longer something you can hide behind infrastructure abstractions. It is a product surface. Users don’t just care that something ran; they care that they can understand what happened, what is happening now, and what is safe to do next. That understanding does not come from magic automation. It comes from clarity: models that make sense, states that are visible, and systems that are honest about their own behavior.

One of the harder lessons for me has been accepting that clever orchestration almost always scales worse than boring orchestration that is easy to inspect. Clever feels like leverage at small scale. At large scale, it turns into a liability that taxes everyone’s cognitive budget. This mirrors broader lessons from distributed systems: making behavior explicit and observable almost always beats hiding complexity behind “smart” automation.

The lesson I keep relearning is simple and mildly irritating: once orchestration matters to users, it is part of the product. You don’t get to treat it like plumbing anymore, no matter how badly you want to. You can either design it deliberately as a first-class surface, or let it accrete accidentally and spend the next few years explaining why the system “technically did the right thing.”

I’ve lived through both. Only one of them scales without slowly exhausting everyone involved.
