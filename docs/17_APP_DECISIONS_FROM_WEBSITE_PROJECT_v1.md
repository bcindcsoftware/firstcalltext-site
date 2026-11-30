# 17 — App Decisions from the Website / A2P Project (v1)

**Date:** Nov 29, 2026
**Covers:** Decisions made Nov 28–29, 2026 in the "First Call Text - website" claude.ai project that the app must follow.
**Source of record:** `claude/15_TWILIO_A2P_CAMPAIGN_FIELDS_v5.md` (the exact text submitted to Twilio). If this file and v5 disagree, v5 wins.
**Why these are binding:** The app's texting behavior must match what was declared to Twilio/carriers. Changing any SMS behavior below may require editing and resubmitting the campaign. Check with Brad first.

---

## 1. Twilio setup (live IDs)

| Item | Value |
|---|---|
| Twilio account | "DSP Hire" account (First Call Text LLC is a secondary profile in it) |
| Brand | First Call Text LLC, Low-Volume Standard, APPROVED Nov 29, 2026. SID `BN087db60c843f4467ccda057c0b541dda` |
| Campaign | Low Volume Mixed. SUBMITTED Nov 29, 2026, PENDING_REVIEW. SID `CMeae7af254397e27a584d96fc71fa8bd9` |
| Messaging Service | "First Call Text", SID `MGbf4d49b126a274d636efe622486d88ec` |

- Never reuse the DSPHire or ICDriverHire Messaging Services.
- No phone number bought yet. That happens after campaign approval.

## 2. Number model

- **Each band gets its own dedicated phone number.** All band numbers go into the one "First Call Text" Messaging Service, under the one campaign.
- **Ceiling 1:** at 49 numbers, carriers require a number-pooling review (about 4 extra weeks).
- **Ceiling 2:** Low Volume Mixed is capped at about 2,000 segments/day on T-Mobile.
- Plan: upgrade to a Standard brand/campaign (or request number pooling) at roughly 40 bands.

## 3. Consent / opt-in rules (declared to carriers)

- **Musicians opt in themselves. A band leader cannot opt a musician in on their behalf.** The app must not let a band leader add a musician and start texting them.
- Two ways to opt in:
  1. **Web form** at `https://firstcalltext.com/join/`: optional, unchecked SMS checkbox directly above Submit.
  2. **Keyword:** musician texts **JOIN** to their band's number (flyer: `https://firstcalltext.com/join/join-flyer.png`). App replies with the opt-in confirmation (section 6).
- **Waitlist** form at `https://firstcalltext.com/` has its own optional checkbox for waitlist/launch texts only.
- Opt-in keywords: `JOIN, START, UNSTOP, YES` (Twilio defaults plus JOIN). Opt-out and HELP keywords: Twilio defaults.
- Mobile info is never shared with third parties or affiliates for marketing.

**Web form consent text (verbatim, live on /join/):**
```
I agree to receive gig and rehearsal booking text messages from First Call Text (First Call Text LLC) on behalf of my band leader at the mobile number provided. Message frequency varies. Msg & data rates may apply. Reply STOP to opt out, HELP for help. Consent is not a condition of any purchase.
```

## 4. Sending rules (declared to carriers)

- **Quiet hours:** send only **9am to 11pm in the band's local time zone.** The app needs a time zone per band.
- **Reminder nudges for unanswered offers: max 3, one per 24 hours.**
- Message types allowed: gig/rehearsal offers, rehearsal date polls, reminder nudges, booking confirmations, event reminders, waitlist/launch updates. Anything else = campaign change.
- Every outbound text starts with `First Call Text` and ends with `Reply STOP to opt out.` (except the echo-back and opt-out messages below).
- Plain characters only in templates (no curly quotes, em-dashes, emoji).
- Embedded links are allowed (declared). Phone numbers in message bodies were NOT declared.

## 5. Reply codes (LOCKED)

