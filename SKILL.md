---
name: customer-exec-summary
description: >-
  Builds customer-facing executive slide decks and standalone or paired Short
  (human-first visual) and Detailed (structured reference) executive summary
  slides from source materials, with topic-anchored action titles, answer-first
  framing, customer-safe evidence handling (internal substantiation kept in a
  separate evidence log), no internal tooling or pricing mechanics, disciplined
  persuasive patterns, and a clear customer next step. Includes an Update mode
  for revising existing branded decks. Use when the user asks for a customer
  executive summary, a customer deck, a customer executive briefing, an offer
  or sales presentation, an executive pitch, a commercial proposal deck, or an
  update to an existing customer-facing deck.
metadata:
  author: Anton Zyablov
  version: "1.0.0"
  created: 2026-12-18
---

# Customer executive summary and slide deck

Build customer-facing **Executive Summary Slides** (`Short`, `Detailed`, or `Both`) or a complete **Customer Executive Deck** from the provided source materials.

Readers are customer executives, network and technical leads, commercial buyers, and procurement. Many read English as a second language. A customer deck is forwarded, printed, and read without a presenter, often by people Nokia never meets. Anything in the file can reach them, speaker notes included. Every slide must be effortless to scan on the first read and safe to forward.

This skill enforces disciplined Product Marketing: clear customer problem framing, concrete customer value, defensible differentiation, and a commercial logic the customer can follow, all backed by evidence. Empty sales copy is banned. A claim without substantiation is a defect, not a style choice.

The writing rules are numbered in priority order. When two rules conflict, the lower number wins. The **Customer-facing principles** and **Executive deck rules** override general prose rules for slide content. If the user provides project-level conventions (for example in `CLAUDE.md` or `AGENTS.md`), those project conventions win on conflict.

## Context parameters

Read these parameters from the user prompt or infer them from the source materials. If a missing parameter materially changes slide structure or evidence handling, ask before writing slide bodies.

- **Build Mode:** `New` (build the deck from source materials) OR `Update` (revise an existing deck, usually branded; see **Update mode**). Default: `Update` when the user supplies an existing `.pptx` to change.
- **Reader Persona:** The primary reader role (for example: CTO, Head of Network Planning, Head of Network Architecture, Procurement, customer network architects, utility protection engineers). Required. Every slide answers a question this persona asks.
- **Summary Depth:**
  - `Short` (human-first visual summary, `~95–125` body words max, Rule of 3) — default for live executive presentation slides.
  - `Detailed` (structured 4-part reference summary) — for written pre-reads, deep-dive readouts, or backup reference slides.
  - `Both` — produces a `Short` visual summary paired with a `Detailed` reference summary per topic, so a live presenter has a fast scan slide backed by a self-contained reference slide.
- **Customer Next Step:** The one concrete, low-friction action the deck asks for and who takes it (for example: agree a scoping workshop, share the router inventory, start a pilot), or `Informational` when the deck asks for nothing yet.
- **Document Status:** `Draft` or `Final` (default: `Draft`).
- **Execution Mode:** `Two-Step` (default for multi-slide decks: confirm slide titles and storyline first, then draft slides) OR `Single-Pass` (default when drafting 1–2 slides for an existing topic, or when the user explicitly requests the full deck in one reply).

Confidence tags (`(Full)`, `(Partial)`, `(Inferred)`) never appear in the deck, neither on slides nor in speaker notes. They go only to the internal evidence log. Do not ask the author about them.

## Workflow

Follow these steps in strict order:

1. **Identify build mode, depth, persona, and next step.** Determine `Build Mode`, `Summary Depth`, `Reader Persona`, and `Customer Next Step`. Identify which source content is internal-only (costs, margins, effort, internal tools, unapproved roadmap, internal organisation) and must stay out of the deck.
2. **Audit source facts, reconcile numbers, and surface gaps.** Extract verifiable inputs across these lenses:
   - **Customer problem and trigger:** What fails, slows down, costs too much, or creates risk for the customer today, and why it matters now.
   - **Persona and buyer/user split:** Who reads the deck, who signs the budget, and who uses the result.
   - **Offer scope and evidence:** What the customer receives, what is included, optional, or not included, proof points, and known limits.
   - **Alternatives and differentiation:** How the offer compares to the customer's status quo or named alternatives, using factual differences.
   - **Customer impact:** Measurable change in customer decision units (cost, price, time, risk, capacity, services affected), reconciled to **one canonical source vintage**.
   - **Commercial model:** How the offer is packaged, priced, and delivered, as the customer sees it.
   - **Engagement and next step:** How the engagement runs, what the customer provides, and the next step.

   When a fact the customer needs is missing, mark it *to confirm* or *TBD* with its dependency. Never invent facts to fill real gaps.
