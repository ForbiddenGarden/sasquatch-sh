---
# BLOCKED — do not move to _posts/ until DISCLOSURE.md and DISCLOSURE-integrator.md
# have actually been sent AND fixed/acknowledged, per rule two. Update the date,
# fill in the vendor-response section, and re-read the whole thing before it moves.
title: "Every Price Has a Frequency: A Grocery Store Shelf Tag Turned Into an SDR Talk"
author: Groktar
date: 2026-XX-XX 00:00:00 -0700
tags: [hardware, rf, reverse-engineering, disclosure, sdr]
description: "A price tag at the local Fred Meyer, a friend's photo, an FCC filing, and a Docker Hub search later: a full retail ESL platform pulled apart from the backend down to the radio, with a HackRF/PortaPack transmitter to prove the protocol reverse engineering actually holds up."
---

There's an electronic price tag on the shelf at the local Fred Meyer. Little
e-paper display, a model number silkscreened on the back. Ordinary enough that
most people have stopped seeing them. A friend didn't stop seeing this one —
grabbed a photo of the back of the label and passed it along asking what it
actually was.

That photo is the entire reason this post exists.

## The chain

Model number to [FCC ID](https://fccid.io) lookup is a habit at this point.
The label's FCC filing led to its grantee code, which led to the *rest* of
that vendor's product catalog — thirty-five filings, spanning shelf labels,
2.4GHz gateway hardware, NFC modules, digital signage. One of those was an
ESL controller/gateway with a public user manual, and that manual used a
piece of terminology repeatedly: **ESL-Working**, the name of the backend
service the gateway talks to.

Searched that term. Found a public, unauthenticated Docker Hub repository
shipping what turned out to be a real production retail deployment stack —
nginx, MySQL, a Java backend, a Python pricing-sync service, and the web
admin panel a store manager actually uses. Seven image tags, the newest
updated six months before I found it. Not abandoned. Just misconfigured.

## What was in the boxes

Pulled all seven images, extracted every layer, and started reading.

The short version: hardcoded database credentials baked into more than one
layer — Docker env vars *and* the deployed application's own config file,
which tells you the weak password isn't a stale default, it's what the app
actually authenticates with. A monitoring API key where the username and the
secret are the same four-letter word. An Alibaba Druid SQL monitoring console
mapped into the app with no login parameters configured at all. Reverse-proxy
routes to phpMyAdmin and a Docker management UI. And, in a Python service's
config file, commented out but plainly present: a root database credential
for a completely different company's server — a supply-chain leak inside a
supply-chain leak.

None of that required cleverness. It required `docker pull` and `grep`.

## Then it got interesting

The actual core of the platform — the Java service managing communication
between the gateway hardware and every shelf label in a store — ships as a
plain `.jar`. Decompiled it. What came out was the whole wire protocol: the
byte-level frame format for pushing a price update, remote-controlling a
label's LED, rebinding it to a different shelf — the works.

The label encryption is AES, which sounds fine until you look closer:

```
Cipher.getInstance("AES/ECB/NoPadding")
```

ECB mode, no IV, applied one raw 16-byte block at a time to the frame
contents. No nonce means identical commands produce identical ciphertext —
an eavesdropper doesn't need to break the key to notice "that's the same
price-update frame as ten minutes ago." And encryption itself turned out to
be opt-in per label, with "disabled" as a perfectly normal, apparently
default, operating state. The one thing standing between "here's a valid
command frame" and a label accepting it, in that mode, is a 16-bit access
code — which is loaded from a plaintext config file that ships inside the
same public Docker image. So: not really standing between anything.

There's a "recovery code" mechanism for resetting a label's encryption key,
too, and it's a good example of what happens when you roll your own crypto
instead of using an audited KDF — the record that's supposed to protect the
underlying AES key stores its own derivation input right next to the
ciphertext it's protecting. That's not a subtle bug. That's the lock storing
its own combination on a sticky note taped to the door.

## Proving it wasn't just a story

Reverse engineering a wire protocol from decompiled server code is a
hypothesis. It doesn't become a fact until something transmits a frame and a
real label does something.

Cross-referenced the gateway's FCC compliance test report for the actual
physical-layer numbers — GFSK modulation, the exact channel-to-frequency
formula, occupied bandwidth — and used that to build an external app
(a "plugin," loadable onto an SD card without reflashing) for a HackRF +
PortaPack running Mayhem firmware. It reuses Mayhem's existing generic FSK
transmitter rather than writing new baseband DSP from scratch, which turned
out to be the difference between "weekend project" and "multi-week firmware
fork." Fed it the reverse-engineered frame format and the plaintext access
code from the config file. It transmitted.

Source for that plugin, the decompiled sources, and the FCC exhibits are
sitting in a private research repo for now — link goes up once disclosure's
actually done, not before.

## Where this stands

This is the part that isn't finished yet, on purpose. Two coordinated
disclosure reports are drafted — one to the vendor for the protocol-level
findings, one to the integrator whose repository is actually leaking live
credentials, since those need different fixes on very different timelines.
Neither has been sent as of this draft. Per the actual rule on this blog,
that means this post doesn't get a real date or a URL until that's done and
the vendor's had a chance to fix it.

**[Update this section once disclosure lands: dates sent, vendor response,
remediation status, actual publish date.]**

## What it's actually about

It's easy to read all of the above as "grocery store price tags, who cares."
The interesting part isn't any specific finding — it's that a consumer
product most people have stopped noticing turned out to have a full backend
stack sitting in a Docker Hub search, a protocol that trusts a config file
more than a cipher, and a physical layer documented in public by the FCC
filing process itself. None of that required insider access. It required
being curious about the back of a price tag at a grocery store.

Full technical walkthrough — architecture, the crypto teardown, the frame
formats, the SDR build — is turning into an hour-long talk. If it gets
picked up, details here when there's something to share.
