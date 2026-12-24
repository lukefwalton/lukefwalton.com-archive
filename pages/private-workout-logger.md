---
title: Private Workout Logger
url: https://lukefwalton.com/private-workout-logger/
recordKind: surface
source: src/pages/private-workout-logger/index.astro
derivedFrom:
  - ask-the-archive/src/lib/legibility-records.ts
  - src/lib/apps.ts
recordIds:
  - page:private-workout-logger
---

# Private Workout Logger

## Page text

_Static prose extracted from the page source; dynamic parts omitted. See the record below._

<p>iOS · withdrawn · privacy-first</p>
<h3>Private Workout Logger</h3>
<p>Log lifts at gym speed. Your data never leaves your phone.</p>
<section>
<h4>No longer on the App Store</h4>
<p>Private Workout Logger was pulled in October 2026. Apple’s on-device model is not strong enough yet for a good experience. This page stays up. It may be published again when on-device models improve.</p>
</section>
<section>
<p>A workout log built for the floor, not a dashboard. No account to create, no feed to scroll, no cloud sync to trust. Just type a set, confirm it, and keep moving.</p>
</section>
<section>
<h4>How it works</h4>
<ol>
<li><strong>Type</strong> a set in shorthand: squat 225x5, RDL 135 3x10, pull up 15.</li>
<li><strong>Confirm</strong> the parsed exercise, load, reps, and unit before it is saved.</li>
<li><strong>Save</strong> the session when you are done. History and progress update instantly.</li>
</ol>
</section>
<section>
<h4>Built for the gym</h4>
</section>
<section>
<h4>Privacy-first by design</h4>
<p>No analytics, no ads, no server. Workouts live in a local database on your iPhone. HealthKit and camera access are optional and on-device only.</p>
<p><a href="https://lukefwalton.com/private-workout-logger/privacy/">Read the privacy policy</a></p>
</section>
<section>
<h4>Under the hood</h4>
<p>Written in Swift and SwiftUI, with an on-device SQLite database as the single source of truth. The shorthand box runs a deterministic parser that declines to guess when a set is ambiguous, with an optional on-device Foundation Models fallback, so nothing is saved until you confirm it. A Home Screen widget reads the same App Group database, and the Scan feature recognizes paper logs on-device with Apple's Vision framework.</p>
<p>The source is public, so you can read exactly what it does and build it yourself to verify the privacy claims: View source on GitHub.</p>
</section>
<section>
<h4>Support</h4>
<p>No longer on the App Store. Questions about the last version:</p>
<p>luke@lukefwalton.com</p>
<p>See the <a href="apps.html">other apps</a>.</p>
</section>

## Record

### Private Workout Logger

**Summary.** Private Workout Logger: Log lifts at gym speed. Your data never leaves your phone.

A privacy-first iPhone workout log. Type a set in shorthand, confirm the parse, save. No account and no server; an on-device SQLite database is the only source of truth. Platforms: iOS. Price: $4.99 (Source available). App Store: https://apps.apple.com/us/app/private-workout-logger/id6782669888. Source: https://github.com/lukefwalton/workout-logger. Designed by Luke F. Walton, who also built it end to end (creator, author, publisher). Withdrawn from the App Store in October 2026 because Apple's on-device model was not strong enough for a good experience. The page stays up. It is not listed on the /apps/ hub. It may be published again when on-device models improve.

- Themes: Apps, Surmado
- Record id: page:private-workout-logger

Archived from https://lukefwalton.com/private-workout-logger/. Canonical: https://lukefwalton.com/private-workout-logger/. This is a surface record: a normalized public-canon summary built from the same data modules as the live page, not a copy of the rendered page.