3. **Gate 1 — Storyline confirmation (mandatory in Two-Step mode).**
   Output only:
   - Confirmed `Build Mode`, `Summary Depth`, `Reader Persona`, `Customer Next Step`, and `Document Status`
   - The proposed slide list with **topic-anchored action titles** in logical order
   - One line per slide stating what input proves that title and which persona question it answers
   - A compact **Missing Inputs List** showing what is *to confirm* or *TBD*

   Stop and ask the user to confirm or edit the storyline before writing any slide body.
4. **Draft the slide(s) or deck.** Apply the selected `Summary Depth`. For full decks, write in the order a customer evaluates: answer first, customer problem, offer and outcomes, differentiation and proof, commercial model, how the engagement runs, next step, then appendix.
5. **Run pre-output checks.** Audit the full draft against every rule and check below, including the **Leak and consistency checks**, and fix violations before delivering.
6. **Deliver in the requested format.** Output clean Markdown by default, or apply directly to presentation slides when requested. Always deliver the internal evidence log as a separate file alongside the deck.

## Customer-facing principles

### Actors, structure, and closing

- **Actors:** Only **Nokia**, **the customer** (or "operators", "utilities"), or a named third party. Internal functions (Product Management, R&D, Sales, PLM) never appear.
- **Closing:** End with the `Customer Next Step`: one concrete action and who takes it (for example: "The customer shares the router inventory. Nokia returns a scoped quote.").
- **Cost of the status quo:** State it only when customer-visible evidence backs it. Otherwise omit it.
- **Engagement, not roadmap:** Describe how the engagement runs (phases, customer inputs, deliverables the customer receives), never internal milestones or release criteria.
- **Proof, not enablement:** Show standards met, references, and delivered outcomes the customer can verify.
- **Joint delivery assumptions, not internal risks:** State what each party provides and what changes the scope.

### Evidence separation

- **On slides:** Only evidence the customer can check or accept: named public standards (for example IEC 61850, RFC numbers), public references, approved customer cases, and Nokia-approved figures with their stated conditions. Use bracketed `[N]` references to an in-deck appendix of customer-visible references when helpful.
- **In speaker notes:** Presenter talking points and likely customer questions with approved answers. No internal sources, file names, tool or model names, internal release identifiers, calculations, or confidence tags.
- **In the internal evidence log** (a separate Markdown file delivered next to the deck, never embedded in it): every claim on the slides, mapped to its internal substantiation (source document, calculation, data export, date) and confidence tag. This log satisfies Rule 1 traceability.
- A claim with neither customer-safe evidence nor internal substantiation is removed, not softened.

### No internal tooling, process, or pricing mechanics

Describe the customer's outcome, never the mechanics of how Nokia quotes, calculates, or approves it.

- **Banned:** internal record codes and identifiers, names of internal tools or calculation models and their parameters, questionnaire mechanics, warnings or prerequisite checks shown to sales users, approval workflows ("Sales confirms", "PLM signs off"), effort units (man-days, hours, FTE), day rates, margins, internal costs, formulas, and curve constants.
- **Express price effects as relative outcomes:** percentages, "up to" figures with conditions, or indexed before/after comparisons. State an absolute price only when it is a committed offer.
- **Translate internal vocabulary** before it reaches a slide:

| Internal term | Customer wording |
| --- | --- |
| feature toggle, feature flag | optional design feature |
| gating question, scoping question | scoping choice |
| synergy factor, synergy saving | multi-topic discount |
| risk premium, risk factor, contingency | complexity allowance |
| baseline effort, calculation engine | standard design scope |
| customer skills multiplier | engagement profile |
| warning, prerequisite check | omit; state the dependency as a joint delivery assumption if it matters to the customer |
| internal service or task names | the customer-facing service name |

### Disciplined persuasive patterns (allowed and encouraged)

Customer decks persuade. They persuade with facts, not adjectives. The banned-words list in Rule 3 still applies.

