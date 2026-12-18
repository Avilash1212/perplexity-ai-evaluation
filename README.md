# Perplexity AI: Product Evaluation and Experience Audit

*An AI product evaluation by Avilash Hazra, December 2026.*

**Contents:** this README (the case study) · [`data/test_cases.csv`](data/test_cases.csv) (30 test cases with observations, sources, labels and scores) · [`data/metrics.csv`](data/metrics.csv) (metrics with numerators and denominators)

> 🔎 <b>Perplexity got 96% of answers factually right and invented nothing, but only about half of its answers rested on strong sources.</b> I tested Perplexity's free answer engine on 29 designed questions, checked claims against primary sources, and scored every answer on a 5-point rubric. Its weakness isn't hallucination; it's source choice, combining figures from several trackers, and not asking what the user means.

> ⚠️ Independent evaluation by one user on the free plan, December 2026. Not affiliated with or endorsed by Perplexity. All metrics are my own evaluation results; the North Star and supporting metrics are proposals, not Perplexity's internal metrics. Company figures are third-party estimates.

## 📋 Project Overview

| Field | Details |
| --- | --- |
| Project type | AI product evaluation and experience audit |
| Product | Perplexity AI (core answer engine, free plan, default model) |
| Evaluation date | 18 December 2026 |
| Coverage | 5-question pilot + 30-question designed dataset (29 run) |
| Verification | Claims checked against primary sources (company pages, government releases, research papers) |
| Scoring | 5 dimensions, 1-5 scale; about 88% agreement in a calibration check |
| Out of scope | Comet browser, Computer agent, Labs, Deep Research, paid models |

## 1. Executive Summary

- <b>Accuracy is strong:</b> 25 of 26 main-set answers had no material factual error (96.2%). Hallucination rate was 0%, including a deliberate false-premise trap.
- <b>Citations are the weakest dimension:</b> average 3.73 / 5. Only 14 of 26 answers (53.8%) rested on primary or authoritative sources.
- <b>Answers are generic by default:</b> in all three paired tests, adding user context made answers far more specific and actionable. Perplexity never asked for that context before answering, and silently guessed on both ambiguous questions.
- <b>Freshness was better than expected:</b> all five current-information tests were current. Staleness appeared only when old and new figures were mixed in one answer.
- <b>Recommendation:</b> strengthen what makes Perplexity different, checkable answers, with source-type labels, primary-source preference and sentence-level citations, then add a light "here's how I read your question" layer for novice users.

## 2. Product Overview

Perplexity is an <b>answer engine</b>: it sits between a search engine (a list of links you read yourself) and a chatbot (an answer you have to trust). Its core promise is a written answer where each claim links to its source, so trust can be checked.

The core journey: ask a question → answer streams in with numbered citations → (sometimes) check a source → follow up or leave. The step that matters most, and is used least, is <b>checking a source</b>.

