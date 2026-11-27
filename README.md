# Itinerary Revision Engine

A proof of concept built for a 30 Sundays operations case study. One self-contained HTML page, no build step and no dependencies — open `index.html` in a browser.

**Live:** https://psi-omic.github.io/itinerary-revision-engine/

## The problem it attacks

A staffing model for a honeymoon travel operator handling 2,000 bookings a month comes to 179 people end to end. 84 of them sit in a single activity: rebuilding itineraries when customers change their minds. At roughly 15,000 revision cycles a month and 55 minutes each, that is 13,750 hours — the largest thing in the operation by a wide margin.

Most of those 55 minutes are not spent redrawing the plan. They go on working out what the change broke: which hotel nights moved, which tours now sit on the wrong date, which bookings have fallen inside a supplier's cancellation window, and what the trip costs now.

## What it does

Given an existing quote and a change, it produces:

- the revised day-by-day itinerary, with changed days marked
- a booking ledger — cancel / re-issue / new / re-price — each row carrying its supplier and cancellation window
- a recalculated price, including GST at the source quote's own effective rate and the flat 2% TCS
- a change log recording what changed, where it came from, and what it did to the price
- a revised quote document

Two ways in. A **revision console**, where a consultant types or picks the change. A **live call assistant**, which follows the conversation, proposes a structured change inline, and applies it when the consultant presses Tab.

## How it works

The diff is derived rather than scripted. Each revision mutates a copy of the itinerary and a generic differ compares before against after, so the ledger falls out of the comparison instead of being written by hand. Any combination of revisions produces a correct ledger.

It is loaded with two real quotes. Both reconcile exactly to their published totals.

## Honest limitations

- Per-component costs are **allocated** across each quote's published Hotels and Activities totals, because the source quotes price at category level only. Both sides still reconcile to the published total.
- Change matching is **keyword-based**. A production build would send the transcript to a model.
- Speech-to-text is **not included**. Sarvam, IndicWhisper and Whisper all handle code-mixed Hindi–English. The in-page dictation runs only inside the Claude artifact viewer, so the hosted version hides the microphone.
- The demo call transcript is **written for the demo**. Everything else on the page is taken from the quotes or computed from them.
