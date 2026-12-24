---
title: What is Ask the Archive?
url: https://lukefwalton.com/ask/about/
recordKind: surface
source: src/pages/ask/about.astro
derivedFrom:
  - ask-the-archive/src/lib/legibility-records.ts
recordIds:
  - page:ask/about
---

# What is Ask the Archive?

## Page text

_Static prose extracted from the page source; dynamic parts omitted. See the record below._

<a href="https://lukefwalton.com/ask/">Ask the archive</a>
<h3>What is “Ask the Archive”?</h3>
<p>I wanted a system that can answer questions about my work, but only from sources.</p>
<p>Private material can point the system toward the right page or timestamp, but it is designed so that unpublished, unreviewed text never reaches the part that writes the answer.</p>
<p>My podcast episodes are transcribed by speech-to-text models, local Whisper for solo episodes, OpenAI’s speaker-separated transcription for interviews, and every transcript passes through human review. That review keeps my words separate from my guests’, and keeps what a source actually says separate from what the system writes about it.</p>
<p>The goal is a system that admits uncertainty instead of laundering it into confidence. When the archive does not have enough to answer well, I would rather it say so plainly and send you to the record.</p>
<p>So it always points back to the accountable surface: pages, timestamps, citations, reviewed summaries. The sources are the record. The answer is only the concierge.</p>
<p>In other words, an attempt at <a href="../../writing/the-decision-no-one-authored.html">answerability as interface design</a>.</p>
<p>I want a site that works with whoever is asking, human or AI, to find the record and show its work, while refusing to overclaim.</p>
<h4>How it’s built</h4>
<p>The pipeline is deliberately plain. Most of the care goes into the boundaries, not the model.</p>
<p>Speech-to-text turns episode audio into timestamped text: solo episodes through Whisper running locally, interviews through OpenAI’s diarized transcription, guided by a keyterm list of names and titles so the proper nouns come out right. I review and label every transcript before any of it can become public, separating my words from my guests’ and marking anything I am unsure about as unverified.</p>
<p>The reviewed transcripts and the site’s pages are split into passages and embedded with OpenAI, then searched with a hybrid of exact matching and meaning, so a name search and a concept search both land. A model then writes a short answer using only the public, reviewed material it is given, cites its sources, and is graded against a fixed set of test questions that check for the failures I care about most: inventing facts, putting a guest’s words in my mouth, or exposing anything private.</p>
<p>Podcast transcripts are part of the archive. Published, reviewed passages may be retrieved and cited as records, but the system must not turn them into uncited private knowledge or persona-voice: guest speech is not my speech, and nothing becomes model prose without a citation.</p>
<p>If the answer layer goes down, search still works. The record does not depend on the model.</p>
<p>Type a page name instead of a question and it searches without generating an answer. A personal ethic, a collaborator, a guest, a CV, an app — the page, not a generated paragraph.</p>
<h4>At scale</h4>
<p>This deployment runs on the open-source <a href="https://github.com/lukefwalton/answer-engine">answer-engine</a> substrate, published on npm as @lukefwalton/answer-engine; its keyless tests and demo run the same contract over a synthetic corpus you can clone and check. The production index is several orders of magnitude larger. The figures are real but not reproducible, because the corpus is private.</p>
<p>The index holds 10,554 embedding vectors: 9,777 private passages from 210 podcast episodes (~123 hours), chunked into overlapping windows, and 777 public records: published pages, songs, albums, essays, letters, and per-episode notes. By words the split is starker: roughly 186,000 public against 1.75 million private. Those private words are searchable but never quotable; they reach the model only as locators, where to listen, never as text.</p>
<p>Almost all operating cost sits in the embedding index: its memory footprint and the latency of loading it into a stateless serving instance. Three levers reduce that cost, and none of them alters the contract: chunking long documents into passages (the dominant driver of index size here), quantizing vectors for transport (~616&nbsp;MB to ~53&nbsp;MB on the wire, with ranking checked against the gold suite before acceptance), and Matryoshka dimension truncation, held but not yet spent. Every choice was admitted or rejected by the same fixed eval that governs grounding and refusal, not by intuition.</p>
<p>The same index is open to machines without the answer step: <a href="api.html">the retrieval-only API and MCP endpoint</a> return ranked hits with provenance, and the caller’s own model does the thinking.</p>
<p>The design contract is docs/CONTRACT.md in the repository, and the software paper (drafted, not submitted) is its write-up. The earlier <a href="../../writing/answer-engine.html">technical note</a> (deposit · PDF, · DOI) describes the v1 engine and the scaling notes above; it is retired.</p>
<p>Ask the Archive is the live deployment of Answer Engine on this site. The <a href="../research.html">answerability papers</a> stand on their own; the runnable pattern (repository, software paper, and this pipeline) is set apart at <a href="../research.html#implementation">/research/#implementation</a>. The earlier technical note is at Zenodo ( · ). Clone github.com/lukefwalton/answer-engine () to read the implementation. The engine is open source at github.com/lukefwalton/answer-engine; the corpus behind this deployment, with its production transcription and eval, stays private. A system that argues for answerability should let you check how it answers.</p>

## Record

### What is Ask the Archive?

**Summary.** How Ask the Archive answers from Luke F. Walton's public record: sourced answers, timestamps, human-reviewed transcripts, and honest refusals.

Ask the Archive explainer at /ask/about/. The system answers from sources. Private material can point toward a page or timestamp; unpublished, unreviewed text never reaches the part that writes the answer. Podcast episodes are transcribed, then human-reviewed. When the archive does not have enough to answer well, it says so and sends the reader to the record. Machine access is documented at /ask/api/. The live search UI is /ask/.

- Themes: Answerability
- Record id: page:ask/about

Archived from https://lukefwalton.com/ask/about/. Canonical: https://lukefwalton.com/ask/about/. This is a surface record: a normalized public-canon summary built from the same data modules as the live page, not a copy of the rendered page.
