---
title: Ask the Archive API
url: https://lukefwalton.com/ask/api/
recordKind: surface
source: src/pages/ask/api.astro
derivedFrom:
  - ask-the-archive/src/lib/legibility-records.ts
recordIds:
  - page:ask/api
---

# Ask the Archive API

## Page text

_Static prose extracted from the page source; dynamic parts omitted. See the record below._

<a href="https://lukefwalton.com/ask/">Ask the archive</a>
<h3>Ask the Archive API</h3>
<p>The same index that answers in the palette, open to machines without the answer step. A frontier model, a biographer’s script, or an MCP client asks; the archive returns ranked hits with provenance and whatever each hit’s disclosure policy allows, and synthesizes nothing. The caller’s own model does the thinking.</p>
<h4>What a hit may tell you</h4>
<p>Every hit carries provenance: the work’s title, type, creators with their identifiers, date, version, URL, catalogue identifiers, and a locator (a page, a chapter and section, a timecode). Then an exposure says what you may know about it:</p>
<dl>
<dt>text</dt>
<dd>The passage is public and is included verbatim. Quote it, with its entity.url.</dd>
<dt>semantic</dt>
<dd>The source is private and not quotable here. gist is a description of what the passage is about, drafted by the archive’s software at ingest and released under the owner’s policy; gistSource says whether a person edited it and gistReview whether a person reviewed it. It is not a quotation and not the creators’ wording. Do not attribute its sentences to them.</dd>
<dt>locator</dt>
<dd>Only the location of relevant material is released. Do not infer its contents.</dd>
</dl>
<p>Attribution entries with a placeholder are not people: unnamed is a speaker who is not a creator; unverified is attribution not established. Scores on private hits are rounded. When a date bound is given, undated material is excluded and counted in excludedUndated.</p>
<h4>Endpoints</h4>
<ul>
<li>GET : the search. Parameters: . Identical URLs are served from the CDN for a day, so repeat a URL freely.</li>
<li>GET : the OpenAPI 3.1 document, generated from the same parameter table the server validates with.</li>
<li>POST : a <a href="https://modelcontextprotocol.io/">Model Context Protocol</a> endpoint. Streamable HTTP, stateless, JSON responses, no authentication, one tool, search_archive, with the same parameters as arguments. Both the 2025 initialize handshake and the 2026 per-request form are served. Add it to a client as a remote server at .</li>
<li>GET : whether the index is served, and its counts.</li>
</ul>
<h4>Limits and posture</h4>
<ul>
<li>At most hits per request; requests per minute per caller. Run several narrow searches rather than one wide one; type, date_from/date_to, creator, and speaker narrow.</li>
<li>Nothing is synthesized or generated at request time. What you get is retrieval and policy.</li>
<li>Query text is not logged by default. Outcomes and hit counts are.</li>
<li>The response is the archive-search/1 contract and changes only additively. The rules are in CONTRACT.md.</li>
</ul>
<h4>Citing</h4>
<p>Link entity.url. It is the accountable page for the work, and it stays correct when the index is rebuilt. A text hit may be quoted; a semantic hit may be described in your words with the gist as your source; a locator hit tells you that relevant material exists at that place and nothing more.</p>
<h4>Enumeration</h4>
<p>Walking the whole index exposes nothing the owner did not release. A private passage’s text has no field to travel in; a description is served only where the policy set the exposure to semantic, after a build-time check that it quotes nothing; a location is just a location. The rate limit bounds how many queries a caller gets, and the rounded scores bound what one query reveals about a private vector.</p>
<h4>Examples</h4>
<p>Ask the Archive is the live deployment of the <a href="https://github.com/lukefwalton/answer-engine">answer-engine</a> substrate on this site; the palette and this API are its two consumers. How the palette answers is on <a href="about.html">What is Ask the Archive?</a></p>

## Record

### Ask the Archive API

**Summary.** Retrieval-only access to the archive for a model or script that brings its own reasoning: GET /api/archive/search, an OpenAPI 3.1 document, and a Model Context Protocol endpoint. Ranked hits with provenance; nothing synthesized.

The Ask the Archive API at /ask/api/ documents the retrieval-only family: GET /api/archive/search returns ranked hits with provenance (creators with identifiers, date, version, URL, catalogue identifiers, a locator) and synthesizes nothing; the caller's own model does the thinking. Each hit carries an exposure that says what may be known about it: text is a public passage, quotable with its entity URL; semantic is a released description of a private passage, not a quotation; locator is a location only. The OpenAPI 3.1 document is at /api/archive/openapi.json. The MCP endpoint (Streamable HTTP, stateless, one tool named search_archive) is POST /api/archive/mcp. Health and served counts are at /api/archive/health. Limits: 20 hits per request, 30 requests per minute per caller. Query text is not logged by default. Cite hits by entity.url. The contract is archive-search/1 from the answer-engine repository.

- Themes: Answerability
- Record id: page:ask/api

Archived from https://lukefwalton.com/ask/api/. Canonical: https://lukefwalton.com/ask/api/. This is a surface record: a normalized public-canon summary built from the same data modules as the live page, not a copy of the rendered page.