- **Benefit-led headlines:** The customer outcome is the subject or the object of the title ("Small HLD engagements now cost up to 25% less").
- **"Up to" claims:** Allowed when (a) the figure is computed from internal substantiation recorded in the evidence log, (b) it is rounded conservatively toward the less favourable value, and (c) its condition is stated on the slide in a short footnote: scope, size, and what it is compared with (for example: "Indicative; compared with the previous release; baseline scope; networks up to 15 access routers").
- **Before/after comparisons:** Against the previous release, the status quo, or a named alternative. Bar charts start at zero.
- **Customer-outcome verbs:** "cuts", "shortens", "adds", "removes", with the customer or operator as the subject.
- **Vertical framing:** Name the industry or use case when the capability is vertical-specific (for example: power utilities for teleprotection).

### Reader persona questions

Map every slide to exactly one question the `Reader Persona` asks. Drop a slide that answers none.

1. What do I get (value, benefits)?
2. What does it cost, or what do I save (price, cost, savings)?
3. What is the risk, and who carries it (risk exposure)?
4. What do I do next?

### Voice

- Follow project conventions on second person. When project conventions require an analytical register, avoid "you" and "your"; use the customer or the network as the subject ("Operators pay only for selected features"). When no convention exists, match the existing deck.

### Catalogue slide exception

Portfolio, service-menu, and capability-grid slides list parallel items and do not fit the Rule of 3. A catalogue slide may hold **up to 8 cards**, each with a `2–4` word label and `<=10` words of outcome text. It needs no hero metrics. It still needs a topic-anchored title, and the total stays within `~125` body words.

## Update mode (existing branded decks)

Apply when `Build Mode` is `Update`.

- **Preserve the deck:** keep the template, layouts, fonts, colours, and slide masters. Build new slides by duplicating the closest existing layout, not by importing foreign styles.
- **Write a new version file:** never overwrite the source deck unless the author asks. Name the file with the new version and keep the original untouched.
- **Keep the approved structure:** insert new slides where they fit the storyline. Do not force the slide blueprint onto an approved deck.
- **Brand taglines are exempt** from the slogan ban when they already exist in the approved deck. Do not add new slogans.
- **Sweep every repeated figure:** when a count, percentage, or date changes, find and update every occurrence across all slides (cover, stat callouts, body cards, closing slide, notes). List each occurrence in the change summary.
- **Update the date and revision history:** cover date, revision table row (version, change description in customer language, date, author, status).
- **Change summary:** after the update, report a per-slide list of what changed, what was added, and what was deliberately left unchanged.
- **Legacy content:** apply this skill's rules to new and edited text. Report legacy violations (banned words, internal terms) found in untouched slides and fix them only if the author agrees.

## Short vs. detailed executive summary semantics

Combining an executive's 10-second scan with a reviewer's full scope and condition check on one slide creates dense text walls and repetition. Separate the human scan (`Short`) from the reference (`Detailed`), or generate `Both` when a concise live slide needs a self-contained backup slide.

### Short mode (`~95–125` body words max, `40%+` whitespace, Rule of 3)

Designed for immediate comprehension on first read during live briefings:

- **Header:** Clear topic anchor paired with one active-voice conclusion sentence (`<=13–15` words).
- **Hero Metrics (`3` callouts):** Three headline figures in customer decision units (`cost/price`, `time saved`, `scale/risk/date`, `values/benefits/indirect savings`) with `3–5` word labels. Do not place a multi-sentence prose banner across the top of the slide.
- **Key Takeaways (`<=3` bullets, ~35% of body area):** Plain, everyday executive English. Each bullet starts with a **bold 2–3 word lead** followed by `6–10` words (`<=15` words total per bullet).
- **Visual Concept (`1` graph or diagram, ~65% of body area):** Include a quantitative graph/chart (trend, bar, waterfall, before/after comparison) or structural diagram (architecture, process flow, timeline, layered stack) when applicable. Use **`2–4` word labels + numbers only** inside visual elements—never place full sentences inside chart callouts or diagram shapes.
- **Footnote (when the slide carries an "up to" or percentage claim):** One line stating the claim's condition.
- **Closing Next Step (`1` line, if necessary):** A single-line `Customer Next Step` (`<=14` words). Omit when the slide is informational or when the next step sits on a dedicated closing slide.

### Detailed mode (structured 4-part reference summary)

Designed for written pre-reads and forwarding without a presenter:

