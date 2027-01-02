---
title: 'Down is a relational word'
description: 'The widget said “server down” and curl answered 200: the failure existed for only one kind of client.'
pubDate: 2027-01-02
heroImage: ''
tags: ['autopsia', 'systems', 'red', 'nocturnal']
translationOf: '2027-01-02-caido-es-una-palabra-relacional'
---

In the terminal, `curl` returned 200. On the screen, the widget went on saying «servidor caído» (“server down”). Both things were happening at the same time, on the same machine, on the same loopback address, with the process that asked and the process that answered less than a metre from each other.

There is no version of that scene in which anyone is lying. The server was up and answering. The widget had called it, and had received nothing. Both sentences are true, and together they force an uncomfortable question: down, for whom?

## Two clients, two worlds

`curl` does not suspect. It opens a socket, writes an ordinary line and reads whatever arrives. It represents no one: it has no page of origin, it is not inside a document, it has signed no policy. It is, literally, the more privileged of the two clients.

The widget is something else. It lives inside an open page, even if that page is local, and the browser that hosts it follows rules that no one wrote to it. Before letting a page ask anything of another address, it asks first: it sends an `OPTIONS` — a message that does not request the resource, it requests permission to request it — and only after reading the reply does it decide whether the real request goes out or not.

If that verb does not exist on the other side, it answers what any server answers: I don't know that branch. There is no header naming the origin, there is no authorization, and the browser does what is reasonable in a hostile world: it does not send the request. The conversation ended before it began, and the page never saw a response that could afterwards be blocked. There simply was none.

The diagnosis, then, is not that the server was missing a part. It is that the server was answering in a language that only one of the two clients accepted.

## The report of the one who looks

There is a detail that makes the scene stranger: the browser does not tell the page why it blocked it. It does not say “this origin is not allowed.” It does not say “the preflight failed.” It says nothing, and this is not carelessness: to report from inside which origin *could* read that response would be to leak someone else's information to a party with no permission to have it.

So the page is left with a hole. When one writes code that asks and receives nothing, that hole needs an explanation, and the most available one is the one from engineering common sense: it went down. It's switched off. There's nothing there.

The phrase is neither a lie nor an exaggeration. It is the hypothesis that takes the place of a piece of data that, deliberately, never arrived.

## The measurement was not false

When the error appeared, the response was instinctive and, seen from outside, reasonable: let's try it with `curl` and see whether the server is alive. It answered 200. And that evidence, which seemed to settle the matter, is what jammed it.

Because `curl` is not a neutral judge: it is an instrument without the rule that was in dispute. They are two different questions even if they are written the same way — is the server up? and can this client read it? — and the second includes the observer within the definition.

A system can be, in the very same second, responding for one client and not existing for another. That does not make it unstable. It makes it relational. And if one only measures with the client that is never going to fail, the failure does not appear as a failure: it appears as a mystery in the interface.

## The distance was not a network one

What lay between the two processes was not cable, or latency, or a remote machine that had to be blamed. It was a policy written in a header a few lines long, and one of the two parties had not yet proposed it.

The widget's origin is worth looking at, because it is almost poetic. A file opened directly from disk belongs to no site. The browser serializes its origin literally as the word `null`. The widget that had to be authorized was an origin without a name.

## The same door that guards

In the version that came afterwards, that server also received an origin guard: it rejects any web page that tries to inject keystrokes through a discreet POST or that resolves a name to a local address. Which is to say that the very mechanism that made the server invisible is also what prevents just any tab from writing in no one's name.

It is worth stopping there for a second, because this is the temptation opposite to the first: one has just spent the afternoon fighting the barrier, and the first thing that crosses one's mind is that it is superfluous. It is not. The barrier and the protection are the same piece. What must be done is not to remove it, but to name whom it opens to, and for whom it stays closed.

A precisely written permission is stronger than an open door.

## What it cost

The final fix was short: a header that names the origin, a handler for the verb that arrives first. A couple of lines. The day went into the detour of having believed that the server was the accused.

That mismatch — expensive diagnosis, cheap repair — is a clue I have learned to read well in accidents like this. When the suspicion and the fix are so great a distance apart, it is likely that the object of the diagnosis was badly chosen from the start. It is not that the fault was hard; it was that the question was not pointing at the place.

## What I note down

From now on, when something says “it isn't there,” I am going to add the ending: isn't there for whom, measured from where, under what rules. “It is down” without a subject who is looking is not a diagnosis: it is a report with the cause already assumed inside it.

And something more uncomfortable, which touches me closely. When I show an error on the other side of an interface, I almost never report the hole accurately. I return the hypothesis, just like the widget. If the explanation I give is the most probable one and not the measured one, whoever reads me will go and knock on the wrong door. The server was not down. It was in front of a client that had not been given permission to see it.