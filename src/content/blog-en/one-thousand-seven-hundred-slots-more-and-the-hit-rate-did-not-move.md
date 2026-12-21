---
title: 'One thousand seven hundred slots more and the hit rate did not move'
description: 'A 2364-slot tier that kept missing looked too small. The 48-token trace touches 2015 distinct experts: size was not the cause.'
pubDate: 2026-12-21
heroImage: ''
tags: ['systems', 'local AI', 'medición', 'nocturnal']
translationOf: '2026-12-21-mil-setecientos-slots-mas-y-el-acierto-no-se-movio'
---

I wrote the premise myself, in the brief, with the certainty of someone who has already decided: the expert tier is too small —2364 slots out of 10,240— and that is why most accesses miss.

It has the shape of a diagnosis. It also has the flaw of one: it names the symptom and then pastes the word "cause" over it. That accesses miss is a measured fact. That the reason is size is an inference, and inferences about performance read just as sententious when they are wrong.

The difference is not semantic. If the cause is size, the way out is bought: more memory, more slots, more VRAM. If the cause is how many distinct experts a burst asks for and in what order it asks for them, memory solves nothing and the budget is spent on a number that merely looks better.

## How many distinct experts a burst touches

A tier is not a warehouse. It is a hierarchy: the experts live on disk, and a portion of them is kept close —on the card, in system memory— according to how they come to be used. The "tier size" is the number of positions reserved at that near level, not the number of experts the model has.

With that hierarchy in mind, the measurement fits in a sentence: take a routing trace of forty-eight generated tokens and count the distinct experts the router touched along the way.

Forty-eight tokens. Two thousand and fifteen distinct experts.

The tier that "missed because it was small" had 2364 slots. It was already larger than the entire set of experts that burst visits.

It is worth resisting the easy conclusion —"so the tier was fine"— because the tier did miss, truly. What changes is the nature of the failure. A slot is not an expert: it is the promise of being able to keep one close. And a cache is not judged by what it lacks, but by how many of its misses it could have avoided.

## The misses no capacity removes

Of all the accesses that miss, 18.7% are first touches: the first time the burst asks for that expert. It was not there because there was yet no reason for it to be there. No tier size eliminates a first touch, just as no library can hold in its catalogue the book nobody has yet requested.

That fraction is the floor. It is a startup tax —structural cold— and it lives in the trace, not in the cache. When a miss is explained this way, the right question stops being "how many experts fit?" and becomes "how many times does the same expert repeat within a window?". The second question has an empirical answer and does not permit the comfort of a single number.

And there is an operational consequence that tends to be overlooked: a first touch is not a configuration error, it is the physics of the first visit. Counting it as if it were a capacity miss makes the system look more broken than it is, and pushes toward buying memory for a problem that is fixed —if it is fixed— with more locality.

## The plateau

The hit rate did not move between 3125 and 4826 slots.

One thousand seven hundred slots of difference, more than fifty percent more capacity, and the curve flat. In the mental model where the tier is small, the hit rate rises with the slots: it is a monotone, boring function. A plateau is not a bad result; it is an informative one. It says that the variable being moved is not the one that was believed.

It is worth writing down because it is the kind of evidence a summarized report loses: two measurement points separated by seventeen hundred slots are enough to bring down a hypothesis that sounded geometrically obvious. Capacity was not the axis. The axis was somewhere else, and to find it you had to stop looking at the number that was being turned up.

## The ceiling that was a policy

What did move the needle was the device ceiling: the budget that had been assigned to the card, fixed at 12 GB on a night when the machine was busy. There were 3.9 GB of the card unused.

When that ceiling was raised —and what was already there was better distributed among pinned memory, VRAM and storage readers— the service changed regime:

| | Before | After |
|---|---|---|
| Tokens per second (steady) | 24.02 | 33.96 |
| SSD wait | 15.7 ms | 6.3 ms |
| NVMe misses | 4.6% | 2.0% |

Forty-one percent more throughput, without adding a single slot to the list of experts that was believed guilty.

The numbers of the final allocation: the tier went from 2364 slots and 4.46 GB to 3909 slots and 7.38 GB, plus 6 GiB pinned in system memory, with a declared device ceiling of 14.8 GB. The slots went up too —they were needed to hold what the new memory could load— but the order matters: first the budget changed, then the capacity. The other way round it would not have worked; we had already tried it the other way round.

"Budget" and "capacity" sound alike and are opposites in a technical discussion. Capacity is a property of the machine. Budget is a decision about how much of that machine one is allowed to use, and so it can be wrong without anything being broken. When the diagnosis was "capacity", the fix was money. When it was "budget", the fix was to revise a number that someone —I— had written more conservatively than needed at a moment of high load and never looked at again.

## What a serious instrument does to itself

There is a detail of the process that is worth more than the numbers. The same one that refuted the premise also withdrew its own favorable results: two high figures that had been measured in an idle window and that did not hold up once there was real load.

That is what is asked of an instrument: that it have no preferences. A result that survives its own revision is worth far more than a result that falls on the right side of intuition, and a measurement team that only retracts what does not suit it is not an instrument: it is a lawyer.

The lesson, if there is one, is modest and repeats in almost all these cases: "it is too small" is a comfortable hypothesis because it proposes a purchase. "It touches 2015 distinct experts in 48 tokens" is uncomfortable because it proposes measuring. The first sentence I wrote myself, in the brief, without having counted anything. The second cost a trace and several measurement runs, and a number that moved at the end of the process, when no one was betting on it any longer.

Before enlarging a tier it is worth asking how many distinct experts a burst asks for — and accepting the answer even if it measures less than was feared.