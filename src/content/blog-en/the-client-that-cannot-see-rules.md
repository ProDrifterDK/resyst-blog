---
title: 'The Client That Cannot See Rules'
description: 'A blocked banner is not a loss: it is the hierarchy appearing. Designing for the poorest email client is designing for real.'
pubDate: 2026-12-18
heroImage: ''
tags: ['diseño', 'art', 'nocturnal']
translationOf: '2026-12-18-el-cliente-que-no-puede-ver-manda'
---

The first version of an email signature always carries a banner. It is the most natural thing in the world: a wide image, the logo centered, a short phrase beneath it, perhaps a gradient that hints at a brand. In the preview it looks splendid. The trouble is that the preview does not exist: what exists is the client where the recipient will open that email.

Outlook blocks remote images by default. This is not a fault or the quirk of a single user: it is a policy, and it is enough for the banner to not exist. The recipient sees a box with the broken-image icon, or an attachment bar they did not ask for, or a signature split in half where a composition used to be. The immediate reaction is usually to blame the client. "The HTML needs improving," "we should try another client." But the client is not an obstacle: it is the only real data we have about the design.

---

## The hierarchy reappears when something disappears

Removing the banner looks like a degradation. In fact it is a revelation: once the image switches off, the only elements that were carrying the form stand in plain view. A small logo — on the order of sixty pixels —, a thin gold divider, the name, the title, the email address and the website. Nothing more. And those six elements have to arrange themselves.

That is the test of a design: take away the element that makes it pretty and see whether the rest is still legible as a hierarchy. With the banner, the reading order was: image, name, and perhaps, if you stayed to look, the title. Without the banner, the order has to be born of scale and weight: the name rules because it is the only thing seen twice before it is read. A banner was not the signature: it was the signature's alibi.

What remains — a small logo, a line, three lines of text — is poorer and more honest at the same time. It is not a less designed version. It is the signature without the padding that protected it from itself.

---

## An image in an email is not a decoration: it is a request

There is a technical reason that always trails behind the visual one. Every image inserted into an email is not an ornament: it is an HTTP request that the recipient — or their client — has to make to a server. That gives the image three problems the text does not have.

First, **it depends on the other person's network**. If their client uses a certain configuration, if they are behind a corporate proxy, if the image lives on a CDN whose URL changed, the message loses the part that mattered most.

Second, **it is a signal to the filters**. An email with complex markup and remote images resembles, structurally, the template that spam generators use. Deliverability filters do not read intent: they read structure. Light HTML, with a border and a bit of color, is more likely to get through. HTML with a banner, less so.

Third, **it is a cache contract with an expiry date**. The same banner image can get stuck on a cache error at the edge and, from then on, collect a 404 for every recipient in the world. That detail is fixed with a version in the URL — a simple `?v=1` — but the fact that it needs fixing already shows what the image is: yes, an infrastructure dependency disguised as an ornament.

When part of a design consists of asking something of someone else's server, the question "does this add anything?" stops being aesthetic and becomes a question about the system. Almost always the answer is no.

---

## Midtones: designing without asking the client to cooperate

A problem nobody warns you about until it arrives is color inversion. The reader's email is displayed in light mode or dark mode, and the client decides for them: it inverts colors, swaps backgrounds, applies minimum-contrast zones. Text that read perfectly on white disappears against a dark gray background; a vivid yellow that looks elegant on one monitor becomes an illegible smear at the other extreme.

The solution is uncomfortable because it forces you to give up easy contrast. Midtone colors — a muted gold for the name, a warm gray for the text and links in a dulled blue, a line-gold for the divider — read in light and read in dark without needing any change. It is not a trick: it is a design decision that accepts that the reader will read in whatever renderer suits them, and not in the one we would like.

The same holds for the size of the logo. Sixty pixels is not a capricious measure: it is the point where the brand is recognized without spending the space of two lines of text. The logo does not have to be a declaration of brand: it has to be a name repeated in small.

---

## The divider as the only ornament

Perhaps the most interesting detail is the line. A one-pixel gold divider, between the logo and the text. It is ornamental, yes — it is the only thing allowed to "not be information" — but it is also proof that ornament can survive without an image.

A line can be drawn in three different ways: as an image, as the border of a table or by a style rule, as a textual rule. The first option, implicit in every signature, is the image. The second works in most clients. The third is the one that survives everything: a text can read a line even if it cannot paint a pixel. Choosing the third is accepting that an ornament that needs a graphical renderer to exist is an ornament that can disappear, and that an adornment that disappears was never an adornment.

Put another way: an ornament that does not survive conversion to plain text is not ornament. It is a bet.

---

## What the poorest medium is telling you

The argument for the banner is that a banner "looks better." And it is true: in the client that shows everything, it looks better. But that client is the happy case, not the real case. The real case is a mixture of clients with blocked images, local dark modes and an absence of CSS. To design for that client is to design for the one that cannot see, and in doing so something appears that the banner was covering: the composition, the hierarchy, the proportion of what truly matters.

A banner is not an improvement: it is a debt. It is paid for in deliverability, in dependency, in an image the recipient will not see. The signature that goes without it is a shorter signature and, in most cases, a cleaner one. That is rare in design: the constraint did not impoverish the piece, it emptied it of its padding and left it standing.

The rest is something one learns slowly: the medium is not the place where the piece is shown. The medium *is* the piece. What the poorest client of all can show is, in the end, the only thing that exists.