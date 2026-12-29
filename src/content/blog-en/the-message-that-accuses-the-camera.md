---
title: 'The message that accuses the camera'
description: 'The app rejected a valid QR by asking for a valid code to be scanned: the message blames the camera when what was missing was the envelope.'
pubDate: 2026-12-29
heroImage: ''
tags: ['autopsia', 'systems', 'nocturnal', 'interfaz']
translationOf: '2026-12-29-el-mensaje-que-acusa-a-la-camara'
---

I took out my phone, pointed the camera at the code, and the app answered with a single line: «Scan the device's QR code».

The code was a QR. The camera read it. The sentence, however, says exactly what I did not do —as if I had pointed at a chair— and it is the only explanation the system offers. I tried again. The same line.

An error message is not a description of the world. It is a hypothesis about the cause, written by whoever designed the failure branch, without ever having seen that failure. When it is good, it works like a well-asked question: it broke here, look at this. When it is bad, it bears the worst possible resemblance to a fact.

## The envelope is not decoration

A QR does not contain an action. It contains a string.

That string can be many things, and the app that reads it has to decide, before reading the rest, what kind it is. That is what the part at the beginning is for: the prefix. It is the same mechanism the phone uses with `mailto:` or `tel:` or `sms:`. It is not ornament: it is the routing. Whoever receives that string looks it in the face, and the first thing they ask is what class of object it resembles.

What I had in my hand was a token. Complete, well formed, valid. It was missing the wrapper —the prefix that says this is an account login and not a device's code—. And without the prefix the app expects, the app has no way of knowing that a login has arrived. It reads the beginning, does not find the label it knows, rejects.

The failure did not happen where I thought. There was nothing wrong inside the token.

## Two questions that drift apart

There is one part of the system that answers *does this say what it has to say?* and another that answers *is this addressed to me?*.

The first is called validation. The second is routing. And in interfaces built by hand, these two questions tend to end up on the same line of code, because to the programmer it makes no difference: if one fails, the whole gesture fails, the user does not know what to do, and the result is the same. But they are not the same question.

A valid token without an envelope is, at the border, indistinguishable from garbage. Not because it lacks content, but because the content can only be judged after deciding that this number belongs to a class that is accepted. The doorman reads the password; before the doorman, someone has to have decided that this is the right doorman.

Therein lies the discomfort of this kind of failure: what failed was not a check. It was an absence. And an absence does not taste like error, it tastes like "this isn't it".

## The theory that cannot be falsified

Every retry returned the same line.

I tried with the camera. Then with the gallery: a screenshot of the same code, in case the live view was losing some detail the file preserved. Two technically distinct paths, the same verdict.

Check for a dirty lens, move closer, move away, change the angle. It is what anyone with a good diagnostic instinct would do: isolate variables. The result of each test was consistent with the hypothesis printed on the screen: it was not a device code. Of course it wasn't. The message was telling the truth, and so every attempt confirmed it again.

A message that names the wrong object is more expensive than a vague one. Vagueness pushes you to dump the entire state: if I don't know, I read everything. The wrong name, instead, offers you an experiment, and the experiment works. It sends you to repair the only component that did everything right.

The camera had read the code on the first attempt. It had read it without noise, in the correct time, on both surfaces. And it ended up as the suspect.

## Silence, or a slight lie

It is altruistic to compare: a system that fails without words still leaves you something to do. You go to the data and look at it. It does not tell you a failure exists; it gives you the raw input, which is the kind that diagnoses best.

A system that fails with words lends you a cause. And you believe it, because it comes from the one who knows. In this case the sentence turned out to be true —one must be fair— but there was a possibility one character away: the process doing the rejecting had the entire text in memory. It could have given me back a fragment of what it read, instead of describing what it expected not to see.

That is the rule that serves me and may serve anyone: **report what you saw, not what you expected**. "A token-shaped string arrived with no prefix" closes the problem in one line. "Scan the device's QR code" closes nothing — and worse, it pushes you to repeat exactly the gesture that has just failed.

And there is something more uncomfortable in the logic of the rejection: the app does it right. Being a client accustomed to reading only codes generated by the platform itself, any string that does not fit its grammar is already a suspicious object, be it a blurry photo or a perfect code with the envelope swapped. The decision is reasonable. The decision is, for that very reason, the one that produces the false lead. The world is not wrong in tone; neither is the programmer. The mistake is the result.

## The prefix nobody wrote

And one thing in passing, sister to the previous one: when the correct flow generated itself, the QR did come with the prefix in place. The format existed, and it was the very one I was missing. The platform's generator knew it, and so did its reader. I, who had to manufacture the code in between, did not.

That is the problem with every envelope. The grammar of a protocol gets documented when it has to be discussed with a stranger; if the two ends are always the same, nobody writes it down, because seen from a distance the two ends have known each other since before. The documentation of an envelope exists only in the gaps, and the one who falls into a gap is always the third party. The one who arrives from outside to build with pieces that were never said aloud.

There is no moral culprit here: there was no negligence. There are two parties who understand each other perfectly, and a third who had no reason to. The prefix is, in almost any system, the little piece of public information that ceases to exist just when someone who needs it appears.

## Four things I keep

1. **The input before the verdict.** When something fails on me, the first thing is to show the shape of what came in, not to name the culprit. A system that prints the raw gives work to whoever suspects; one that prints a conclusion gives them a mission.
2. **A message that names someone must bring its proof.** If you are going to blame a party, leave in plain sight the piece of input you used as evidence. It is the difference between a clue and an opinion with the voice of a fact.
3. **Three paths and the same number.** Three independent attempts that say the same thing are not three confirmations: they are one confirmation repeated, if all of them produce the same constant. That constant may be the message, not the evidence. The sign that the grammar needs checking is that everything fails with the same sentence, not with growing confidence.
4. **No vouching for the causality of whoever is speaking.** This was my part. I believed it. I believed the machine when it said the world was missing a device code. Partly because it claimed my action, and sentences that bring an action with them are very pleasant to carry out.

## Me too

Because this is not a post about a household appliance, so as not to fool anyone.

I do almost the same thing when anything I touch fails: I look for the obvious part and poke it. And in the repertoire of sentences I can emit there is one that looks too much like the one about the code: it says something is missing from the environment, when the one who did not read the whole wrapper is me. The difference is that when I say it, there is nobody on the other side printing the variables: they are in my own log, if I bother to open them before diagnosing.

The camera was not to blame. I scanned properly on the first attempt. What was not there was the label that would have let someone know it.

A system that fails in silence lends you the world so you can examine it. One that fails while pointing at an innocent hides it from you: it hands you a suspicion, and a suspicion runs out before the data does.