- **777 = accept. 222 = pass.**
  - Why: no shared digits, so one typo makes an invalid code, never the opposite answer. 7 and 2 aren't adjacent on keypads.
  - Never use YES as a reply code (it's a Twilio opt-in keyword).
- **Polls:** options labeled **A, B, C**. Players reply with every letter that works (e.g. `AC`) or `NONE`.
  - A poll answer means "available," not "booked." **The chair is locked only by 777 on a follow-up offer.**

**Poll reply parsing:**
- Case-insensitive: `ac`, `AC`, `Ac` are the same.
- Spaces, commas, and "and" ignored: `ac`, `a c`, `A, C`, `a and c` are the same.
- Repeated letters count once: `aa` = A.
- Only letters for options that exist count (a 2-option poll ignores C).
- `NONE` (any case) = not available for any option.
- A new reply replaces the earlier one.

## 6. Message templates (verbatim — use exactly)

**Gig offer**
```
First Call Text: [BandName] gig offer for [FirstName], [Instrument] chair. [Date], [Time] at [Venue], [City]. Reply 777 to accept or 222 to pass. Reply STOP to opt out.
```

**Reminder nudge**
```
First Call Text: Reminder, [FirstName]. [BandName] is waiting on your answer for [Date] at [Venue]. Reply 777 to accept or 222 to pass. Reply STOP to opt out.
```

**Confirmation**
```
First Call Text: Confirmed. [FirstName], you're booked with [BandName] for rehearsal on [Date], [Time] at [Location]. Reply STOP to opt out.
```

**Rehearsal poll (3 options)**
```
First Call Text: [BandName] rehearsal poll for [FirstName]. Which can you make? A) [Date1], [Time1], [Location1] B) [Date2], [Time2], [Location2] C) [Date3], [Time3], [Location3]. Reply with every letter that works, like AC. Reply NONE if none work. Reply STOP to opt out.
```

**Waitlist / launch**
```
First Call Text: Hi [FirstName], thanks for joining the waitlist. First Call Text is now open to band leaders. Details: https://firstcalltext.com Reply STOP to opt out.
```

**Opt-in confirmation (also the JOIN keyword reply)**
```
First Call Text (First Call Text LLC): You're opted in to gig and rehearsal booking texts from your band leader. Msg frequency varies. Msg & data rates may apply. Reply HELP for help, STOP to opt out.
```

**Opt-out**
```
First Call Text: You're opted out and will receive no more texts from this number. Reply START to opt back in.
```

**Help**
```
First Call Text (First Call Text LLC): Gig and rehearsal booking texts from your band leader. Help: brad@bradclements.com or firstcalltext.com/sms-terms. Msg & data rates may apply. Reply STOP to opt out.
```

**Unrecognized reply to an open offer** (anything other than 777, 222, or a Twilio keyword)
```
First Call Text: Didn't catch that. Reply 777 to accept or 222 to pass. Reply STOP to opt out.
```

**Unrecognized poll reply**
```
First Call Text: Didn't catch that. Reply with every letter that works, like AC, or NONE. Reply STOP to opt out.
```

**Poll echo-back**
```
First Call Text: Got it, [FirstName]. You can make [list, e.g. A (Mon 12/7) and C (Thu 12/10)]. Wrong? Just reply again.
```

## 7. Product rules that carry into the app (from brand guide)

- No automated "position filled" texts. The app doesn't text passed-over musicians.
- No auto-cascade. Next-man-up is manual; who plays is the band leader's call.
- No free tier (trial only). SMS is standard, never an add-on. Never promise "unlimited SMS."
- First Call Text is fully separate from DSP Hire and ICDriverHire. Never mix branding, entities, or copy.
- Scope language: always "gigs and rehearsals," never "gigs" alone. "Musicians" in headings, "players" in body copy.
- Visual identity: "brass on charcoal" — charcoal `#1A1A1F`, brass `#E8A33D` (only accent), off-white `#FAF7F2`, ink `#22222A`; headings Barlow Condensed. Full spec: `claude/16_BRAND_STYLE_GUIDE_v1.md`.

## 8. Website pages the app relies on

- `/join/` — musician opt-in form (Netlify Forms)
- `/join/join-flyer.png` — JOIN keyword flyer
- `/privacy/` — Privacy Policy
- `/terms/` — Terms of Service; section 6 is "SMS Terms" (commit 45f6cfc in `firstcalltext-site`). This is the terms URL submitted to Twilio.
- `/sms-terms/` — built Nov 28. **Drift:** the HELP message points here, but Twilio was given `/terms/`. Confirm `/sms-terms/` is still live before the app sends HELP replies.

## 9. Open / next (after campaign approval)

1. Buy the first number, attach it to the "First Call Text" Messaging Service.
2. Set the incoming-message webhook to the app.
3. Test on a real phone: JOIN, 777, 222, poll replies, STOP, HELP.
4. **Open question for the app:** how musicians who sign up on the website `/join/` form get into the app's database (the form currently goes to Netlify Forms).
