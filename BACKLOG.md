# Framework Backlog

> Role: Living document capturing prioritized recommendations from SUGGEST
> mode diagnostics. Refreshed each time SUGGEST mode runs. Items are removed
> when completed or superseded. Dates track when each recommendation was
> first surfaced.

Last diagnostic: 2026-10-31 (69 analyses, 32 patterns, 43 principle sources, 8 instruments, 18 SAMPLE runs)

Items carried over from earlier diagnostics keep their original dates. Items
marked "not re-audited" were not re-checked on 2026-10-31.

---

## Immediate priority

### 1. Test Axioms 1, 2, 4, and 6 — zero challenging or complicating evidence (2026-03-13, updated 2026-10-31)
SOURCE: Evidence balance (Step 3)
Axioms 1 (layers simultaneous), 2 (layers reinforce), 4 (consistent
mechanisms), and 6 (language first) have only supporting evidence — no
challenges, no complicates (approximate: counted from AXIOMS and
RELATIONSHIP tags in evidence/; unchanged for 1, 2 and 6 since March). If
no evidence could complicate them, they are beliefs not analytical tools
(IC-1). Axiom 6 is the most testable: material where power shifted without
preceding language change would challenge it. Axiom 1: a genuinely
single-layer system. Axiom 2: control at one layer undermining another.
ACTION: Deliberately analyze material where these axioms are likely to
fail. Candidate for Axiom 6: a military coup or natural disaster response
where force preceded framing.

### 2. Source additional Position 2 / Position 3 testimony (2026-03-06, updated 2026-03-13) — not re-audited
SOURCE: Coverage gaps (Step 7)
Three Position 2 sources extracted: Terkel *Working* (workplace, 8 principles),
Desmond *Evicted* (housing, 7 principles), and Ehrenreich *Nickel and Dimed*
(low-wage service work, 6 principles). All three produced IC-1 flags for
Axioms 9 and 10 from below — three independent domains now confirm the
complication. Position 3 remains at 1 source (Fanon only).
ACTION: Extract Ai Weiwei memoir (Position 2/3, non-Western, Surveillance
layer). For Position 3: consider Alinsky *Rules for Radicals* or Guevara
*Guerrilla Warfare* as tactical-revolutionary perspectives.

### 2a. Red team #5 (2026-10-31)
SOURCE: Red team timing (Step 1), Hegemonic context gaps (Step 8)
Last red team 2026-03-30; four analyses since, so not overdue by the
10-analysis rule, but roughly seven months old. Check the national
security state context concentration (38/69, 55%), the news-article share
(35/69, 51%), and the growing environment and energy slice.

---

## Short-term

### 3. Increase adversarial input rate to 20% (2026-03-09, updated 2026-10-31)
SOURCE: Selection bias (Step 2)
8/69 (12%), down from 7/41 (17%) in March and below the 20% threshold.
Continue including null-case-likely inputs in future analyses. A
producer-country (smallholder or exporting-government) account of the EU
Deforestation Regulation would test the null case of the 2026-10-31
analysis. Candidates: municipal utility rate filing,
scientific instrument calibration paper, routine corporate earnings call.

### 4. Run SAMPLE and rebalance the pool (2026-03-12, updated 2026-10-31)
SOURCE: Calibration (Step 2)
18 samples; last run 2026-04-10. Accepted 10, plausible 6, rejected 2: the
accepted-only rate is 56% and accepted-plus-plausible is 89%. The methodology
states a 30-60% band while the viewer tooltip states no upper bound, and the
definition of "null case rate" is unspecified; resolve that first. The pool itself is overweighted toward null-case-likely
categories. Add 3-4 entries in categories where power dynamics are more
likely (government press releases, corporate announcements, think tank
policy papers) to bring the expected null rate closer to 50%.

### 5. Address geographic concentration (~80% US-focused) (2026-03-06, updated 2026-03-13) — not re-audited
SOURCE: Coverage gaps (Step 7), Selection bias (Step 2)
~80% US-focused corpus. The framework claims universal mechanisms (Axiom 4)
but has tested them almost entirely in US material. Non-Western perspectives
underrepresented in both analyses and extractions.
ACTION: Extract Mbembe *Necropolitics* (Africa, Physical & Coercive from
below, Position 3 perspective). Likely corroborates Economy of Violence,
Constitutive Violence, Boomerang. Alternative: Samir Amin (dependency
theory, Economic layer, Global South). Also: analyse material from Le Monde
Diplomatique, The Wire India, or Al Jazeera Arabic edition. Let SAMPLE mode
surface non-anglophone outlets organically.