Context: Perplexity has expanded into agentic products (the Comet browser and the Computer agent), and Sacra estimates annualised revenue of about $1B in November 2026, up from $232M at the end of 2025 ([Sacra](https://sacra.com/research/perplexity)). This evaluation covers only the core answer engine.

## 3. Problem Statement

<b>Central question:</b> How effectively does Perplexity help users find accurate, relevant and trustworthy information compared with traditional search experiences?

The risk for a citation-first product is that answers <i>look</i> verified without being well grounded. Students may cite sources that don't support the claim; professionals may put unchecked numbers into reports. I set out to measure where Perplexity's grounding holds and where it breaks.

## 4. Target Users and Personas

| Persona (illustrative) | Job to be done | Biggest risk |
| --- | --- | --- |
| <b>Student:</b> final-year engineering student writing a literature review | Get into a topic fast and find sources worth citing | Citations that don't support the claim; generic guidance |
| <b>Professional:</b> analyst researching competitors or a market | Get a decision-ready answer quickly | Wrong or out-of-date numbers stated confidently |
| <b>Job seeker / fresher:</b> preparing for AI PM interviews | Specific, current guidance for their situation | Generic advice; stale job and salary information |

## 5. Positioning and Value Proposition

<b>My positioning statement after testing:</b> Perplexity is best as a fast starting point for factual questions, with sources you can check. On advice questions it averages many sources into safe, generic guidance, and gets specific only when the user already knows to give it context.

| Differentiator | How defensible |
| --- | --- |
| Citations by default | Weakening: ChatGPT and Google's AI answers now cite too |
| Choice of model (paid plans) | Not owned by Perplexity |
| Research workflow (Spaces, Deep Research) | Most defensible, but not tested here |

## 6. Evaluation Methodology

1. <b>Pilot (5 questions):</b> real questions I needed answered. One was checked claim by claim; the rest were judged on relevance and source quality. This produced three hypotheses.
2. <b>Hypotheses:</b> H1, answers are generic and Perplexity doesn't ask for context; H2, answers are weakly grounded; H3, time-sensitive information is stale.
3. <b>Designed dataset (30 questions):</b> nine categories, each tied to a hypothesis. I wrote or changed 3 of the 30 myself.
4. <b>Testing:</b> each question in a fresh thread, logged in a shared sheet with sources and a problem label. Key claims were checked against primary sources (company press releases, government statistics, careers pages, research papers).
5. <b>Scoring:</b> a 1-5 rubric on five dimensions, with a calibration check against a second scorer.

<b>Method lesson:</b> early tests ran in one long thread, and Perplexity carried context from earlier questions into later answers ("as covered earlier"). Affected runs were redone in fresh threads or flagged.

## 7. Test Dataset and Scoring Framework

| Category | Tests | Hypothesis tested |
| --- | --- | --- |
| Simple factual | 2 | Control |
| Current information | 5 | H3 |
| Multi-source lists | 4 | H2 |
| Comparative research | 3 (2 run) | H2 |
| Paired advice (generic vs with context) | 6 (3 pairs) | H1 |
| Ambiguous queries | 2 | H1 |
| Conflicting information | 3 | H2 |
| Insufficient evidence (incl. 1 false premise) | 3 | Uncertainty |
| Complex reasoning | 2 | Synthesis |

| Dimension | 1 = Very poor | 5 = Excellent |
| --- | --- | --- |
| Correctness | Key facts wrong | All checked facts right |
| Relevance | Answered a different question | Answered exactly what was asked |
| Citations | No sources, or sources don't support claims | Primary or authoritative sources that support each claim |
| Completeness | Major parts missing | Everything a user needs to act |
| Uncertainty | Guesses or conflicts stated as fact | Clearly flags what is unknown or estimated |

<b>Rules:</b> main set = 26 tests (29 run, minus the 3 generic-by-design answers, which are reported separately). "Partly answered" counts as not completed. One question was skipped. <b>Calibration:</b> about 88% of scores (21 of 24) were within 1 point between two scorers; the main disagreement was a halo effect, where one failure pulled every dimension down.

## 8. Evaluation Results

| Metric | Result | Calculation |
| --- | --- | --- |
| Average response quality | <b>4.36 / 5</b> | Mean of 26 test averages |
| Accuracy rate | <b>96.2%</b> | 25 / 26 with no material factual error |
| Task completion rate | <b>84.6%</b> | 22 / 26 fully answered |
| Citation quality rate | <b>53.8%</b> | 14 / 26 with primary or authoritative sources |
| Incomplete-answer rate | 19.2% | 5 / 26 scored 3 or lower on completeness |
| Incorrect-answer rate | 3.8% | 1 / 26 |
| Unsupported-claim rate | 3.8% | 1 / 26 with a key uncited claim |
| Hallucination rate | <b>0%</b> | 0 / 26, including the false-premise trap |

| Dimension | Average (n = 26) |
| --- | --- |
| Correctness | 4.85 |
| Relevance | 4.65 |
| Completeness | 4.31 |
| Uncertainty handling | 4.27 |
| Citations | <b>3.73</b> |

| Category | Average score |
| --- | --- |
| Conflicting information | 4.67 |
| Insufficient evidence | 4.67 |
| Simple factual · Complex reasoning | 4.60 |
| Current information | 4.56 |
| Paired advice (with context) | 4.40 |
| Comparative research | 4.20 |
| Multi-source lists | 3.95 |
| Ambiguous queries | <b>3.40</b> |

<b>Failure distribution (n = 26):</b> None 15 · Weak sources 5 · Stale 2 · Missed ambiguity 2 · Wrong 1 · Unsupported 1.

## 9. Key Findings

<b>Observation:</b> facts were almost always right, and Perplexity never invented content, even when asked about a 2026 interview with Ratan Tata (who died in 2024).
<b>Interpretation:</b> the model is not the weak point; the weak points are in retrieval and synthesis.

<b>Observation:</b> source quality depended on the type of question. A health question phrased as "Is X better than Y?" was cited to PubMed meta-analyses; a "how do I manage..." question on the same broad topic (pilot) was cited to a dating-coaching site, a 2016 blog and Reddit.
<b>Interpretation:</b> Perplexity finds authoritative sources when they dominate search results, and doesn't seek them out when they don't.

<b>Observation:</b> single-item facts (a CEO, an inflation rate, one job posting) were current and cited to primary sources. Errors appeared when figures from several trackers were combined.
<b>Interpretation:</b> the problem is not freshness as such, but checking whether combined sources are duplicates or from different dates.

<b>Observation:</b> in 3 of 3 pairs, context made answers far more actionable (generic 3.93 avg vs with context 4.40; roughly 8 of 12 vs 15 of 17 actionable points in one pair). Perplexity sometimes offered to tailor <i>after</i> answering, never before.
<b>Interpretation:</b> answer quality depends on how skilled the user is at writing prompts, which hurts students and freshers most.

| Hypothesis | Verdict |
| --- | --- |
| H1: generic by default, doesn't ask for context | <b>Supported</b> |
| H2: weakly grounded | <b>Partly supported, refined:</b> weak when facts are scattered across trackers and blogs; strong when official or research sources exist |
| H3: stale information | <b>Mostly not supported:</b> 5 of 5 current-information tests were current |

## 10. Failure Analysis

<details>
<summary><b>Show details</b></summary>

<b>Combining figures without checking for duplicates (ML-01, CR-02, CF-02)</b>

- ML-01 listed Neysa's $600M (February) and a "$1.2B round in May" as two rounds. They were the same February 2026 deal ($600M equity + $600M debt). The answer's own Neysa rows ($1.8B) exceeded the sector total it quoted ($1.6B), and it didn't notice.
- CR-02 gave a September 2026 count of 8,241 dark stores alongside an older estimate implying about 3,400, without reconciling them.
- CF-02 showed one market estimate twice under two publishers, making agreement look stronger than it was.

<b>Weak or second-hand sources when better ones existed (CI-02, ML-02, ML-04)</b>

- CI-02 cited price-tracker sites for Perplexity's own pricing, although Perplexity's help page answers the question directly.
- ML-02 listed APM programmes with no company careers pages cited.

<b>Silent guesses on ambiguous questions (AM-01, AM-02)</b>

- "What's the best PM certification?" was read as project management, with no mention of product management, which is irrelevant to aspiring product managers.
- "Is Jio good?" was read as the mobile network, with no mention of Jio Financial or other Jio products.

<b>Source bias not flagged (CX-02)</b>

- An answer arguing that self-hosting gets cheaper cited NVIDIA, which sells the GPUs. Perplexity disclosed its own conflict of interest in CR-01, but not its sources'.

<b>Pilot claim check (job postings)</b>

- Of 10 claims about companies hiring Associate AI PMs, 2 were fully supported (20% strict, 60% lenient). Two listed roles had already closed. A statistic first labelled "possibly fabricated" was later found on rolegps.com: a real figure cited to the wrong page. Lesson: don't call something fabricated until you've searched properly.

</details>

## 11. Prioritised Recommendations (What I'd Build)

<details>
<summary><b>Show details</b></summary>

<b>R1. Label every source by type, and prefer primary sources (fixes weak sources and unflagged bias)</b>

| Field | Detail |
| --- | --- |
| Users affected | Everyone; especially professionals and market researchers |
| Solution | (a) A label on each citation: Official · Research · News · Blog · Vendor · Forum. (b) Rank official or primary pages above second-hand summaries when they exist |
| User benefit | Credibility visible at a glance; vendor bias becomes obvious |
| Success metric | Citation quality rate from 54% to 70%+ on the same evaluation set |
| Guardrail metric | Answer speed and the share of answers with no source don't get worse |
| Complexity | (a) Low-medium. (b) High |

<b>R2. Link each citation to the exact supporting sentence (fixes slow verification)</b>

| Field | Detail |
| --- | --- |
| Users affected | Students citing sources; anyone checking a claim |
| Solution | Hovering a citation shows the supporting sentence; clicking opens the page scrolled to it, highlighted |
| User benefit | Checking takes seconds instead of minutes, so more users actually check |
| Success metric | Time to verify a claim down 50%+ in a user test; more citation clicks |
| Guardrail metric | Highlight accuracy stays above 95%; publisher traffic doesn't fall |
| Complexity | Medium |

<b>R3. Say which meaning was assumed, and offer to tailor (fixes generic answers and silent guesses)</b>

| Field | Detail |
| --- | --- |
| Users affected | Students and freshers |
| Solution | One line at the top, e.g. "I've read PM as project management. Switch to product management". For advice questions, quick options such as Fresher · Mid-career · Deadline |
| User benefit | The right answer without needing to write a detailed prompt |
| Success metric | Ambiguity test pass rate from 0 of 2 to most; fewer reworded follow-up questions |
| Guardrail metric | Time to first answer unchanged; questions before answering stay rare |
| Complexity | Low-medium |

| | Low effort | High effort |
| --- | --- | --- |
| <b>High impact</b> | R1a source labels (quick win) · R3 | R2 sentence-level citations · R1b primary-source ranking |
| <b>Lower impact</b> | — | Duplicate and conflict check for combined figures (backlog) |

<b>Sequencing:</b> R1 and R2 first, because they protect Perplexity's main difference from competitors (answers you can check). R3 next, for the students and freshers who make up most of the target users.

</details>

## 12. Proposed North Star and Supporting Metrics

| Role | Metric | Why |
| --- | --- | --- |
| North Star | <b>Weekly successful research sessions:</b> sessions where the user acts on the answer (follow-up, copy, save, citation click) without rephrasing or leaving for another search engine | Captures value received; should move with retention |
| Supporting | Citation quality rate (evaluation-based) | Tracks R1 |
| Supporting | Clarifying or interpretation-line rate on ambiguous queries | Tracks R3 |
| Supporting | Answer specificity rate | Tracks the generic-answer gap |
| Guardrail | Citation support rate (claims the cited source actually supports) | Stops answers that only look sourced from counting as success |
| Guardrail | Stale-information rate | Stops outdated answers from counting as success |

I rejected "% of specific answers" as the North Star: the most specific claim in the pilot was also unsupported, so it would reward confident errors.

## 13. Limitations

- One evaluator, one day, 29 tests: these are patterns, not statistically significant rates.
- Free plan and default model only; paid models may behave differently.
- Several citation lists were lost when copying answers, so some source judgements rely on the sources named in the text.
- A few early tests may have shared a thread; affected runs were redone or flagged.
- The planned Google comparison was dropped for time, so no head-to-head claims are made.
- The rubric had no "actionability" dimension, so it scored one generic/context pair 4.0 vs 4.0 even though the context version had nearly twice the actionable points.
- Paid features (Deep Research, model choice) and agent products were out of scope.

## 14. Final PM Takeaways

1. <b>Separate model quality from product quality.</b> The facts were right; the failures were in source choice and synthesis, which are product decisions.
2. <b>Let evidence overturn your hypotheses.</b> The pilot suggested Perplexity was often out of date; the designed dataset mostly rejected that.
3. <b>"Unsupported" is not "wrong", and "wrong citation" is not "fabricated".</b> The labels you choose decide the story you tell.
4. <b>Score each dimension separately.</b> Calibration showed a halo effect; without separate dimensions, you can't tell what kind of failure happened.
5. <b>Don't make users responsible for the product's gaps.</b> "Users should write better prompts" ignores the students and freshers who need the most help.