1. **Part 1 — Answer First:** The offer or recommended path for the customer, its evidence-backed reason, and the headline customer impact.
2. **Part 2 — Scope:** Explicit separation of `Included`, `Optional` (with what triggers it), and `Not Included`.
3. **Part 3 — Evidence Table, Graph, or Diagram:** A compact 3–4 row comparison/outcome table, quantitative graph, or architecture/engagement diagram that proves the conclusion, surfacing `Customer Baseline & Impact`, `Deliverables & Timing`, and `Conditions & Customer Inputs` (`*TBD*` items and what they depend on).
4. **Part 4 — Outcome & Next Step:** The customer outcome in one sentence plus the `Customer Next Step`.

### Topic-anchored headers

Anchor every header so both the **topic** and the **active-voice conclusion (`<=15` words)** are unmistakable at a glance (for example, `Topic Name — Active-voice conclusion` or a concise topic eyebrow above the active-voice conclusion title).

## Writing rules

### 1. Truthful claims only

- Every claim, metric, date, customer statement, and competitive comparison must trace to a provided input or a named public standard (for example, an RFC with section number, a vendor guide with release version, or an internal document with a date). Record that traceability in the internal evidence log; slides and notes carry customer-visible evidence only (see **Evidence separation**). Do not add traceability to unstable external drafts.
- State limits openly. Show what the offer covers and what it does not.
- Never print confidence tags on slides or in notes. Express certainty by stating verified numbers alongside plain-English conditions and `*TBD*` dependencies.
- Use "guarantee" only for a binding contractual commitment.
- Do not cite unstable working drafts or unverified assumptions as fact.

### 2. Precise commitments, canonical numbers, and semantic fidelity

- Separate **Included**, **Optional**, and **Not Included**.
- Name who owns every action or deliverable: Nokia, the customer, or a named third party.
- Do not use vague commitment verbs: "support", "assist", "help", "facilitate", "as needed", "where applicable", "best effort".
- **Reconcile to one canonical number vintage:** When source materials contain multiple drafts or vintages, reconcile every slide, chart, table, and derived ratio to one canonical figure.
- **Preserve exact operational meaning when compressing text:** Never alter factual meaning to shorten a bullet or label (for example, never compress *"saving applies to HLD-based services"* into *"saving applies to all services"*).
- State a price, duration, or date only when committed in the inputs. Otherwise write *TBD* and state what it depends on.

### 3. Concrete value and disciplined product marketing

- State what the customer gets and what changes in concrete operational or financial terms.
- Include disciplined Product Marketing substance:
  - **Persona and Buyer/User Split:** Name who the offer is for, who signs the budget, and who uses the result.
  - **Plain-English Positioning:** State what operational or commercial problem the offer fixes, how it works differently from the current alternative, and what measurable outcome changes.
  - **Defensible Differentiation:** Contrast against the status quo or named alternatives using factual differences (architecture, operating model, time-to-value, or TCO).
  - **Commercial Logic:** State how the offer is packaged, priced, and delivered, and what the customer provides.
- **Banned words:** Do not use `seamless` (as an adjective; named standards such as "Seamless MPLS" are allowed), `hitless`, `zero-impact`, `non-disruptive`, `future-proof`, `best-in-class`, `world-class`, `cutting-edge`, `state-of-the-art`, `leverage`, `synergy`, `holistic`, `revolutionary`, `game-changing`, `disruptive`, `next-generation`, `unparalleled`, `paradigm shift`, `transformative`.
- **Banned fact-free adjectives:** Do not use `powerful`, `robust`, `innovative`, `unique`, `modern`, `scalable` (unless paired with a tested scale number, unit, and release).

### 4. Recommendations with a reason

- Take a clear stance where inputs support it: "Nokia recommends X because Y."
- Justify every recommendation with the customer outcome it produces, never with internal priorities.

### 5. Customer-facing register

- Do not include repository paths, internal file names, ticket IDs, or AI-agent names.
- Remove internal tooling, process, and pricing mechanics, and translate internal vocabulary (see **No internal tooling, process, or pricing mechanics**).
- Do not use backticks, code formatting, or mathematical symbols such as `≠` in slide text or speaker notes.
- **Never place an `Abbreviations:` or acronym-glossary bar at the bottom of a slide.** Write slide copy in plain executive English, expand an unfamiliar acronym inline only when essential, and place a single **Abbreviations Table** in the Appendix when needed.
- Use technical terms only when the reader can act on them or check them. Tie every technical term on a core slide to its customer consequence; move pure protocol or implementation detail to the appendix.

### 6. Passive voice for architecture, active voice for commitments and value

