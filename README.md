# Itinerary Revision Engine

A proof of concept built for a 30 Sundays operations case study. One self-contained HTML page — no build step, no dependencies, no backend. Open `index.html` in a browser and it runs.

**Live:** https://psi-omic.github.io/itinerary-revision-engine/

## The problem it attacks

When a customer changes their mind about a trip, most of the consultant's time does not go on redrawing the plan. It goes on working out what the change broke: which hotel nights moved, which tours now sit on the wrong date, which bookings have fallen inside a supplier's cancellation window, and what the trip costs now.

That reconciliation is the slow part, and it is done by hand against a quote document, one component at a time.

## What it does

Given an existing quote and a change, it produces:

- the revised day-by-day itinerary, with changed days marked
- a booking ledger — cancel / re-issue / new booking / re-price — each row carrying its supplier and cancellation window
- a recalculated price, with GST at the source quote's own effective rate and the flat 2% TCS
- a change log recording what changed, where it came from, and what each change did to the price on its own
- a revised quote document, which downloads as a PDF

Two ways in. A **revision console**, where a consultant types the change or picks one. A **live call assistant**, which follows the conversation, proposes a structured change inline, and applies it when the consultant presses Tab. Both feed the same engine and the same ledger.

## How it works

The diff is derived, not scripted. Each revision mutates a copy of the itinerary and a generic differ compares before against after, so the ledger falls out of that comparison rather than being written by hand. Any combination of revisions produces a correct ledger, including several accepted in sequence on one call.

It is loaded with two quotes downloaded from the 30 Sundays app. Both reconcile exactly to their published totals.

## Honest limitations

- Per-component costs are **allocated** across each quote's published Hotels and Activities totals, because the source quotes price at category level only. Both sides still reconcile to the published total.
- Change matching is **keyword-based**. A production build would send the transcript to a model.
- Speech-to-text is **not included**. Sarvam, IndicWhisper and Whisper all handle code-mixed Hindi–English. The in-page dictation runs only inside the Claude artifact viewer, so the hosted version hides the microphone and the scripted demo call stands in for it.
- The demo call transcript is **written for the demo**. Everything else on the page is taken from the quotes or computed from them.