### 6. Build Surveillance layer instrument (2026-03-09, updated 2026-10-31)
SOURCE: Instrument gaps (Step 6), Layer coverage (Step 7)
Surveillance & Information is still the least-represented primary layer
(12/69 analyses on 2026-10-31, though the most common secondary at 21). Four proposed instruments remain partial:
- Racializing Surveillance Detection Protocol — needs Benjamin, Eubanks, Noble
- Critical Biometric Consciousness Checklist — needs engineering sources
- Domestic Covert Action Technique Taxonomy — needs post-1971 sources
- Kleptocratic Infrastructure Detection — needs Burgis, Bullough, OCCRP
ACTION: Extract Benjamin (*Race After Technology*) — advances the Protocol
AND addresses the Surveillance layer gap simultaneously.

### 7. Review PRELIMINARY patterns — threshold scaling (2026-03-06, updated 2026-10-31)
SOURCE: Pattern gaps (Step 4), Red team 2 (2026-03-12), Pattern review (2026-03-13)
10 patterns at PRELIMINARY on 2026-10-31 (31% of 32); 12 at the March review.
Fewest sources: Three Phases of Cultural Resistance (2), Categorical Blindness
(2), Temporal Control (3), Compression Through Destruction (3). Economy of
Violence is still PRELIMINARY (5 sources), so its flagged retirement and
Categorical Blindness's flagged merger have not been actioned. Pattern review completed
2026-03-13:
- **Flagged for retirement**: Economy of Violence (2 obs + counter-evidence,
  only Machiavelli; needs Kalyvas or retire after analysis #50)
- **Flagged for merger**: Categorical Blindness (2 obs + counter-evidence,
  self-identified as possible Axiom 8 + Division of Learning extension)
- **Near SUPPORTED threshold**: Ideological Judo (6 obs, 9%), Moral
  Infrastructure (6 obs, 9%) — both need ratio above 10%
- **Well-observed but ratio-limited**: Relay Class (5), Boomerang (5),
  Middle Stratum Trap (4-5), Dispossession Cycle (5) — broad layers make
  the 10% ratio threshold hard to reach
- **Threshold scaling issue**: the min_ratio=10% penalizes broad-layer
  patterns. Consider adjusting when corpus exceeds 80 sources.

### 8. Extension discipline for pattern variants (2026-03-12) — not re-audited
SOURCE: Red team 2 (2026-03-12)
New pattern extensions (Anticipatory Obedience to inter-state, Relay Class
to voluntary alliance subordination) must include explicit falsification
conditions specific to the extension. Consider adding a
`falsification_condition` field to pattern variant records in patterns.yaml.

### 9. Church Committee broader extraction (2026-03-09) — not re-audited
SOURCE: Extract gaps (Step 5)
CIA domestic activities chapters would test The Boomerang in a second
institutional context (currently only FBI). Domestic intelligence chapter
strengthens Targeting Gradient and Structural Demand for Covert Action.
AVAILABILITY: AARC Library (permanent link).

### 15. Reduce hegemonic-context and source-type concentration (2026-10-31)
SOURCE: Hegemonic context gaps (Step 8), Coverage gaps (Step 7)
National security state tags 38/69 analyses (55%, over the 50% flag
threshold); news articles are 35/69 sources (51%). Lowest-tagged contexts:
meritocracy (1), wage labour (1), growth imperative (3), property rights (4).
ACTION: Prefer non-news source types (government documents, trade press,
data sets) and material that brings meritocracy, wage labour and growth
imperative into view.

### 16. Fix hegemonic-context tag IDs (2026-10-31)
SOURCE: Hegemonic context gaps (Step 8)
Two analyses in data/analyses.yaml use `liberal_democracy`, which is not an
ID in data/config.yaml (the ID is `western_liberal_democracy`). Tests pass,
so validation does not catch it.
ACTION: Correct the tags and add a test that every hegemonic_contexts value
exists in config.yaml (IC-6). A `fix:` commit.

### 17. Project 2025 remaining chapters (2026-10-31)
SOURCE: Extract gaps (Step 5)
sources/INDEX.md records 10 chapters extracted, 10 future candidates and 11
not selected; principles/INDEX.md records 20 of 30 chapters scanned. The
earlier Completed entry says all 10 remaining chapters were scanned; the
records disagree and should be reconciled before extracting. Availability
was not checked.

---

## Longer-term

### 10. YAML migration integrity check (2026-03-12) — not re-audited
SOURCE: Red team 2 (2026-03-12)
Verify that pattern notes and variant annotations survived the markdown-to-YAML
migration intact. Confirm no analytical nuance was lost in computed fields.
Spot-check 5 patterns' observed_in entries against original analysis files.

### 11. Contemporary circumvention successes (2026-03-06) — not re-audited
SOURCE: Circumventions audit
Circumvention documentation skews toward failure modes and historical
examples. Deliberately source measured-success cases:
- Victorious labor organizing campaigns (2020-present)
- Successful antitrust enforcement outcomes
- Effective ballot initiatives / electoral shifts

### 12. Comparative international analysis track (2026-03-06) — not re-audited
SOURCE: Selection bias (Step 2)
Run parallel analyses on same domains from different geopolitical
positions (e.g., Iran conflict: Guardian + Al Jazeera + IRGC statements;
corporate capture: US antitrust + EU competition law + Chinese state
capacity). Would test whether patterns hold cross-nationally.

### 13. Longitudinal case study (2026-03-06) — not re-audited
SOURCE: Red team observation
Most analyses are synchronic (snapshot). A diachronic case study
(same institution across 50 years) would test whether patterns thought
to be structural are actually contingent on specific historical
conjunctions. Candidate: US telecommunications regulation 1970-2020
(tests Capture Pipeline, Formal Transformation/Structural Continuity,
Peacetime Ratchet across the AT&T breakup and reconsolidation cycle).

### 14. Disaggregate Structural Demand for Propaganda (2026-03-06, updated 2026-03-09) — not re-audited
SOURCE: Pattern gaps (Step 4)
This pattern conflates supply-side (ruling demand for propaganda
production) with demand-side (subordinate psychological need for
coherent narrative). These may be distinct mechanisms. Now at 3/70
sources — PRELIMINARY. The Atlantic "gullicism" essay corroborated
the demand side; supply side still needs independent corroboration.

---

## Completed

### Ehrenreich extraction — completed 2026-03-13
Extracted *Nickel and Dimed* — third Position 2 source, 6 principles.
Third independent domain (low-wage service work) confirming Axioms 9
and 10 complications from below.

### NCSL adversarial analysis — completed 2026-03-13
Youth soccer board meeting — null case accepted at HIGH. Adversarial
ratio now 7/41 (17%).

### PRELIMINARY pattern review — completed 2026-03-13
Full review of 12 PRELIMINARY patterns. Economy of Violence flagged
for retirement, Categorical Blindness flagged for merger, threshold
scaling concern documented. Build pipeline bug fixed (+165 edges).

### SAMPLE escalations — completed 2026-03-13
All three escalations acted on: DW Swiss broadcasting (Democracy-Oligarchy
Coexistence inverse variant, Peacetime Ratchet extension); Haaretz/Iran
(acted on via Reuters wire story analysis); RAND Medicaid (analyzed).

### Axioms 4 and 7 adversarial tests — completed 2026-03-12
Axiom 7 tested via NTSB DCA investigation (first challenge — stated purpose
matches actual function at institution level). Axiom 4 tested via AI
deepfakes in elections (first evidence — mechanism has clear structural
parallels; supported). Both adversarial inputs. See analyses.

### Position 2 testimony (Terkel, Desmond) — completed 2026-03-12
Extracted Terkel *Working* (8 principles) and Desmond *Evicted* (7
principles) — first two Position 2 sources. Both produced IC-1 flags
for Axioms 9 and 10 from below.

### Red team #2 — completed 2026-03-12
Second self-examination (IC-3). Confirmation bias risk downgraded HIGH →
MEDIUM. Key findings: null case never won organically, Axiom 4 untested,
Axiom 7 unchallenged, position 2 still absent, pattern extensions risk
unfalsifiability. See `evidence/2026-03-12-red-team-second-self-examination.md`.

### Backlog #3: Reach SAMPLE calibration threshold — completed 2026-03-12
5 samples reached. Calibration null case rate: 80% (above 70% target —
pool rebalance recommended). Delta: +27pp vs analysis rate, confirming
positive selection bias in analysis diet.

### Backlog #1 (original): File unfiled counter-evidence entries — completed 2026-03-09
Filed Fanon/Economy of Violence perspective asymmetry (complicates Axiom 9)
and propaganda demand symmetry (complicates Axioms 5, 9). Added
counter-evidence filing check to methodology.md to prevent recurrence.

### Backlog #1 (Browne): File Browne IC-1 evidence entries — completed 2026-03-06
Filed Axiom 3 (forced visibility, 6th complication), Axiom 8 (constitutive
absence, new entry), Axiom 10 (dark sousveillance, 5th item). Commit
`f8db6c80`.

### Backlog #6: Project 2025 remaining chapters — completed 2026-03-08
All 10 chapters scanned (Option C). Produced 2 new principles (P7: Tax
Architecture as Structural Lock-In, P8: Financial Sovereignty Withdrawal).
Key finding: identical capture template across all domains confirms Capture
Pipeline as architectural feature.