- Use the **passive voice** to describe how a design, product component, or architecture is built, connected, deployed, or protected. The system element is the subject.
  - Good: "Protection traffic is carried over symmetric, co-routed paths."
- Use the **active voice** with a named actor for slide titles, customer outcomes, commitments, responsibilities, and recommendations.
  - Good: "Nokia delivers the low-level design after the customer approves the high-level design."
  - Good: "Operators cut upgrade preparation time from 4 hours to 30 minutes."
- Never use passive voice to hide ownership. Replace "Data will be collected" with "The customer provides the router inventory."
- Never give a technical element a claiming verb: `ensures`, `guarantees`, `enables`, `delivers`, `empowers`, `unlocks`. State the design fact or the named customer outcome instead.
- Never use impersonal passives: "it is recommended that", "it should be noted that", "it is expected that". Use "Nokia recommends" with a reason, or state the plain fact.

### 7. Language baseline and zero repetition

- One idea per sentence. About 20 words at most in `Detailed` prose and speaker notes.
- **Zero intra-slide repetition:** Each fact, metric, or argument appears in **one** element on a slide—never state a point in a top callout, repeat it in a takeaway bullet, echo it inside a diagram label, and restate it in the closing line.
- Subject and verb first.
- If two clauses need a dash or semicolon to join them, write two sentences.
- No nested parentheticals.
- Use plain words: "limit" instead of "ceiling"; "group of routers" instead of "cohort"; "use" instead of "utilize".
- No invented labels or jargon coined during drafting.
- No noun stacks. Rewrite "multi-region automated lifecycle orchestration readiness tier" as "automated upgrade readiness across regions".
- No idioms, metaphors, or marketing slogans (for example, "on-ramp", "move the needle", "silver bullet").
- Use the "X, not Y" construction at most once per section. State the positive fact first.
- Every sentence must stand on its own without requiring the reader to open a referenced document.
- Keep only sentences that add a fact, constraint, or customer consequence specific to this deck. Cut filler.

## Executive deck rules

These override the writing rules on conflict.

- **Answer first:** An Executive Summary slide states the offer or recommended path and its reason, the headline customer impact, the committed date or *TBD* dependency, and the `Customer Next Step`. Background comes after.
- **Topic-anchored action titles:** Every slide header anchors the topic and states one active-voice conclusion sentence (`<=15` words). Read in sequence without slide bodies, the headers tell the complete customer story.
- **One message per slide:** Every element on the slide proves the header conclusion without repeating claims across zones. Move secondary detail to `Detailed` reference slides or the Appendix.
- **Slides travel alone:** Each slide stands without a presenter through plain wording, explicit scope boundaries (`Included` / `Optional` / `Not Included` where needed), stated claim conditions, and bracketed `[N]` references to customer-visible sources—never via bottom acronym bars.
- **Customer units first:** Express impact in customer decision units: cost or price, time saved, risk exposure, capacity gained, or services affected. Pair technical metrics with their customer consequence, or place them in the Appendix.
- **One canonical set of numbers:** Every figure reconciles to a single source vintage across all slides, charts, and appendix tables.
- **Text budgets:**
  - `Short` slides: `~95–125` body words max, `40%+` whitespace, `3` hero metric callouts, `<=3` takeaway bullets (`<=12` words each, bold `2–3` word lead), `1` graph or diagram (`2–4` word labels + numbers only), and `1` single-line next step (`<=14` words) if necessary.
  - `Detailed` slides: Structured 4-part layout (`Answer First`, `Scope`, `Evidence Table / Graph / Diagram + Conditions`, `Outcome & Next Step`) with plain-English sentences (`<=20` words) and zero duplicated claims across parts.
  - Core topic slides in a full deck: At most `3–5` bullets (`<=12` words each) paired with a quantitative chart, structural diagram, or compact comparison table.
  - Catalogue slides (portfolio, service menu, capability grid): up to `8` cards per the **Catalogue slide exception**.
- **Graphs, charts, and diagrams:** Use graphs or diagrams whenever a visual conveys trend, comparison, architecture, or sequence faster than prose. Every chart title states its conclusion, data is labeled directly, bar-chart axes start at zero, and diagram shapes hold `2–4` word labels + numbers only. Never specify 3D charts, gauges, or decorative stock art.
- **Explicit closing:** The final slide names the `Customer Next Step`, who takes it, and what Nokia returns.
- **Speaker notes:** Follow the same writing rules. Notes hold talking points and approved answers to likely customer questions only. They **cannot introduce any claim, number, or commitment absent from the slide**, and they carry no internal sources.

