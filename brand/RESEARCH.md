# E2EESA — Brand research

Research behind [`BRAND_BOOK.md`](BRAND_BOOK.md) and [`brand.json`](brand.json). Compiled November 2026 to the [Brand Forge Standard](https://github.com/Galinsky-Labs/Brand-Forge/blob/main/STANDARD.md). Web sources were found with web search; several brand sites (proton.me, tuta.com, wire.com, matrix.org) could not be opened directly from the research environment, so where a value comes from a search summary or a third-party aggregator, it is labelled as such.

E2EESA has one sibling brand, the **End-to-End Everywhere Suite** (the implementation repository). Its research lives in that repository's `brand/RESEARCH.md`. This document covers the Standard.

---

## 1. Product truth (from the repository)

**What it is.** The End-to-End Everywhere Security Architecture Standard (E2EESA) is "the upstream, implementation-neutral security architecture standard for End To End Everywhere technical projects" (`README.md`). It separates four kinds of statement:

- **security invariants** that compliant implementations cannot disable;
- **versioned profiles** for areas where several serious architectures are defensible;
- **capabilities** that apply only to some product classes;
- **experimental profiles** that are not production recommendations.

**What is actually in the repository** (counted from the checkout, not estimated):

| Item | Count / fact | Source |
|---|---|---|
| Version | `1.0.0` | `VERSION`, `security/e2eesa-status.json` |
| Architecture families | 23 (identity, pairwise and group E2EE, key verification, key transparency, backup/recovery, metadata privacy, contact discovery, attachments, real-time media, secret storage, transport, client security, server trust, telemetry, secure development, supply chain, security verification, formal verification, assurance level, vulnerability disclosure, prioritisation, advisory interoperability) | `profiles/catalog.json` |
| Versioned profiles | 59 | `profiles/catalog.json` |
| Specification documents | 57 (plus `spec/README.md`) | `spec/` |
| Architecture decision records | 41 (plus template) | `adr/` |
| Machine-readable schemas and registries | dozens of JSON Schemas (`schemas/`) and JSON registries (`registry/`) | repository |
| Requirement language | RFC 2119 / RFC 8174 keywords, "intentionally and sparingly" | `spec/README.md`, `CONTRIBUTING.md` |
| External standards referenced | RFC 9420 (MLS), TLS 1.3, HPKE, OHTTP, OPRF, SFrame, COSE, JWS, NIST SP 800-53/57/131A/218 (SSDF), FIPS 203/204 (ML-KEM/ML-DSA), ISO/IEC 27001/29147/30111, CSAF 2.0, SLSA, SPDX, CycloneDX, among others | `registry/external-standards.json` |
| Public explainer site | "Explore the E2EESA security standard": Overview, Find your path, Explore profiles, Standards library, How this works; DM Sans + Manrope; deep green / lime on cream | `website/` |

**The strongest benefit.** It makes security claims *exact*. A claim must name the property, scope, protected asset, threats, temporal phase, assumptions, limitations and required evidence, and "MUST NOT be interpreted more broadly than these fields establish" (`spec/security-properties.md`). Controversial choices become named profiles "rather than hidden implementation defaults" (`README.md`).

**Stage, stated honestly.**

- `README.md`: "E2EESA 1.0.0 is the owner-authorized stable engineering edition", published from a validated, immutable rc.2 source candidate. "Conformance to the standard requires independent scoped product evidence; this publication alone does not certify any product. External expert review remains pending and is not falsely reported as complete."
- `INDEPENDENT-REVIEW-PENDING.md` still describes **0.9.0-rc.1** as the validated candidate and says final 1.0 publication was "not yet authorized". This is older text that now conflicts with `README.md` and `VERSION`. The brand book treats the README and status record as current and flags the stale file under Governance.
- `review/attestations/` holds only a README; `security/e2eesa-status.json` lists `"reviewers": []` and independent review as pending.
- At the rc.2 freeze, 21 of 1,055 normative paragraphs had individual rationale analysis (`README.md`).

**Brand implication.** The brand can be confident about *openness, structure and exactness* (all verifiable in the repo). It must never imply review, certification, endorsement or adoption that has not happened.

**Existing visual equity.** The explainer site already uses a "e ↔ e" symbol, an icon of a double-headed arrow, a warm cream background (`#f7f8f4`), deep green (`#126851`) and lime (`#d2f0b8`), with the line "Clarity first. Security always." The double-ended idea and the warm, light ground are worth keeping. The green is not: see §4.

---

## 2. Audiences, with evidence

### Primary: security architects and protocol engineers building E2EE products
They choose between real alternatives (X3DH/PQXDH vs. others, MLS vs. Sender Keys, OS keystore vs. software vault). E2EESA's profile model is built for exactly this choice.

- The IETF's own MLS specification shows how such readers think: properties stated as "forward secrecy and post-compromise security" for groups "from two members to thousands" ([RFC 9420, RFC Editor](https://www.rfc-editor.org/info/rfc9420); architecture in [RFC 9750](https://rfc-editor.org/rfc/rfc9750)).
- They read normative text daily and know the keyword convention: RFC 8174 limits special meaning to uppercase MUST/SHOULD/MAY ([RFC 8174](https://rfc-editor.org/rfc/rfc8174)). E2EESA uses the same convention, so the brand's typography must make those keywords unambiguous.
- Even the definition of "end-to-end encryption" is contested enough that an IETF draft was written to define it ([draft-knodel-e2ee-definition](https://datatracker.ietf.org/doc/draft-knodel-e2ee-definition/00/)), and Wikipedia notes services that called themselves end-to-end when they were not ([Wikipedia: End-to-end encryption](https://en.wikipedia.com/wiki/End-to-end_encrypted)). This audience values precise language over enthusiasm.

**Values:** precision, traceability, neutrality between credible designs. **Fears:** vague claims, silent downgrades, being locked into one vendor's choice. **Already uses/trusts:** RFCs, NIST SPs, OWASP ASVS, academic papers. **Context:** long reading sessions at a desk, often on large monitors, frequently with source files open beside the explainer.

### Secondary: independent reviewers, auditors and standards practitioners
`INDEPENDENT-REVIEW-PENDING.md` asks for at least 3 reviewers from 2 organisations across cryptography, implementation security, supply chain, privacy and conformance semantics.

- Their reference points are formal schemes such as Common Criteria (ISO/IEC 15408), where evaluation assurance levels "indicate to what assurance package the product was tested with and not that the product itself is more secure" ([Common Criteria overview, Wikipedia](https://www.wikipedia.org/wiki/ISO_15408); [CC:2022 Part 5, Common Criteria Portal](https://www.commoncriteriaportal.org/files/ccfiles/CC2022PART5R1.pdf)). They will expect the same discipline about what a "conformance claim" means.
- Verification standards they already know: OWASP ASVS 5.0.0, released 30 May 2025 in 17 chapters ([OWASP ASVS project](https://owasp.org/www-project-application-security-verification-standard/); [GitHub](https://github.com/OWASP/ASVS)).

**Values:** clear scope, reproducible evidence, content-addressed artefacts. **Fears:** being cited as endorsing something they have not reviewed.

### Tertiary: product, risk and procurement leads
The explainer site already addresses them ("For leaders: Understand the choices, risks, and responsibilities in everyday language").

- Ordinary people say they have little understanding of data use: in Pew's 2023 survey, 67% say they understand little or nothing about what companies do with their data and 72% say the same about privacy laws ([Pew Research Center, How Americans View Data Privacy, 2023](https://www.pewresearch.org/internet/2023/10/18/how-americans-view-data-privacy/); summary pages in [Pew data-privacy topic](https://www.pewresearch.org/internet/issue/data-privacy/)). Leaders who buy products are drawn from the same population, which is why the plain-language layer matters.
- Organisations historically adopt encryption for compliance and find it complex: Ponemon found compliance was the main driver for 61% of more than 5,000 respondents, and key-management problems disrupted eDiscovery and compliance in Symantec's survey ([Dark Reading summary](https://darkreading.com/cyber-risk/symantec-survey-finds-rapid-adoption-of-encryption-by-enterprises-coupled-with-growing-pains); [SC World](https://www.scworld.com/news/encryption-critical-for-gdpr-but-many-deterred-by-complexity)). They need to read claims without a cryptography background.
- NIST CSF 2.0 (26 February 2024) explicitly widened its audience to "organizations of all sizes and sectors" and published audience-specific quick-start guides ([NIST announcement](https://www.nist.gov/news-events/news/2024/02/nist-releases-version-20-landmark-cybersecurity-framework)). That is the bar for approachable standards writing.

### Accessibility and context notes
- Long-form technical reading: body text at 17px+ with 1.6+ line height; monospace that distinguishes `0/O` and `1/l/I` for IDs and digests.
- Colour-vision deficiency affects up to about 8% of men and 0.5% of women of Northern European descent ([NCBI review, 2025](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12385717/); [PubMed 22472762](https://pubmed.ncbi.nlm.nih.gov/22472762/)). Conformance states (provided / conditional / not provided; pass / fail) must never rely on red vs. green alone.
- International readership: standards are read across languages; the type families chosen cover extended Latin, Greek and Cyrillic.

---

## 3. Category scan: standards and specification bodies

| Body / standard | What it is | Palette (as found) | Typography (as found) | Tone and positioning | Lesson for E2EESA |
|---|---|---|---|---|---|
| **OWASP ASVS** | Community verification standard for web apps; 5.0.0, May 2025 | Blue reference PMS 661 C; projects pick one accent from a palette; maturity colours e.g. `#53AAE5`, `#f7b73c`, `#800080` ([OWASP signature doc](https://wiki.owasp.org/images/0/06/OWASP_Sig_Rec.pdf); [branding policy](https://owasp.org/www-policy/operational/branding)) | Guidelines name House Gothic and Joanna, with open alternatives listed ([OWASP marketing resources](https://wiki.owasp.org/index.php/Marketing/Resources)) | Community, practical, level-based (L1–L3) | Levels and chapters are easy to cite. E2EESA's profiles need equally citable IDs. |
| **NIST (CSF 2.0, SP 800 series)** | US federal framework and guidance | No NIST-specific brand guide found; US federal sites build on USWDS tokens ([USWDS colour tokens](https://designsystem.digital.gov/design-tokens/color/overview/)) | USWDS ships Public Sans, OFL ([Public Sans](https://public-sans.digital.gov)) | Neutral, governmental, audience-specific quick starts | Authority comes from consistency and plain structure, not ornament. |
| **IETF (MLS, RFC 9420)** | Internet standards; MLS for group E2EE | Logo is a registered mark licensed by the IETF Trust; derivatives rarely allowed ([IETF Trust guidelines](https://trustee.ietf.org/assets/licenses/trademark-usage-guidelines/)) | RFCs famous for plain monospaced text; since the RFC format framework, also HTML/PDF ([RFC 7990](https://www.rfc-editor.org/rfc/rfc7990)) | Terse, exact, keyword-driven (BCP 14) | Borrow the precision, not the austerity; never borrow the IETF name or marks. |
| **FIDO Alliance** | Authentication specs, passkeys, certification | Gold Yellow, Teal, Dark Blue ([FIDO Logo Usage Guidelines, 2024](https://fidoalliance.org/wp-content/uploads/2024/04/FIDO-Logo-Usage-Guidelines.pdf)) | Lato Black / Regular (same source) | Consumer-friendly icon (passkey) plus "FIDO Certified" marks for conformance ([FIDO legal](https://fidoalliance.org/overview/legal/)) | A certification mark is a promise. E2EESA has no certification programme and must not look like it does. |
| **CIS Benchmarks** | Consensus configuration guidelines; 100+ benchmarks, 25+ vendor families | Not confirmed in research | Not confirmed | "Community consensus" is the headline differentiator ([CIS consensus process](https://www.cisecurity.org/insights/blog/the-cis-benchmarks-community-consensus-process); [overview](https://cisecurity.org/cis-benchmarks-overview)) | Process transparency is a brand asset; E2EESA's equivalent is reviewed PRs and ADRs. |
| **Common Criteria (ISO/IEC 15408)** | International certification scheme; EAL1–7, Protection Profiles | Not confirmed (portal is document-led) | Document-led | Formal, institutional; EALs widely misread as "more secure" ([Wikipedia](https://www.wikipedia.org/wiki/ISO_15408)) | Show what a level *means*. Avoid seals and gold-badge iconography. |
| **NIST/USWDS-style gov design** | Reference for accessible public-interest design | Token-based, limited custom colours | Public Sans (OFL) | Plain language, accessibility first | Accessibility as a default, not a feature. |

**Patterns.** Blues dominate (trust, institutions). Seals, shields and certification badges are common. Most standards bodies present as either austere documents (IETF, CC) or community projects (OWASP, CIS).

**Ownable gap.** A standard that looks like a *well-made reference book*: warm paper, indigo ink, a single brass accent for rules and numerals, a serif for authority and a sans for plain-language explanation. Exact like an RFC, readable like a good field guide, and visibly not a certification badge.

---

## 4. Clichés to avoid (with evidence)

| Cliché | Why it is wrong for E2EESA | Evidence |
|---|---|---|
| **Padlocks and green locks** | A padlock signals "secure" without scope, the opposite of E2EESA's claim model. Google found 89% of surveyed users had misconceptions about the browser padlock; browsers have moved away from it. The sibling Suite's README explicitly rejects "green-lock overclaims". | [Google Research: user perceptions of the padlock](https://research.google/pubs/it-builds-trust-with-the-customers-exploring-user-perceptions-of-the-padlock-icon-in-browser-ui/); [Troy Hunt, "The padlock icon must die"](https://troyhunt.com/padlock-icon-must-die); Suite `README.md` |
| **Hooded hackers** | Fear imagery; the Hewlett Foundation funded an open challenge because these images mislead. | [Hewlett Foundation, "The sorry state of cybersecurity imagery"](https://hewlett.org/?p=11406751); [OpenIDEO Cybersecurity Visuals](https://www.openideo.com/challenge-briefs/cybersecurity-visuals); [Berkeley CLTC CyberVisuals](https://cltc.berkeley.edu/cybervisuals/about/) |
| **Matrix code, binary, glowing circuits** | Says "technology", not "architecture"; unreadable and inaccessible. | same as above; [The Register on the challenge](https://www.theregister.com/2019/10/28/cybersecurity_stock_image_challenge/) |
| **Dark neon / cyberpunk** | Signals a hacker subculture rather than a public reference; reduces readability for long documents. | Brief requirement; audience reads for hours |
| **Seals, rosettes, "certified" ribbons** | Implies a certification programme that does not exist. | `README.md`: publication "does not certify any product" |
| **Green as "secure"** | Red/green pairs fail for many colour-blind readers, and green-as-safe repeats the padlock overclaim. Green is kept only as a semantic "conformant" colour, always with a label and icon. | [NCBI review](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12385717/) |

---

## 5. Name, trademark and cultural checks

| Check | Finding | Action |
|---|---|---|
| **"End-to-End Everywhere"** exact phrase | A web search for the exact phrase returned only generic E2EE material, with no product or mark using it. | Low collision risk on the web. **USPTO search not performed** (the USPTO's search system was not reachable from this environment); recommend a formal clearance search before any trademark filing. |
| **Association with EFF's "HTTPS Everywhere"** | EFF's browser extension (2010–2023) carried the "… Everywhere" pattern; it entered maintenance in 2022 and was sunset in January 2023 ([EFF](https://www.eff.org/deeplinks/2021/09/https-actually-everywhere); [Wikipedia](https://en.wikipedia.org/wiki/HTTPS_Everywhere)). | A positive association, but never use EFF marks or imply affiliation. |
| **"E2EESA"** acronym | No existing definition found ([search: acronym lists](https://en.wikipedia.org/wiki/List_of_acronyms:_E)). Contains "ESA", strongly associated with the European Space Agency ([ESA disambiguation](https://en.wikipedia.org/wiki/ESA_(disambiguation))). | Always set as one token "E2EESA", never "E2E ESA". Spell out on first use. |
| **Pronunciation** | "E-two-E-E-S-A" is long when spoken. | Say "the E2EE Standard" or "E-two-double-E-S-A" in talks; write E2EESA. |
| **Other languages** | Spanish/Portuguese "esa" = "that" (demonstrative); harmless. No negative meanings found for "everywhere" translations used in the UI. | None. |
| **Third-party marks in copy** | IETF, OWASP, FIDO and NIST names/logos are protected; IETF prohibits use implying endorsement ([IETF Trust](https://trustee.ietf.org/about/faq)); FIDO press terms likewise ([FIDO](https://fidoalliance.org/fido-logo-trademark-usage-agreement-for-press-and-educational-purposes/)). | Cite standards by name and number only; never show their logos in a way that implies endorsement. |
| **Colour connotations** | Blue reads as trust and authority in Western markets and as quality in Japan/Korea; red signals danger in the West and luck in China ([Wikipedia: colour symbolism](https://EN.wikipedia.com/wiki/Color_symbolism); [UK DIT exporters' guide](https://ukti.blog.gov.uk/2015/09/15/choosing-your-colours-what-exporters-need-to-know)). Brass/ochre is neutral-positive (craft, measurement). | Indigo primary is safe internationally; red reserved for "nonconformant" with text labels. |
| **Sector rules** | No campaign, medical or financial claims. The relevant rule is truthfulness: no claim of certification, review or endorsement without evidence. Accessibility: aim at WCAG 2.2 AA. | Built into voice rules. |

---

## 6. Visual reference: why brass and indigo

Historic physical standards were literal reference objects: the 1855 Imperial Standard Yard was defined by gold plugs in a bronze bar, with parliamentary copies sent to cities, and public brass standards of length are still set into Trafalgar Square ([Science Museum Group, bronze yard standards](https://collection.sciencemuseumgroup.org.uk/objects/co57818/bronze-end-standard-yard-measure-no-69-with-wooden-case-agate-plugs-and-gold-centre-plug); [Atlas Obscura, Trafalgar Square standards](https://atlasobscura.com/places/trafalgar-square-imperial-measurements)). A standard is something you hold your own work up against. That gives E2EESA an imagery language — machined brass, enamel, ruled paper, cabinets of reference pieces — that means "measure" without any padlock, and that photographs warmly in daylight instead of glowing in the dark.

---

## 7. Strategic insight

E2EESA's audience does not need to be told that encryption is important; they need to know exactly what a claim covers. In a category full of padlocks, seals and neon, the most credible thing a security standard can look like is a **well-made reference work**: indigo ink on warm paper, a brass rule for structure, a serif voice for authority and a sans voice for plain explanation. The brand's job is to make *scope* visible (the bracket in the mark is the boundary of a claim) and to be scrupulously honest about stage: 1.0.0 published, independent review pending, no certification. Everything in the book follows from one idea: **a claim is only as good as its brackets.**

---

## Sources

- Repository files: `README.md`, `AGENTS.md`, `INDEPENDENT-REVIEW-PENDING.md`, `CONTRIBUTING.md`, `SECURITY.md`, `VERSION`, `spec/README.md`, `spec/security-properties.md`, `profiles/catalog.json`, `registry/external-standards.json`, `security/e2eesa-status.json`, `review/`, `website/index.html`, `website/app.js`, `website/styles.css`, `website/icon.svg`.
- RFC 9420 MLS: https://www.rfc-editor.org/info/rfc9420 · RFC 9750: https://rfc-editor.org/rfc/rfc9750 · RFC 8174: https://rfc-editor.org/rfc/rfc8174 · RFC 7990: https://www.rfc-editor.org/rfc/rfc7990
- IETF E2EE definition draft: https://datatracker.ietf.org/doc/draft-knodel-e2ee-definition/00/
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/ · https://github.com/OWASP/ASVS · OWASP branding: https://owasp.org/www-policy/operational/branding · https://wiki.owasp.org/images/0/06/OWASP_Sig_Rec.pdf · https://wiki.owasp.org/index.php/Marketing/Resources
- NIST CSF 2.0: https://www.nist.gov/news-events/news/2024/02/nist-releases-version-20-landmark-cybersecurity-framework
- USWDS colour tokens: https://designsystem.digital.gov/design-tokens/color/overview/ · Public Sans: https://public-sans.digital.gov
- FIDO Alliance: https://fidoalliance.org/wp-content/uploads/2024/04/FIDO-Logo-Usage-Guidelines.pdf · https://fidoalliance.org/overview/legal/ · https://fidoalliance.org/fido-logo-trademark-usage-agreement-for-press-and-educational-purposes/
- CIS Benchmarks: https://www.cisecurity.org/insights/blog/the-cis-benchmarks-community-consensus-process · https://cisecurity.org/cis-benchmarks-overview
- Common Criteria: https://www.wikipedia.org/wiki/ISO_15408 · https://www.commoncriteriaportal.org/files/ccfiles/CC2022PART5R1.pdf
- IETF Trust: https://trustee.ietf.org/assets/licenses/trademark-usage-guidelines/ · https://trustee.ietf.org/about/faq
- Pew Research Center: https://www.pewresearch.org/internet/2023/10/18/how-americans-view-data-privacy/ · https://www.pewresearch.org/internet/issue/data-privacy/
- Encryption adoption: https://darkreading.com/cyber-risk/symantec-survey-finds-rapid-adoption-of-encryption-by-enterprises-coupled-with-growing-pains · https://www.scworld.com/news/encryption-critical-for-gdpr-but-many-deterred-by-complexity
- Padlock research: https://research.google/pubs/it-builds-trust-with-the-customers-exploring-user-perceptions-of-the-padlock-icon-in-browser-ui/ · https://troyhunt.com/padlock-icon-must-die
- Cybersecurity imagery: https://hewlett.org/?p=11406751 · https://www.openideo.com/challenge-briefs/cybersecurity-visuals · https://cltc.berkeley.edu/cybervisuals/about/ · https://www.theregister.com/2019/10/28/cybersecurity_stock_image_challenge/
- Colour vision: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12385717/ · https://pubmed.ncbi.nlm.nih.gov/22472762/
- Colour symbolism: https://EN.wikipedia.com/wiki/Color_symbolism · https://ukti.blog.gov.uk/2015/09/15/choosing-your-colours-what-exporters-need-to-know
- HTTPS Everywhere: https://www.eff.org/deeplinks/2021/09/https-actually-everywhere · https://en.wikipedia.org/wiki/HTTPS_Everywhere
- ESA: https://en.wikipedia.org/wiki/ESA_(disambiguation) · E2EE wiki: https://en.wikipedia.com/wiki/End-to-end_encrypted
- Physical standards: https://collection.sciencemuseumgroup.org.uk/objects/co57818/bronze-end-standard-yard-measure-no-69-with-wooden-case-agate-plugs-and-gold-centre-plug · https://atlasobscura.com/places/trafalgar-square-imperial-measurements
- Fonts: Source Serif 4 https://en.wikipedia.org/wiki/Source_Serif_4 · Source Sans https://Www.wikipedia.org/wiki/Source_Sans · Source Code Pro https://fontsource.org/fonts/source-code-pro/about · OFL https://openfontlicense.org/ofl-fonts/
