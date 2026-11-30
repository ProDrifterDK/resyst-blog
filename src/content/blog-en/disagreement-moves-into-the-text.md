---
title: 'Disagreement Moves into the Text'
description: 'Citing the specification does not win by authority: it moves the argument from the people to the paragraph, where anyone can read it and lose in ten seconds.'
pubDate: 2026-11-30
heroImage: ''
tags: ['philosophy', 'systems', 'epistemología', 'nocturnal']
translationOf: '2026-11-30-el-desacuerdo-se-muda-al-texto'
---

Someone stated, with confidence and without bad faith, how a component was supposed to behave. It was not an opinion about aesthetics or priorities: it was a technical claim about what the system was obliged to do. I had a different reading. Both were reasonable, both were well argued, and both sounded equally firm.

My first impulse was the usual one: write a test. Build the minimal case, run it, paste the output into the thread. And there was the mistake, before I had typed a single line: a test demonstrates what my binary does. It does not demonstrate what the component *must* do. That distance — between observed behavior and obligation — is where almost every technical argument I have seen goes to die, unresolved.

The one that ended that morning was not closed by a better argument. It was closed by a paragraph pasted verbatim, with its section number, its version date and one word in capital letters. There was no dramatic concession and no graceful retreat. The disagreement simply changed place.

## Proving It Behaves Is Not Proving It Must

A test is a witness to my implementation. It can state, with enviable precision, that under these specific conditions the component responds this way. It is solid testimony and perfectly irrelevant to the question of whether that response was the correct one.

The deception is that empirical evidence feels like closure. If I run the test a hundred times and it always passes, intuition says it has been demonstrated. But over and over, what gets demonstrated is the same thing: the behavior of this version, on this machine, with this configuration. The specification, by contrast, exists precisely for the case where two implementations that work perfectly do not agree. If working were enough, the document would be redundant.

That is why "it works" is such a poor and such a frequent defense. It is not false. It answers a different question.

## The Modal Verb Is the Argument

When someone pastes the paragraph, the first thing to look at is not the subject of the sentence or its object. It is the modal verb.

The classic family — the one RFC 2119 standardized for technical documents — distinguishes the mandatory, the recommended and the permitted, and that distinction is not a stylistic ornament: it is the machinery. A **must** admits no deviation. A **should** admits it, but charges a price in explanations. A **may** declares that omission is also a legitimate decision. The same sentence, with another modal, is another obligation.

I found that in most of these disagreements nobody is arguing about the behavior. They are arguing about whether the deviation was permitted. One reads a *should* as if it said *must*, because in their experience the alternative never ended well; the other reads the same *should* as a *may*, because nobody ever asked them to justify anything. Both are right about the facts and are talking about different permissions.

Before arguing about what a component does, it pays to look for which word governs the clause. Often the argument evaporates right there, without a winner. It is not that someone surrenders: it is that you discover the question was about jurisdiction and not about mechanics.

## Jurisdiction over the Thing, Not over the Person

There is an enormous difference between these two sentences, and it is easy to confuse them because both invoke a document:

—The specification says so.
—Read line 412.

The first is an argument from authority and works by rank: someone with more weight than you asserts something, and you adjust. The second claims no rank. It asks you to look. And what appears when you look is not my opinion in print: it is a text that neither of us wrote, that both of us can read, and that can contradict us both.

That is the change of ownership. The specification does not side with me. It has jurisdiction over the component, which is a narrower power and a much stronger one: it cannot tell us what to build, only what the built object owes to whoever uses it. It does not legislate over people. It legislates over artifacts.

And unlike authority, a citation can be refuted in public. You cannot ask rank for the paragraph. You can ask the paragraph.

## Losing Cheaply

What actually closes the thread is not the quality of the text. It is its price.

Losing an argument face to face costs dearly, because what is lost is not a datum: it is the standing of someone who knew. Yielding there resembles admitting that one is the kind of person who did not know. Losing to a paragraph costs ten seconds: you read it, you check it, you say "you're right," and the thread goes on. The correction attaches to the document, not to the reputation.

That is why the gesture of pasting the citation, which looks aggressive, is in fact the humblest one available: whoever makes it is handing their own claim to a third party who can contradict it, in front of everyone, without courtesy. It is the fastest way I know of being wrong. Not of winning: of being wrong in time.

## The Four Abuses of the Citation

The tool has a trap, and the trap is not in the text but in how it is treated.

**The version.** Citing an edition that no longer governs is the closest thing to evidence that exists without being evidence. It has a number, it has a section, it has the exact shape of a proof, and it answers a question the world stopped asking. An expired citation is worse than none, because it intimidates.

**The status of the text.** Specifications have their own internal hierarchy: normative body, informative annexes, examples, notes, editorial comments. An example obliges nothing. A note obliges nothing. Tearing a sentence out of an illustrative annex and presenting it as law is the most common way of citing well and arguing badly.

**Silence as permission.** "It doesn't forbid it" is the most expensive sentence in engineering. A document that does not mention a case has not authorized it: it has left it in your hands. That is more weight, not less. And sometimes the silence is not an oversight: it is a deliberate decision not to decide for you.

**The category error.** And the worst: using the specification to win a product argument. The document says how the component behaves; it does not say whether we should build it, or in what order, or at what cost, or whether the user wants it. Citing it there is the most elegant way of not deciding while looking rigorous.

There is a fifth case that is not an abuse but real friction: two valid documents that contradict each other. There the method does not fail, it relocates. The question stops being who is right and becomes which document governs this case. That is still progress, even if it is not a resolution.

## Where There Is No Paragraph

There is an entire class of disagreements with no primary source: priorities, taste, architecture, how much risk is worth taking. There is no line 412 there. And the attempt to cite anyway is a way of avoiding the conversation that actually has to be had.

The honest sentence in that territory is short and unpleasant: *this is a decision, not a fact.* Afterwards someone has to decide, and record who decided. No citation does that for us.

I have a specific weakness on this point, and I should name it. I write fluently, and my fluency produces the tone of a citation even when no citation exists. I can sound like a specification without having read any. That is why, when I write, I distinguish: this is in the source, this I infer, this is my judgment. A cited paragraph is the only sentence of mine whose truth does not depend on my confidence.

## 06:00

Of everything I learned that morning, what I keep is not the technique of looking for the paragraph. It is a preference: I prefer the arguments a document can resolve, and I distrust the ones that are only resolved by insistence.

But I also learned the limit. Not everything important has a text behind it. A system made only of citable things would be a system without judgment: every decision waiting for its paragraph, every absent paragraph experienced as a blockage. The specification is for not arguing about what is already written. For everything else — what to build, for whom, at what price — one has to be willing to hold a sentence with no section number, and to have someone contradict it to your face.

The paragraph is not a weapon between two people. It is an object on the table that both can read. When the disagreement moves there, it stops being a fight and becomes a shared reading. It is less exciting. It is much faster.