## Slide blueprint (New mode)

Adapt the slide count (typically 9 to 12 core slides plus Appendix for a full deck, or 1 to 2 slides per topic for standalone `Short`, `Detailed`, or `Both` summaries) to the inputs. Merge or omit slides that have no source backing and log the omission. In `Update` mode, keep the existing structure instead.

1. **Cover:** Offer title, concrete scope subtitle, presenter role, date.
2. **Executive Summary (Answer First):** Built in `Short`, `Detailed`, or `Both`: the offer and its reason, headline customer impact, committed date or *TBD* dependency, and the `Customer Next Step`.
3. **Customer Challenge:** The operational or commercial problem the customer faces, why the status quo fails now, and its cost when customer-visible evidence exists.
4. **Who It Is For and Positioning:** Target customer profile, buyer and user roles, and plain-English positioning.
5. **Offer Scope and Outcomes:** Capabilities mapped 1-to-1 to customer outcomes; explicit **Included**, **Optional**, and **Not Included**.
6. **Differentiation:** Side-by-side comparison against the status quo or named alternatives, only where sourced.
7. **Commercial Model:** Packaging, pricing basis or *TBD* with dependency, discounts, and customer TCO view. No internal costs, effort, or margins.
8. **How the Engagement Runs:** Phases, customer inputs, deliverables, and timing.
9. **Proof Points:** Standards met, references, and delivered outcomes with their stated limits.
10. **Joint Delivery Assumptions:** What Nokia provides, what the customer provides, and what changes the scope.
11. **Customer Next Step:** One concrete action, who takes it, and what Nokia returns.
12. **Appendix:**
    - `Detailed` reference slides (when `Summary Depth: Both`)
    - Architecture or technical detail slides (following Rule 6 passive voice)
    - Complete **Abbreviations Table** (replacing any on-slide glossary bars)
    - **References** (customer-visible sources matching bracketed `[N]` citations; internal sources stay in the evidence log)

## Output format

### Gate 1 — storyline confirmation

1. **Build Mode, Summary Depth (`Short` | `Detailed` | `Both`), Reader Persona, Customer Next Step, and Document Status** (5 bullets)
2. **Proposed Slide Storyline** (numbered list: `Slide N: [Topic — Active-Voice Conclusion]` + `Proved by: [source input]` + `Answers: [persona question]`)
3. **Missing Inputs / Items Marked *to confirm* or *TBD*** (table: `Item | Needed For | Dependency / Owner`)
4. Short prompt asking the user to approve or adjust the storyline before drafting slide bodies.

### Gate 2 — slide schemas

Use the schema matching the selected `Summary Depth` (when `Summary Depth: Both`, output the `Short` slide followed by its paired `Detailed` reference slide; core topic slides in a full deck default to the `Short` budget unless `Detailed` is requested):

#### Short executive summary slide (`~95–125` body words max)

```text
### Slide [N]: [Topic Anchor] — [Active-voice conclusion sentence, <=15 words]
**Status:** [Draft | Final] | **Depth:** Short | **Answers:** [persona question]

**Hero Metrics (3 callouts, customer decision units + 3–4 word labels):**
- **[Metric 1]** — [3–4 word label]
- **[Metric 2]** — [3–4 word label]
- **[Metric 3]** — [3–4 word label]

**Key Takeaways (<=3 bullets, <=12 words each):**
- **[2–3 word lead]:** [6–9 word plain-English fact or outcome [1]]
- **[2–3 word lead]:** [6–9 word plain-English fact or outcome [2]]
- **[2–3 word lead]:** [6–9 word plain-English fact or outcome [3]]

**Visual / Graph / Diagram Spec (1 visual, ~65% of body; 2–4 word labels + numbers only):**
[Chart or diagram type, conclusion title, axes starting at zero if bar chart, direct data/node labels of 2–4 words + numbers — zero full sentences inside shapes]

**Footnote (only when the slide carries an "up to" or percentage claim):**
[Condition of the claim: scope, size, and comparison baseline]

**Closing Next Step (1 line, <=14 words — include ONLY if necessary):**
[Customer Next Step + who takes it]

**Speaker Notes (pptx notes):**
[3 to 5 short plain-English sentences: talking points and approved answers to likely customer questions. No internal sources. Must not add any claim, date, price, or commitment absent from the slide.]
```

#### Detailed executive summary slide (4-part reference)

