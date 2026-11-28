# E2EESA — Brand Book

Version 1.0 · 28 November 2026 · Owner: Galinsky Labs · Made to the [Brand Forge Standard](https://github.com/Galinsky-Labs/Brand-Forge/blob/main/STANDARD.md)

Files: [`brand.json`](brand.json) (tokens) · [`logo/`](logo/) (SVG) · [`RESEARCH.md`](RESEARCH.md) (sources and evidence)

> **Strategic insight.** E2EESA's readers do not need to be told that encryption matters; they need to know exactly what a claim covers. In a category full of padlocks, seals and neon, the most credible thing a security standard can look like is a well-made reference work: indigo ink on warm paper, a brass rule for structure, a serif voice for authority and a sans voice for plain explanation. The brand makes *scope* visible (the brackets in the mark are the boundary of a claim) and is scrupulously honest about stage: 1.0.0 published, independent expert review pending, no certification. **A claim is only as good as its brackets.**

### Family note

E2EESA is one of two public End-to-End Everywhere projects. **E2EESA, the Standard,** defines invariants, profiles and conformance rules. **The End-to-End Everywhere Suite** implements them as usable software ([its brand book](https://github.com/Galinsky-Labs/End-To-End-Everywhere-Suite/blob/main/brand/BRAND_BOOK.md)). They share family DNA:

| Shared | E2EESA (this book) | Suite |
|---|---|---|
| Endpoint pair: two 15-unit discs joined by a 4-unit path, on a 64-unit grid | Held in **square brackets**: the boundary of a claim | Cut out of a **capsule**: the portable encrypted object |
| Family Indigo `#1F2F5C` | Primary | Secondary |
| Warm paper grounds | Paper `#F6F3EA` | Linen `#FBF6EF` |
| Warm metal/glaze accent on the path | Brass `#A8791E` | Saffron `#F2B441` |
| Source Sans 3 (text) + Source Code Pro (code) | Display: **Source Serif 4** (authority) | Display: **Figtree** (approachability) |
| Rule: the endpoint path is always the accent colour | Sober, documentary, symmetrical | Warm, tactile, rounded |

The Standard always reads as the reference; the Suite always reads as the tool. When both appear together (a Suite page citing a profile), the Suite layout hosts a small E2EESA lockup or the words "Built against E2EESA 1.0.0" in Family Indigo, never the other way round.

---

## 1. Brand essence

### Purpose · Mission · Vision
- **Purpose.** Make end-to-end security claims exact enough to check.
- **Mission.** Publish an open, implementation-neutral architecture standard (invariants that cannot be disabled, versioned profiles for defensible alternatives, machine-readable schemas and conformance rules) that any team can read, apply and be held to.
- **Vision.** A world where "end-to-end encrypted" is never a slogan: every claim names what it protects, against whom, under which assumptions, and with what evidence.

### Positioning
For **security architects, implementers and reviewers of end-to-end encrypted products** who **need to state precisely what is protected**, E2EESA is the **open security architecture standard** that **turns security claims into scoped, versioned, checkable statements**. Unlike **application checklists that grade a whole product, or protocol specifications that cover a single layer**, it **names invariants that cannot be switched off, models credible alternatives as pinned profiles, and refuses to certify anything without scoped evidence.**

### Promise
Every requirement is public, versioned, sourced and machine-readable, and no claim is read more broadly than its stated scope.

### Values (what each means in practice)
| Value | In practice |
|---|---|
| **Exactness** | A claim names property, scope, asset, threats, phase, assumptions, limitations and evidence (`spec/security-properties.md`), or it is not a claim. Copy follows the same rule. |
| **Openness** | Every page links to its source file. The website is built from the repository, with no separate content store ("Always traceable"). |
| **Neutrality** | Where experts disagree (MLS vs. Sender Keys, account-root vs. cross-signing), the standard shows the options as profiles. The brand never presents one option as "the secure one". |
| **Candour** | "Pending" is said out loud. Independent review is pending; the brand never rounds that up. Experimental material is labelled experimental. |
| **Fail-closed** | When something is unknown or unpinned, the answer is no. In UI: an unknown profile version shows an error, never a guess. |

### Personality — archetype, traits, "this, not that"
**Archetype:** the **Sage**, with a Ruler's sense of order: knowledge offered freely, structured carefully.

| Trait | This | Not that |
|---|---|---|
| Precise | "Provides forward secrecy for message content after key deletion, against a passive network adversary." | "Military-grade encryption." |
| Authoritative | States requirements in MUST/SHOULD with reasons. | Lectures, scolds or gatekeeps. |
| Plain-spoken | Explains a term the first time it appears. | Assumes everyone has read every RFC. |
| Candid | "External expert review remains pending." | "Fully audited", "battle-tested". |
| Patient | Long-form, well-structured, quiet pages. | Urgency, countdowns, scare statistics. |
| Open | "Read the source." | "Contact sales for the full spec." |

---

## 2. Audiences

### Persona 1 — Maya, security architect at a 200-person collaboration software company
- **Goal:** choose a group E2EE design and identity model for a new product, and justify it to engineering leadership and customers.
- **Pains:** vendor claims she cannot compare; downgrade paths hidden in defaults; having to write her own threat model from scratch.
- **Context:** a large monitor, the explainer in one tab and `spec/group-e2ee.md` in another; she reads for an hour at a time and copies profile IDs into design docs.
- **The brand must make her feel:** *in control of a hard decision.* Exact IDs, clean tables, nothing to second-guess.

### Persona 2 — Dr. Tomasz, independent cryptography reviewer
- **Goal:** review a scoped slice of the standard and produce structured findings with a content-addressed attestation.
- **Pains:** standards that blur normative and informative text; being quoted as an endorser of something he has not reviewed.
- **Context:** PDF or plain text, monospace digests, `review/REVIEWER-CHECKLIST.md`.
- **The brand must make him feel:** *respected and safe to engage.* Clear status markers, no implied endorsement, rigorous typography for keywords and IDs.

### Persona 3 — Grace, head of risk at a regional health-services nonprofit
- **Goal:** understand what a vendor's "end-to-end encrypted" claim actually covers before signing a contract.
- **Pains:** jargon; marketing that says "secure" without saying how; no time to read 57 specifications.
- **Context:** a laptop between meetings; she starts at "Find your path" and needs a one-page explanation she can forward.
- **The brand must make her feel:** *capable of asking the right question.* Plain language first, then the precise term, then the link.

---

## 3. Messaging

### Tagline
**Security claims, stated exactly.**
It says what the Standard does (it is about *claims*, not about being "secure"), uses the brand's core quality (*exactly*), and reads naturally aloud in five syllables per half.

**Alternates**
1. **Clarity first. Security always.** Already the explainer site's footer line; keeps continuity. Use for the website and community material, where warmth helps. Weaker for formal contexts, because "always" can sound like a guarantee.
2. **The open measure for end-to-end security.** Leans on the reference-standard imagery (measure, brass). Good for talks and the README. Less specific about claims.

### Pitches
- **10 words:** An open standard for saying exactly what end-to-end encryption protects.
- **30 words:** E2EESA is an open, implementation-neutral security architecture standard for end-to-end encrypted products: invariants that cannot be disabled, 59 versioned profiles across 23 architecture families, machine-readable schemas, and conformance rules that never overclaim.
- **100 words:** "End-to-end encrypted" is a claim, and most claims don't say what they cover. E2EESA, the End-to-End Everywhere Security Architecture Standard, makes those claims exact. It separates security invariants that no compliant product may switch off from versioned profiles where several serious designs are defensible: pairwise and group encryption, identity and devices, key verification and transparency, backup and recovery, metadata privacy and more. Every profile is pinned by version, every requirement is public and machine-readable, and every claim must name its scope, threats and evidence. Version 1.0.0 is published as an engineering edition; independent expert review is pending.

### Key messages by audience
| Audience | Message | Proof in the repository |
|---|---|---|
| Architects | "Choose between credible designs without losing precision." | 23 families, 59 profiles in `profiles/catalog.json`; explicit `requires` / `incompatible` relations |
| Implementers | "Pin exact versions; fail closed on anything else." | `spec/profile-configuration.md`, `spec/negotiation-downgrade.md`, schemas in `schemas/` |
| Reviewers | "Everything you review is content-addressed and scoped." | `review/` package, attestation and finding schemas, release manifest digests |
| Leaders and buyers | "Ask vendors which profiles, which version, which evidence." | "Find your path" guide; claim model in `spec/security-properties.md` |
| Community | "Changes happen in reviewed pull requests, with ADRs for disputed choices." | `CONTRIBUTING.md`, 41 ADRs in `adr/` |

### Proof points (all verifiable; use exactly)
- Version **1.0.0**, an owner-authorized stable engineering edition published from a validated, immutable rc.2 source candidate.
- **23** architecture families, **59** versioned profiles, **57** specification documents, **41** architecture decision records.
- Requirement keywords follow **RFC 2119 / RFC 8174**.
- Machine-readable **JSON Schemas and registries** for configuration, evidence and conformance.
- **Independent expert review: pending.** Must appear wherever review or conformance is discussed.

**Never claim:** certification, audit, adoption by named organisations, endorsement by IETF/NIST/OWASP/FIDO, "compliance" without a scoped assessment, completed review.

### Boilerplate
> **About E2EESA.** The End-to-End Everywhere Security Architecture Standard (E2EESA) is an open, implementation-neutral standard for end-to-end encrypted products, maintained by Galinsky Labs. It defines security invariants that compliant implementations cannot disable, versioned profiles for areas where several serious architectures are defensible, and machine-readable schemas for configuration and evidence. Version 1.0.0 is published as an engineering edition; independent expert review is pending, and publication alone does not certify any product. Source: github.com/Galinsky-Labs/End-To-End-Everywhere-Security-Architecture-Standard.

### Naming conventions
- **Family name:** End-to-End Everywhere (hyphens, lowercase "to"). The repository and older copy sometimes write "End-To-End" or "End To End"; new copy uses "End-to-End".
- **This product:** "E2EESA" (one token, never "E2E ESA"); on first use, "the End-to-End Everywhere Security Architecture Standard (E2EESA)". Short form in prose: "the Standard" (capital S when it means E2EESA).
- **Versions:** "E2EESA 1.0.0", always three-part. Candidates: "1.0.0-rc.2".
- **Profiles:** cite as `profile_id@version` in Source Code Pro, e.g. `group-e2ee-mls@…`; in prose, the family name in sentence case ("Group end-to-end encryption").
- **Families:** sentence case nouns from `profiles/catalog.json` ("Key transparency", "Metadata privacy").
- **Claim states:** lowercase in running text (provided, conditional, not provided); small caps label style in tables.
- **Sibling:** "the End-to-End Everywhere Suite" or "the Suite".
- **Forbidden name patterns:** "E2EESA Certified", "E2EESA Approved", "E2EESA Compliant" (until a defined, evidence-based conformance programme exists).

---

## 4. Voice and tone

### Principles
1. **Scope every claim.** What, against whom, under which assumptions.
2. **Keywords are sacred.** MUST, SHOULD, MAY appear in capitals only in normative requirements (RFC 8174). Nowhere else, including marketing.
3. **Explain, then prescribe.** A plain-language sentence comes before the formal one.
4. **Say the status.** "Pending", "experimental", "provisional" are normal words, not embarrassments.
5. **Link the source.** Every summary ends with the path to the authoritative file.

### Tone by context
| Context | Tone | Example |
|---|---|---|
| Onboarding / explainer | Welcoming, plain, second person | "Pick what your product does. We'll point you to the sections that apply." |
| Normative text | Formal, impersonal, keyword-driven | "An implementation MUST reject a profile reference that is not pinned to an exact version." |
| Error / not found | Neutral, exact, a next step | "No profile matches `pairwise-x@2.0.0`. Check the exact ID and version, or browse all profiles." |
| Success / validation | Understated, scoped | "Configuration resolved: 7 profiles, no incompatibilities. This is not a conformance claim." |
| Legal / status | Literal, complete | "Publication alone does not certify any product. Independent expert review is pending." |
| Social / talks | Curious, concrete, one idea per post | "'End-to-end encrypted' against whom? E2EESA makes you say. #E2EESA" |

### Use / avoid
| Use | Avoid |
|---|---|
| profile, invariant, scope, evidence | military-grade, bank-level, unbreakable |
| pinned to an exact version | latest, best, recommended (without a reason) |
| fail-closed | seamless, magic |
| conformance claim (scoped) | compliant, certified, approved |
| pending independent review | audited, battle-tested, trusted by |
| provided / conditional / not provided | secure / insecure (alone) |
| limitation | caveat buried in a footnote |

### Style rules
- Sentence case for headings. UI eyebrow labels in caps with 0.12em tracking (Source Sans 3 SemiBold), never longer than five words.
- Oxford comma. Numerals for all counts ("23 families"). ISO dates (2026-11-28) in technical material; "28 November 2026" in prose.
- Code, IDs, digests, file paths and profile references in Source Code Pro.
- One idea per sentence in explainer copy; aim for a reading age of about 14 (Flesch–Kincaid grade 8–9). Normative text may be longer but never ambiguous.
- Never put a normative keyword in a heading.
- Spell out acronyms on first use per page (except E2EE after the first page section).

### Before → after (real copy from this repository)
| # | Where | Before (verbatim) | After | Why |
|---|---|---|---|---|
| 1 | `website/app.js` hero | "Security for everyone. Not just experts." | "End-to-end security, explained for everyone. Stated exactly for experts." | The Standard doesn't *provide* security; it explains and specifies it. Keeps the inclusive idea, adds the exactness promise. |
| 2 | `website/app.js` eyebrow | "AN OPEN STANDARD FOR A SAFER DIGITAL WORLD" | "AN OPEN, IMPLEMENTATION-NEUTRAL STANDARD" | "Safer digital world" could be any brand. "Implementation-neutral" is the Standard's real differentiator. |
| 3 | `website/app.js` section | "There is a place for you here." | "Start from your role." | Shorter, active, tells the reader what to do. |
| 4 | `website/app.js` guide | "Choose the capabilities that matter to your product. We'll show you the relevant sections to explore. This is learning guidance, not an automatic certification or compliant configuration." | "Pick what your product does. We'll point you to the sections that apply. This is a reading guide: it doesn't choose profiles or make anything conformant." | Plain words; keeps the honest limit but makes it concrete. |
| 5 | `website/index.html` sidebar | "Made for every role. You don't need to be a cryptographer to get started." | "Made for every role. You don't need to be a cryptographer to start reading. You do need evidence to claim conformance." | Adds the boundary that protects the brand from overclaim. |
| 6 | `website/app.js` not found | "Profile not found" / "Return to Explore profiles and select another entry." | "No profile matches that ID and version." / "Check the exact version, or browse all profiles." | Names the likely cause (exact pinning) and gives the next step. |
| 7 | `README.md` status | "E2EESA 1.0.0 is the owner-authorized stable engineering edition of the implementation-neutral architecture standard." | "E2EESA 1.0.0 is published. It is an engineering edition: independent expert review is still pending, and publishing it does not certify any product." | Same facts, readable by Persona 3; puts the limit in the same sentence. |
| 8 | `INDEPENDENT-REVIEW-PENDING.md` | "Validated candidate: **E2EESA 0.9.0-rc.1**" … "Final 1.0 publication: **not yet authorized**" | "Published edition: **E2EESA 1.0.0** (from rc.2). Independent expert review: **pending**: no reviewer attestations recorded yet." | The current file contradicts `README.md` and `VERSION`; stale status is the one thing this brand cannot afford. (Docs change for the maintainers; see Governance.) |

---

## 5. Logo

### Concept
**The bracketed pair.** Two solid discs (the endpoints) joined by a short brass path, enclosed by square brackets. Brackets are how specifications mark scope, optional parts and exact references; here they say *a claim is valid inside these bounds*. The endpoint pair is shared with the Suite's capsule mark, so the two read as one family with different jobs: the Standard *bounds*, the Suite *carries*. The design evolves the explainer site's existing "e ↔ e" double-ended symbol rather than replacing its idea.

### Construction (64-unit grid; see `logo/mark.svg`)
- Brackets: 8-unit stroke, mitred corners; uprights centred on x = 8 and x = 56, from y = 12 to y = 52; serifs reach x = 19 and x = 45. At 16px the uprights land on whole pixels (2px wide).
- Endpoints: discs r = 7.5 at (22.5, 32) and (41.5, 32), in Specification Indigo.
- Path: 4-unit horizontal stroke from x = 23 to 41, in Brass. The path is the only accent in the mark.
- Lockup (`logo/logo.svg`): mark + **E2EESA** in Source Serif 4 SemiBold (36 units, outlined) + a 1.5-unit Brass vertical rule + two lines in Source Sans 3 SemiBold at 13 units: "End-to-End Everywhere" / "Security Architecture Standard". All text converted to outlines; no fonts required to render.

### Clear space
Minimum clear space on every side = the bracket serif length (11 units of the 64-unit mark = 17% of mark height). For a 64px mark: 11px.

### Minimum size
- Mark: **16px** (favicon). Verified by rendering at 16, 24, 32 and 128px on Paper and Night Indigo.
- Full lockup: **28px tall** (the sublines become texture below this; use mark + "E2EESA" only, minimum 20px tall).

### Colour versions
| Version | Use | File |
|---|---|---|
| Full colour, light | Default on Paper, Sheet, white | `logo/logo.svg`, `logo/mark.svg` |
| Full colour, dark | Automatic via `prefers-color-scheme: dark` inside the SVGs: Indigo Light `#A9B8E8` endpoints and brackets, Brass Light `#D9AE55` path, Parchment wordmark | same files |
| Single colour | Print, embossing, one-colour merch, any background via `currentColor` | `logo/logo-mono.svg` |

Graphic contrast (computed): Indigo mark on Paper 11.69:1; Indigo Light on Night Indigo 9.06:1; Brass path on Paper 3.49:1 (meets 3:1 for non-text graphics).

### Placement
Top-left in documents and web headers; centred only on title slides and covers. Align the mark's bracket upright with the text column's left edge, not the disc.

### Misuse (do / don't)
| Do | Don't |
|---|---|
| Use the supplied outlined SVGs | Retype the wordmark in another font |
| Use mono in one colour on photos with a quiet area | Place the colour mark on busy imagery |
| Keep the path Brass (or the mono colour) | Recolour the path green, or add a padlock, shield or checkmark |
| Keep brackets square | Round the brackets (that is the Suite's capsule language) |
| Write "Built against E2EESA 1.0.0" | Make an "E2EESA Certified" badge or seal |
| Keep proportions | Stretch, rotate, outline, add glow or drop shadows |

---

## 6. Colour

All values computed with a script (sRGB → HSL, OKLCH; WCAG 2.2 relative luminance).

### Palette
| Name | Role | HEX | RGB | HSL | OKLCH |
|---|---|---|---|---|---|
| Specification Indigo | primary | `#1F2F5C` | rgb(31, 47, 92) | hsl(224 50% 24%) | oklch(31.7% 0.083 267) |
| Indigo Mist | primary tint (callouts, selected rows) | `#E4E8F3` | rgb(228, 232, 243) | hsl(224 38% 92%) | oklch(93.1% 0.015 270) |
| Slate | secondary | `#4B5875` | rgb(75, 88, 117) | hsl(221 22% 38%) | oklch(46.1% 0.050 266) |
| Brass | accent (rules, numerals, mark path; graphics only) | `#A8791E` | rgb(168, 121, 30) | hsl(40 70% 39%) | oklch(60.8% 0.116 79) |
| Brass Deep | accent for text | `#7A5712` | rgb(122, 87, 18) | hsl(40 74% 27%) | oklch(48.2% 0.093 79) |
| Paper | background | `#F6F3EA` | rgb(246, 243, 234) | hsl(45 40% 94%) | oklch(96.4% 0.012 92) |
| Sheet | surface | `#FFFDF8` | rgb(255, 253, 248) | hsl(43 100% 99%) | oklch(99.4% 0.007 89) |
| Ink | text | `#161B26` | rgb(22, 27, 38) | hsl(221 27% 12%) | oklch(22.2% 0.023 266) |
| Graphite | muted text | `#545B6B` | rgb(84, 91, 107) | hsl(222 12% 37%) | oklch(47.1% 0.027 267) |
| Rule | hairlines, borders | `#D8D2C2` | rgb(216, 210, 194) | hsl(44 22% 80%) | oklch(86.4% 0.023 90) |

### Proportions
**70 / 20 / 8 / 2:** Paper and Sheet 70% · Ink text 20% · Specification Indigo 8% (mark, headings, primary buttons, sidebar) · Brass 2% (rules, section numerals, the mark's path). If Brass reaches 5% of a screen, it has become decoration: remove some.

### Semantic colours
Semantic colours map to E2EESA's own vocabulary. Each must always come with a text label and an icon shape.

| Name | Meaning | HEX | RGB | HSL | OKLCH | Icon |
|---|---|---|---|---|---|---|
| Conformant | success, claim provided, check passed | `#2E6B3F` | rgb(46, 107, 63) | hsl(137 40% 30%) | oklch(47.5% 0.095 150) | filled circle with tick |
| Caution | warning, conditional, provisional, experimental | `#8F4A00` | rgb(143, 74, 0) | hsl(31 100% 28%) | oklch(48.5% 0.117 57) | triangle |
| Nonconformant | danger, not provided, failed, rejected | `#A3242B` | rgb(163, 36, 43) | hsl(357 64% 39%) | oklch(47.2% 0.163 24) | octagon with bar |
| Note | info, informative text | `#2F5DA8` | rgb(47, 93, 168) | hsl(217 56% 42%) | oklch(48.6% 0.131 260) | circle with "i" glyph shape |

Status for review stays **Caution** ("pending"), never Conformant, until real attestations exist.

### Light / dark
Light is the default: the brand is a reference work and reads best as ink on paper. Dark is offered for readers who prefer it; it is a deep indigo night, not neon.

| Token | Light | Dark |
|---|---|---|
| background | Paper `#F6F3EA` | Night Indigo `#12172A` |
| surface | Sheet `#FFFDF8` | Night Sheet `#1B2238` |
| text | Ink `#161B26` | Parchment `#ECE8DD` |
| text_muted | Graphite `#545B6B` | Fog `#A9AFBF` |
| primary | Specification Indigo `#1F2F5C` | Indigo Light `#A9B8E8` |
| accent | Brass `#A8791E` | Brass Light `#D9AE55` |
| success / warning / danger / info | `#2E6B3F` / `#8F4A00` / `#A3242B` / `#2F5DA8` | `#7FC49A` / `#E8A85C` / `#F08A8A` / `#8FB2F0` |
| rule | `#D8D2C2` | `#2E3650` |

Dark values (HEX · RGB · HSL · OKLCH): Night Indigo `#12172A` · rgb(18, 23, 42) · hsl(228 40% 12%) · oklch(21.0% 0.038 272) — Night Sheet `#1B2238` · rgb(27, 34, 56) · hsl(226 35% 16%) · oklch(25.7% 0.043 270) — Parchment `#ECE8DD` · rgb(236, 232, 221) · hsl(44 28% 90%) · oklch(93.1% 0.015 90) — Fog `#A9AFBF` · rgb(169, 175, 191) · hsl(224 15% 71%) · oklch(75.4% 0.024 269) — Indigo Light `#A9B8E8` · rgb(169, 184, 232) · hsl(226 58% 79%) · oklch(78.8% 0.071 271) — Brass Light `#D9AE55` · rgb(217, 174, 85) · hsl(40 63% 59%) · oklch(77.2% 0.118 83) — Conformant Light `#7FC49A` · oklch(76.3% 0.093 157) — Caution Light `#E8A85C` · oklch(77.7% 0.120 69) — Nonconformant Light `#F08A8A` · oklch(74.3% 0.125 20) — Note Light `#8FB2F0` · oklch(76.1% 0.098 262).

### Contrast (WCAG 2.2): every recommended pair
| Text | Background | Ratio | Grade |
|---|---|---|---|
| Ink `#161B26` | Paper `#F6F3EA` | 15.53:1 | AAA |
| Ink `#161B26` | Sheet `#FFFDF8` | 16.95:1 | AAA |
| Specification Indigo `#1F2F5C` | Paper `#F6F3EA` | 11.69:1 | AAA |
| Specification Indigo `#1F2F5C` | Indigo Mist `#E4E8F3` | 10.58:1 | AAA |
| Sheet `#FFFDF8` (button text) | Specification Indigo `#1F2F5C` | 12.76:1 | AAA |
| Graphite `#545B6B` | Paper `#F6F3EA` | 6.13:1 | AA |
| Graphite `#545B6B` | Sheet `#FFFDF8` | 6.69:1 | AA |
| Slate `#4B5875` | Paper `#F6F3EA` | 6.41:1 | AA |
| Brass Deep `#7A5712` | Paper `#F6F3EA` | 5.92:1 | AA |
| Brass `#A8791E` | Paper `#F6F3EA` | 3.49:1 | AA Large / UI graphics only |
| Brass `#A8791E` | Specification Indigo `#1F2F5C` | 3.35:1 | AA Large / UI graphics only |
| Conformant `#2E6B3F` | Paper `#F6F3EA` | 5.75:1 | AA |
| Caution `#8F4A00` | Paper `#F6F3EA` | 6.01:1 | AA |
| Nonconformant `#A3242B` | Paper `#F6F3EA` | 6.65:1 | AA |
| Note `#2F5DA8` | Paper `#F6F3EA` | 5.82:1 | AA |
| Parchment `#ECE8DD` | Night Indigo `#12172A` | 14.52:1 | AAA |
| Parchment `#ECE8DD` | Night Sheet `#1B2238` | 12.87:1 | AAA |
| Fog `#A9AFBF` | Night Indigo `#12172A` | 8.10:1 | AAA |
| Fog `#A9AFBF` | Night Sheet `#1B2238` | 7.18:1 | AAA |
| Indigo Light `#A9B8E8` | Night Indigo `#12172A` | 9.06:1 | AAA |
| Night Indigo `#12172A` (button text) | Indigo Light `#A9B8E8` | 9.06:1 | AAA |
| Brass Light `#D9AE55` | Night Indigo `#12172A` | 8.58:1 | AAA |
| Conformant Light `#7FC49A` | Night Sheet `#1B2238` | 7.70:1 | AAA |
| Caution Light `#E8A85C` | Night Sheet `#1B2238` | 7.64:1 | AAA |
| Nonconformant Light `#F08A8A` | Night Sheet `#1B2238` | 6.53:1 | AA |
| Note Light `#8FB2F0` | Night Sheet `#1B2238` | 7.35:1 | AAA |

Not for text: Rule `#D8D2C2` on Paper is 1.36:1, which is fine for decorative hairlines. Any border that is the *only* indicator of a control (inputs) uses Graphite (6.13:1) instead.

### Colour-vision notes
- The palette is built on a lightness ladder (Ink 22% → Indigo 32% → Brass 61% → Paper 96% OKLCH L), so it survives greyscale.
- Conformant green and Nonconformant red have near-identical lightness (47.5% vs 47.2%) and **must** be distinguished by icon shape and label, never colour alone.
- Data-visualisation palette (§10) checked by simulation (Machado 2009): minimum pairwise OKLab ΔE ×100 = 14.4 normal, 11.9 deuteranopia, 10.9 protanopia, 11.4 tritanopia.

---

## 7. Typography

### Families and licences
| Role | Family | Weights | Licence | Source |
|---|---|---|---|---|
| Display / headings | **Source Serif 4** (optical sizes) | 600, 700 | SIL Open Font License 1.1 | Google Fonts; github.com/adobe-fonts/source-serif |
| Text / UI | **Source Sans 3** | 400, 600, 700 | SIL Open Font License 1.1 | Google Fonts; github.com/adobe-fonts/source-sans |
| Code, IDs, digests | **Source Code Pro** | 400, 600 | SIL Open Font License 1.1 | Google Fonts; github.com/adobe-fonts/source-code-pro |

### Why they fit
- One superfamily (Adobe's open-source Source family) designed to work together: the typographic version of "one source of truth".
- **Source Serif 4** brings the authority of a printed reference (it descends from Fournier-style transitional types) without the coldness of a government grotesque. Its optical sizes keep 56px headings crisp and 14px captions sturdy.
- **Source Sans 3** is the plain-language voice, open and legible at long reading lengths, and **shared with the Suite** as family DNA.
- **Source Code Pro** distinguishes `0/O`, `1/l/I` and has a dotted zero, so digests like `sha256:e0b0…` stay unambiguous. Also shared with the Suite.
- Replaces the current site's DM Sans + Manrope, which are friendly but read as "startup", not "reference".

### Scale (base 17px; 1.25 ratio, rounded)
| Token | px | rem | Line height | Weight | Tracking | Family |
|---|---|---|---|---|---|---|
| display | 56 | 3.5 | 1.08 | 600 | −0.015em | Source Serif 4 |
| h1 | 40 | 2.5 | 1.15 | 600 | −0.01em | Source Serif 4 |
| h2 | 30 | 1.875 | 1.2 | 600 | −0.005em | Source Serif 4 |
| h3 | 22 | 1.375 | 1.3 | 600 | 0 | Source Sans 3 |
| body-lg | 19 | 1.1875 | 1.6 | 400 | 0 | Source Sans 3 |
| body | 17 | 1.0625 | 1.65 | 400 | 0 | Source Sans 3 |
| small | 14 | 0.875 | 1.5 | 400 | 0.005em | Source Sans 3 |
| label (caps) | 12 | 0.75 | 1.4 | 600 | 0.12em | Source Sans 3 |
| code | 15 | 0.9375 | 1.55 | 400 | 0 | Source Code Pro |

### Weights and tracking
- Headings 600; never use 800+ (shouting is off-brand).
- **Normative keywords** (MUST, SHOULD, MAY…) in Source Sans 3 SemiBold, small caps where supported, tracking 0.04em, coloured Specification Indigo. Not bold red, never brass.
- Body text never tracked. Caps labels always tracked 0.12em.

### Responsive rules
- Below 640px: display 40px, h1 32px, h2 26px; body stays 17px (never shrink body text on phones).
- Line length 60–75 characters for specifications (`max-width: 70ch`).
- Tables scroll horizontally inside their container on small screens; never shrink table text below 14px.

### Fallbacks and language coverage
- Serif: `'Source Serif 4', 'Source Serif Pro', Charter, 'Iowan Old Style', Georgia, serif`
- Sans: `'Source Sans 3', 'Source Sans Pro', -apple-system, 'Segoe UI', Roboto, Arial, sans-serif`
- Mono: `'Source Code Pro', ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`
- Coverage: extended Latin, Greek and Cyrillic (Source Sans 3 and Source Serif 4). For CJK translations, fall back to Noto Sans/Serif CJK (OFL).

---

## 8. Layout and UI

### Grid
- Documentation layout: 12-column grid, 24px gutters, max content width 1200px; reading column 70ch. Left navigation 264px (keeps the current site's sidebar pattern), right "On this page" rail 220px on screens ≥1280px.
- Margins: 16px mobile, 32px tablet, 48px desktop.

### Spacing
4-point base: **4, 8, 12, 16, 24, 32, 48, 64, 96**. Section spacing 64px; paragraph spacing 16px; table cell padding 12 × 16px.

### Radius
**4px** on controls and cards; 0px on tables and code blocks; the brand is square-cornered like its brackets. (The Suite uses 10px. The difference is deliberate.)

### Elevation
Mostly flat. Use 1px Rule borders instead of shadows. One shadow only, for overlays (search results, menus): `0 12px 32px rgba(22, 27, 38, 0.14)`.

### Icons
1.5px stroke, square caps, 20px grid, drawn in Ink or Indigo. Geometric and documentary: document, bracket, branch, table, checklist, scale. **No padlocks, shields, keys, fingerprints-as-decoration or globes with orbits.** The site's current Unicode glyph icons (⌂ ◇ ▦ ≡ ◎) can be replaced by a drawn set with the same calm character.

### Components
- **Buttons:** primary = Indigo fill, Sheet text, 4px radius, 44px min height; secondary = 1px Indigo outline. Labels are verbs ("Read the standard", "Browse profiles").
- **Status chips:** label + icon + colour, e.g. `[▲ Pending] Independent review`. Never a chip with colour alone.
- **Requirement blocks:** left Brass rule 3px, requirement ID in Source Code Pro, keyword styled per §7, plain-language gloss beneath in Graphite.
- **Profile cards:** family label (caps), profile name (h3), `id@version` (mono), status chip, "Requires / Incompatible with" lines.
- **Data tables:** zebra off; 1px Rule row lines; header in caps label style; numeric columns right-aligned with tabular figures.
- **Forms (search, guide):** visible labels, 2px Graphite borders, 3px Indigo focus outline offset 2px.
- **Charts:** see §10.

### Motion
120–200ms, `cubic-bezier(0.2, 0, 0, 1)`, for menus, search results and disclosure only. No parallax, no animated hero art, no typing effects. `prefers-reduced-motion: reduce` removes transitions entirely.

---

## 9. Imagery

### Direction
**Quiet archival 3D still life.** Objects that feel like reference standards in a measurement cabinet: indigo enamel, machined brass, ivory laid paper ruled with graphite hairlines. Light like a north-facing study window. The pictures say "a thing you measure against", never "a thing that is under attack".

### Subjects
Reference standards and gauges; paired objects that mirror each other (two endpoints); brackets, frames and boundaries; ruled paper, index cards, drafting tools; specimen cabinets with blank labels.

### Composition
Centred and symmetrical; three-quarter view or orthographic; generous empty margins (at least 30% negative space); one hero object; level horizon.

### Light and grade
Cool, even daylight from upper left; long soft shadows; no specular glare. Muted grade, slightly lifted blacks; colours held to Paper, Indigo, Brass, Graphite.

### Texture
Laid-paper tooth, satin enamel, fine machining lines on brass, matte card. No chrome, no glass glow, no bokeh lights.

### Avoid
Padlocks, shields, keys, green "secure" glows, hooded hackers, matrix rain, binary, circuit boards, dark neon, globes with network lines, certification seals and rosettes, fake documents with readable text, people's faces in stock "security" poses.

### Image-generation art direction (prompt)
> Soft studio still life rendered as a quiet 3D photograph: a precise cube of deep indigo enamel (#1F2F5C) with fine machined brass edges (#A8791E), resting on ivory laid paper (#F6F3EA) ruled with faint graphite hairlines. On its top face, two small polished brass spheres sit level on a slim brass rod, framed by two square-cut indigo brackets, like reference standards in a mid-century metrology cabinet. Calm, exact, archival mood. Cool north-window daylight from upper left, long soft shadows, satin and matte finishes, no glare. Centered, symmetrical, three-quarter view, generous empty margins. Muted, even grade. No text, letters, numbers, logos, padlocks, keys, screens, circuitry, glow or people.

(106 words. Family relation: the Suite's prompt uses the same cube-on-cloth/paper composition, the same two-endpoints-and-a-bar motif and window light, but in glazed petrol ceramic, saffron and warm morning light.)

### Negative list
text, letters, numbers, watermark, logo, padlock, shield, key, keyhole, hooded figure, hacker, matrix code, binary, circuit board, neon, glow, cyberpunk, dark background, hologram, screen, monitor, globe, network lines, seal, rosette, ribbon, chrome, lens flare, people, hands.

---

## 10. Data visualisation

E2EESA shows counts (profiles per family), status (claim states, review stages), and coverage matrices.

- **Categorical (in order):** `#1F2F5C` Indigo · `#A8791E` Brass · `#7FA4D6` Sky · `#8C3B5E` Plum · `#3E8E8A` Verdigris · `#D9CFB4` Sand. Min ΔE ×100 under deuteranopia simulation 11.9.
- **Sequential (Indigo ramp):** `#ECEFF6` → `#B3BCCE` → `#7E8AA8` → `#4C5B81` → `#1F2F5C`.
- **Status:** use the semantic colours *with* icons: provided ✓ Conformant, conditional ▲ Caution, not provided ⬣ Nonconformant, not assessed = Graphite outline with "—".
- **Rules:** direct labels instead of legends where possible; Source Sans 3 tabular figures; axes in Graphite 1px; no 3D charts, no pie charts with more than 4 slices; every chart has a text summary and a link to the underlying registry file; coverage matrices use pattern + colour.

---

## 11. Applications

| Application | Spec |
|---|---|
| **App / site header** | 64px tall, Sheet background, 1px Rule bottom border. Lockup at 32px tall (mark + "E2EESA"; sublines hidden below 1024px). Search field right; "GitHub ↗" text link in Indigo. The left navigation sidebar becomes Indigo-on-Paper instead of the current dark green panel. |
| **Landing hero** | Paper background. Caps label "AN OPEN, IMPLEMENTATION-NEUTRAL STANDARD" in Brass Deep. Display headline in Source Serif 4 (e.g. "End-to-end security, explained for everyone. Stated exactly for experts."). Body 19px. Primary button "Find your path", secondary "Read the standard". Right: the bracketed-cube still life (§9) or a large Brass-ruled diagram. Status line under buttons: "Version 1.0.0 · Independent review pending". |
| **Social avatar** | Mark only, Indigo brackets and discs with Brass path, on Paper, centred in a circle crop at 70% of diameter. |
| **Social banner (1500×500)** | Paper; lockup left at 120px tall; right two-thirds: the art-direction still life; no tagline in image (put it in the bio). |
| **OG / share card (1200×630)** | Paper; 64px margins; mark top-left (64px); page title in Source Serif 4 600 at 56px, Ink, max 3 lines; caps label of the section in Brass Deep; footer row "E2EESA 1.0.0 · github.com/Galinsky-Labs" in Graphite 20px; 6px Brass rule along bottom edge. |
| **Favicon / app icon** | `mark.svg` at 16/32px; for 180px Apple touch icon and 512px PWA icon, place the mark on a Paper square with 12% padding (icons on dark OS themes then still read). |
| **Email header** | 600px wide, Paper band 72px tall, lockup at 36px tall left-aligned, 1px Rule beneath. Plain-text alternative always included. |
| **Slides (title)** | 16:9, Paper; caps label top-left; title Source Serif 4 600 at 60pt; Brass rule 80px × 3px above the title; mark bottom-right at 48px. Content slides: Source Sans 3 28pt, one claim per slide. |
| **Specification PDF / print** | A4/Letter, 25mm margins, Source Serif 4 11pt body for print, running header "E2EESA 1.0.0 — [spec title]" in caps label style, Brass section numerals, requirement IDs in mono in the margin. |
| **Conformance-claim snippet (for implementers)** | Text, not a badge: "Built against E2EESA 1.0.0 · profiles: [ids] · evidence: [link]". Optional mono lockup at ≥20px. No seal, no tick. |
| **Reviewer package** | Cover page with mark, title, tree digest in mono, and the line "Independent review package — status: pending". |
| **Talk / conference lanyard** | Paper card, mark + "E2EESA", name in Source Serif 4. |

---

## 12. Accessibility and inclusion

- **Target:** WCAG 2.2 AA everywhere; AAA for body text (all recommended body pairs are ≥ 7:1 except Graphite muted text at 6.13:1, which is reserved for secondary text).
- **Plain language:** explainer pages at about grade 8–9; every term of art linked to `spec/terminology.md` on first use.
- **Focus:** 3px Specification Indigo (light) / Indigo Light (dark) outline, 2px offset, on every interactive element; never removed. Keep the existing skip link.
- **Targets:** 44 × 44px minimum for touch; 24 × 24px minimum spacing for dense tables (WCAG 2.5.8).
- **Status:** never colour alone; icon + word ("Pending", "Provided").
- **Keyboard:** the existing "/" search shortcut stays, with a visible hint and an accessible label.
- **Media:** talks and videos captioned; diagrams have text equivalents and link to source files.
- **Inclusive language:** "allowlist/denylist", "primary/replica"; avoid gendered pronouns for actors (use "the sender", "the reviewer"). Threat-model adversaries are described by capability, never by nationality or group.
- **Imagery:** object-based still lifes by default, which avoids stereotyped people in "security" stock photos.
- **Translations:** keep normative keywords in English with a translated gloss, per RFC 8174 practice.

---

## 13. Governance

- **Owner:** Galinsky Labs. Brand decisions for E2EESA are made by the Standard's maintainers, coordinated with the Suite's maintainers for anything in the shared family DNA (endpoint geometry, Family Indigo, Source Sans 3 / Source Code Pro, naming).
- **Requesting changes:** open a pull request that edits `brand/` with a one-paragraph rationale tied to `RESEARCH.md`. Changes to shared DNA need approval in both repositories.
- **Versioning:** this book is v1.0 (`brand.json` `version`). Patch (1.0.x) for corrections; minor (1.x) for new applications or tokens; major (2.0) for logo or palette changes.
- **File locations:** `brand/BRAND_BOOK.md` (source of truth), `brand/brand.json` (tokens, validated against the Brand Forge schema), `brand/logo/` (SVG masters, outlined text), `brand/RESEARCH.md`.
- **Validation:** `npx -y ajv-cli validate --spec=draft2020 -s <brand-forge>/schema/brand.schema.json -d brand/brand.json`.
- **Open items for maintainers** (not changed by this brand work, which touched only `brand/`):
  1. `INDEPENDENT-REVIEW-PENDING.md` still names 0.9.0-rc.1 as the candidate and says 1.0 publication is "not yet authorized", which conflicts with `README.md`/`VERSION` (1.0.0). Update it so status copy is consistent.
  2. The explainer site (`website/`) uses DM Sans/Manrope and a green palette. Migrating it to this book's tokens is a separate, reviewed change.
  3. Name casing varies ("End To End", "End-To-End", "End-to-End"). Adopt "End-to-End Everywhere" in new copy.
  4. A formal trademark clearance search (USPTO and EUIPO) for "End-to-End Everywhere" and "E2EESA" has not been done (see RESEARCH §5).