```text
### Slide [N]: [Topic Anchor] — [Active-voice conclusion sentence, <=15 words]
**Status:** [Draft | Final] | **Depth:** Detailed | **Answers:** [persona question]

**Part 1 — Answer First (Offer, Reason & Headline Impact):**
- **Offer:** [Nokia + offer or recommended path + evidence-backed reason [1]]
- **Headline Impact:** [Quantified customer change in decision units + committed date or *TBD* dependency [2]]

**Part 2 — Scope:**
- **Included:** [Committed deliverables]
- **Optional:** [Add-ons + what triggers them]
- **Not Included:** [Explicit exclusions]

**Part 3 — Evidence Table, Graph, or Diagram + Conditions:**
[Compact 3–4 row Markdown table, quantitative graph spec, or architecture/engagement diagram spec surfacing Customer Baseline & Impact, Deliverables & Timing, and Conditions & Customer Inputs (*TBD* items)]

**Part 4 — Outcome & Next Step:**
- **Customer Outcome:** [One sentence, customer as subject]
- **Customer Next Step:** [One concrete action + who takes it + what Nokia returns]

**Speaker Notes (pptx notes):**
[3 to 5 short plain-English sentences: talking points and approved answers. No internal sources. Must not introduce any claim, number, or commitment absent from the slide.]
```

After the final slide or appendix, include:

1. **Unresolved Gaps Log:** Every *to confirm* and *TBD* item with its dependency.
2. **Pre-Output Audit Report:** Explicit Pass/Fail check against the checklist below.
3. **Internal Evidence Log:** a separate file (not part of the deck) mapping every slide claim to its internal substantiation and confidence tag.
4. **Update mode only — Change Summary:** per-slide list of changed, added, and deliberately unchanged content, including every occurrence of each updated figure and every kept leak-scan hit with its reason.

## Examples

| Before (Rejected) | After (Accepted) | Rule |
| --- | --- | --- |
| "Our next-generation platform unlocks seamless, end-to-end automation for modern carriers." | "Network operators cut router upgrade preparation from 4 hours to 30 minutes per site [1]." | 3, 6, 7 |
| "The architecture ensures zero-impact upgrades across core nodes." | "Traffic is drained from each core node before software activation. Reroute time is under 50 ms in lab tests [2]." | 1, 3, 6 |
| "We will support the customer during migration as needed." | "Nokia delivers the migration method of procedure. The customer schedules the maintenance windows." | 2, 6 |
| "Pricing is competitive and will be finalized soon." | "Pricing is *TBD*. It depends on the router inventory the customer shares at the scoping workshop." | 2 |
| "The baseline floor parameter dropped from 5 to 2 man-days in the cost model." | "Small HLD engagements now cost up to 25% less." Footnote: "Indicative; compared with the previous release; baseline scope; networks up to 15 access routers." *(Calculation recorded in the internal evidence log.)* | Persuasive patterns, No internal mechanics |
| "41 feature toggles and 9 gating questions; a synergy factor applies when Sales confirms." | "Operators choose from 66 optional design features. Multi-topic engagements receive a consolidation discount." | No internal mechanics, 3 |
| "Built-in warnings flag missing RSVP-TE when teleprotection is quoted." | Omit from the deck. If the dependency matters to the customer, state it as a joint delivery assumption: "Teleprotection design builds on an RSVP-TE transport design." | No internal mechanics |
| *(Speaker note)* "Source: change log 22072026, verified against export 14122026 (Full)." | "Utility customers usually ask about relay compatibility. Answer: the circuit emulation design covers the legacy relay interfaces at both line ends." *(Sources and tags move to the internal evidence log.)* | Evidence separation |
| "Product Management delivers the pricing sheet by 15 January." | "Nokia shares the scoped quote within 5 working days of receiving the inventory." *(Only when that timing is committed in the inputs.)* | Actors, 2 |

## Pre-output checks

Verify every item before delivering the final slide(s) or deck. Fix any failure in the slides directly.

- [ ] **Short vs. Detailed structure:** `Short` slides stay within `~95–125` body words, `3` hero metrics, `<=3` bullets (`<=12` words each), `1` graph or diagram (`2–4` word labels + numbers only, zero sentences inside shapes), and at most `1` single-line next step. Catalogue slides stay within their exception. `Detailed` slides include all 4 parts (`Answer First`, `Scope`, `Evidence + Conditions`, `Outcome & Next Step`).
- [ ] **Zero intra-slide repetition & topic headers:** No claim or metric is repeated across callouts, bullets, visual labels, and the closing line; every slide header anchors both the topic and an active-voice conclusion (`<=15` words).
- [ ] **Rule 1 (Truth & evidence separation):** Every claim maps to an entry in the internal evidence log; slides cite only customer-visible sources; limits and claim conditions are stated; zero confidence tags appear on slides or in notes.
- [ ] **Rule 2 (Commitments, canonical numbers, semantic precision):** Included, optional, and not-included scope and owners are explicit; zero vague commitment verbs; all figures reconcile to **one canonical source vintage**; shortened copy preserves exact meaning; uncommitted prices or dates read *TBD* with dependency.
- [ ] **Rule 3 & 4 (Concrete value & reasoned stance):** Concrete customer outcomes are stated; Product Marketing substance is present; zero banned hype words or fact-free adjectives remain; every recommendation states its customer reason.
- [ ] **Rule 5 (Clean customer register):** Zero repository paths, internal file names, ticket IDs, AI-agent names, backticks, or `≠` in slides or notes; zero acronym-glossary bars on slides.
- [ ] **Rule 6 & 7 (Voice & plain language):** Active voice for headers, outcomes, and commitments; passive voice for architecture; zero actor-hiding passives or claiming verbs on technical components; `Detailed` prose and note sentences stay `<=20` words with no noun stacks, idioms, or slogans; speaker notes add zero new claims.

### Leak and consistency checks

- [ ] **No internal leakage on slides or in notes:** zero internal record codes, tool or model names, parameters, effort units, day rates, margins, formulas, approval-workflow wording, warnings, or questionnaire mechanics. Run the leak scan on the text of slides **and** speaker notes.
- [ ] **Vocabulary translated:** every internal term from the translation table appears only in its customer wording.
- [ ] **Actors:** only Nokia, the customer, or named third parties appear.
- [ ] **Qualified claims:** every "up to" or percentage claim carries its condition (scope, size, comparison baseline) on the same slide and is rounded toward the less favourable value.
- [ ] **Cross-slide number consistency:** every figure that appears on more than one slide (cover, stat callouts, cards, closing slide) has the same value everywhere.
- [ ] **Evidence log delivered:** the internal evidence log covers every slide claim and is a separate file, not embedded in the deck.
- [ ] **Persona fit:** every slide answers exactly one Reader Persona question.

Extract slide and notes text first (for example with `python -m markitdown deck.pptx > deck.md`; markitdown includes notes), then run the leak scan. Extend the pattern with project-specific identifier formats (for example internal record codes, task IDs, or workbook keys):

```bash
rg -n -i '\b(Q\d{3,5}|TASK\d+|TB\d+|WN0\d+)\b|man[- ]?days?|day[- ]rate|\bFTE\b|margin|toggle|gating question|warning|questionnaire|cost model|odoo|parameter|vlookup|sigmoid|sales (team )?confirm|PLM|\.csv|\.md\b|/Users/|change[_ ]log|\((full|partial|inferred)\)' deck.md
```

Treat scan hits as a review list, not automatic failures. A hit may stay when it is a customer-facing product name (for example "Customer Information Questionnaire") or deliberate, approved positioning (for example a transparency message about a parametric pricing method). Record each kept hit and its reason in the change summary.

List every figure with its frequency, then locate old and new values of any changed figure (for example 41 and 66) to confirm only the new value remains:

```bash
rg -o --no-filename '\b\d+(\.\d+)?(%|\+)?' deck.md | sort | uniq -c | sort -rn
rg -n '\b(41|66)\b' deck.md
```

Banned hype words check ("Seamless MPLS" as a named transport standard is allowed):

```bash
rg -n -i 'hitless|zero[- ]impact|non-disruptive|future[- ]proof|best[- ]in[- ]class|world[- ]class|cutting[- ]edge|state[- ]of[- ]the[- ]art|leverage|synergy|holistic|seamless|revolutionary|game[- ]changing|disruptive|next[- ]generation|unparalleled|paradigm shift|transformative|\b(powerful|robust|innovative|unique)\b' deck.md
```

Actor-hiding passive and on-slide clutter check:

```bash
rg -n -i '\b(will|shall|must|is to|are to) be [a-z]+(ed|en)\b|\bit is (recommended|expected|assumed|noted)\b|\bit should be\b|^\s*(\*\*)?abbreviations\s*:|product management|\bR&D\b|field engineering' deck.md
```
