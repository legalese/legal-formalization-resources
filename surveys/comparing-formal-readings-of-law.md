# Comparing formal readings of law: prior art, and where the open-source project Semantica fits

Legalese engineering notes.
Prepared with the help of AI research and writing agents; read by Meng Weng Wong on 13 December 2026; not peer reviewed.

13 December 2026

## Abstract

This survey collects prior art for deciding whether two formal readings of one legal text agree, and if not, where.
It separates four problems: whether a reading is faithful to its text, whether two readings decide every case alike, why to trust the tool that says so, and how to evaluate a method on unseen law.
For each it points to existing work, from solvers and proof certificates to policy analysers, testing theory, controlled languages and LLM autoformalization.
Its main finding: a language model writing formal readings, a solver comparing them and disagreement as the signal are already published for legal and policy text, in 2025 and 2026.
Still open, on the sources read: a checkable certificate, beyond narrow fragments, that two legal readings agree, evaluation against expert readings of held-out statutes, independence between readers, comparison of readings involving time and obligations, and a shared representation linked to its source.
It then describes Semantica as its repository stood on 13 December 2026, suggests contributions, summarises who is shown paying for related work, and ends with a catalog of 27 logics and semantic features, each with a probe.
It was written by the team that builds L4, a related system.

## Contents

- [1. Scope, method and how to read this](#1-scope-method-and-how-to-read-this)
- [2. The problem in four layers](#2-the-problem-in-four-layers)
- [3. Comparing formal rules](#3-comparing-formal-rules)
- [4. Certificates and verified checking](#4-certificates-and-verified-checking)
- [5. Testing theory and benchmark design](#5-testing-theory-and-benchmark-design)
- [6. From text to formal form](#6-from-text-to-formal-form)
- [7. Rules as code: languages, logics, standards, programmes and communities](#7-rules-as-code-languages-logics-standards-programmes-and-communities)
- [8. Live projects and companies](#8-live-projects-and-companies)
- [9. Neighbours in the proof-assistant world](#9-neighbours-in-the-proof-assistant-world)
- [10. Where Semantica is today](#10-where-semantica-is-today)
- [11. Where it could go](#11-where-it-could-go)
- [12. Who might pay](#12-who-might-pay)
- [13. A checklist for AI assistants before building](#13-a-checklist-for-ai-assistants-before-building)
- [14. A catalog of logics and semantic features for machine-readable law](#14-a-catalog-of-logics-and-semantic-features-for-machine-readable-law)
- [References](#references)
- [Appendix A. What was not checked](#appendix-a-what-was-not-checked)
- [Appendix B. How this document was made](#appendix-b-how-this-document-was-made)

## 1. Scope, method and how to read this

### 1.1 Scope and readers

This survey asks what is already known, built and measured about comparing formal readings of law, and where the open-source project Semantica (github.com/richardsondx/semantica) stands against that work.
Its first readers are Semantica's author, who publishes as `richardsondx` on GitHub, and the AI assistants that work on the project: they should be able to see quickly what is already solved, what exists to reuse, and where the open problems are.
Its second readers are other builders of tools that read law into a formal form or compare such readings.
It does not rank projects, it gives no legal advice, and §12 gives no investment advice.

The survey was asked to test, not to assert, one organising question: is the new element an LLM doing autoformalization into an intermediate representation that is a convenient setting for the comparisons the literature references copiously, but whose implementation is left, every time and in every place and language, as an exercise for the reader?
§2, §3.3, §5.5, §6.4, §11.1 and §14.10 report what the evidence says about each half of that question.

### 1.2 Method

The research was split into strands, each run by an AI research agent on 13 December 2026: equivalence checking, certificates, policy analysis and testing theory (strand A); controlled languages, semantic parsing, legal NLP and LLM autoformalization (strand B); rules-as-code languages, logics, standards, public programmes, communities and companies (strand C); the public list legalese/legal-formalization-resources and L4's public documentation (strand D); the catalog of logics in §14 (strand G); and who pays for related work (strand H).
A separate read-only examination of the Semantica repository (strand E) at commit `3287d7231162` is the only source for statements about Semantica; nothing in that repository was run.
Four writing agents drafted §§2 to 5, 6 to 9, 10 to 12 and 13 to 14 from those results, and an editing agent assembled them, merged the references and wrote this section and the appendices.

Every reference was looked up by an agent, and each carries one status label with its basis:

- VERIFIED: the work's own page, or a bibliographic record for it (Crossref, OpenAlex, arXiv, the ACL Anthology, a publisher or repository page), was opened and matched the citation; the basis says which, and "record only" means the work itself was not read.
- PARTIAL: some fields were confirmed and others were not; the basis says which.
- UNVERIFIED: no page of the work was opened; the fields come from citations in other works.
- UNREACHED: the page was tried and refused the request or returned nothing.

Most pages were read through a summarising fetch tool, which returns a model-written summary of long pages rather than their text.
Quotations, which are kept to 15 words or fewer, must therefore be re-read on the live page before anyone reuses them.
Where only an abstract was read, the text says "the abstract states" or marks the sentence "(abstract)".
Appendix A lists what was not checked, and Appendix B says how the document was made.

### 1.3 Disclosure

The authors' team, Legalese, builds L4, an open-source language for legal rules that is a neighbour of Semantica, and maintains the list legalese/legal-formalization-resources.
Statements about L4 are limited to what its public documentation and papers state; they were read, not re-measured.
Every place where L4 appears is marked.

### 1.4 Tone, and the labels in the text

Semantica is described from its repository files, in the third person, and its own published statements of its limits are quoted where they matter.
A statement that Semantica does not cover something is a reading of its files at one commit, two days after the repository was created, and not a judgement of the project or of its author.
Corrections are welcome (Appendix B).

- "Analysis:" at the start of a paragraph or item marks the writers' own reasoning; everything not so marked is sourced.
- "My illustration", and [I] in the table of §14, mark a scenario a writer constructed; [S] marks a probe taken from the cited source or computed by applying its rule.
- [Semantica: path:line] cites a file and line in the Semantica repository at commit `3287d7231162`; [L4 repo: path:line] cites the L4 repository's `unstable` branch at commit `ed822b595d`.
- Every number is attributed to whoever reports it: "the repository reports", "the company reports", "the abstract states".

## 2. The problem in four layers

"Comparing formal readings of law" names four problems that are easy to run together, and a strong result at one layer says nothing about another.

1. **Faithfulness.** Does the formal rule say what the provision says?
   [Wyner and Governatori 2013] posed this for regulation by comparing parser output for one clause of an Australian code with defeasible-logic readings written by hand; its measurement is hard even outside law: for Lean statements, one preprint reports that compiling overstates faithfulness by up to 29.5 percentage points [Zhang et al. 2026]; §6 covers it.
2. **Comparison.** Do two formal readings decide every case alike, and if not, on which case do they differ (§3)?
3. **Trust.** Why believe the tool that says they agree (§4)?
4. **Evaluation.** How do we know a pipeline works on law and not only on its own test set (§5)?

Analysis: the layers compose in one direction only.
A certified verdict that two readings agree says nothing about faithfulness if both share a misreading.
The two closest 2026 legal papers say so themselves: in [Vernie and Grabmair 2026, §5.3] "errors they share stay invisible", and [Amrollahi et al. 2026] write "Verification is heuristic, not a proof", since their check "cannot detect errors that affect both stages in the same way".
Comparison surfaces disagreements; it does not test faithfulness.

Semantica's scope statement places a VERIFIED verdict at the comparison layer: candidate and reference agree on every world of the declared domain that satisfies the declared assumptions [Semantica: docs/SCOPE.md:5-9], under grounding rules that are "trusted premises" [Semantica: README.md:183].

**The organising question, tested.**
The framing under test places the new element where faithfulness meets comparison: an LLM formalizes into an intermediate representation that makes comparison convenient.
The evidence contradicts the novelty of that junction as such.
[Vernie and Grabmair 2026] match the vocabularies of LLM formalizations of EU provisions with an LLM and use Z3 to find prime implicants covering the cases on which they disagree; [Amrollahi et al. 2026] formalize Texas statutory rules into many-sorted first-order logic, translate back, re-formalize and check the two readings for equivalence with Z3; and Amazon's Automated Reasoning checks perform redundant formalization checked for semantic equivalence [An et al. 2025] (abstract).
§6.4 describes these works; the bodies of the two papers were read, and only the abstract of [An et al. 2025].
What they leave open is narrower.
Neither paper checks the solver's verdict independently (Amrollahi et al. take Z3's UNSAT as "certifying equivalence"); both formalize single provisions in isolation, Vernie and Grabmair as purely Boolean trees, and neither models persisting obligations or amendments (a summary of Amrollahi et al.'s appendices says time is covered; unverified); and neither measures faithfulness against expert gold on held-out statutes (Vernie and Grabmair use no gold by design; Amrollahi et al. measure NLI drift post hoc and have one annotator check 25 rules).
Those edges are where §11 looks.

## 3. Comparing formal rules

### 3.1 Decision procedures

Ordered binary decision diagrams represent a Boolean function as a graph under a fixed variable order, worst-case exponential but often small [Bryant 1986]; the reduced form is canonical, so two rules agree exactly when they reduce to the same node [Bryant 1992] (not read; general knowledge).
SAT and SMT solvers take the other route [Barrett et al. 2021]: Z3 [de Moura and Bjorner 2008] and cvc5 [Barbosa et al. 2022a] decide Boolean structure with linear arithmetic, and the SMT-LIB language, at version 2.7 [SMT-LIB site], lets one query run on both.
Hardware equivalence checking joins two circuits on shared inputs and asks whether their outputs can differ (the "miter"; the word's origin was not verified here), combining BDDs, SAT, structural simplification and random simulation [Kuehlmann et al. 2002; Mishchenko et al. 2006].
A rule of Boolean facts and integer threshold tests is a quantifier-free linear-integer-arithmetic formula, routine for these engines (strand A's reading).

Analysis: each field's thresholds cut its range into finitely many intervals, so such a rule is a function on a finite grid.
The same discretisation appears in DMN analysis, which reads decision tables geometrically [Calvanese et al. 2016], and in domain testing, which probes shifted boundaries [White and Cohen 1980].
Semantica's Lean `Boundary` procedure is a third instance: it samples k-1, k and k+1 for each constant k, plus 0 [Semantica: lean/SemanticaKernel.lean:387-388], and proves that checking that grid decides agreement over all integers [Semantica: lean/SemanticaKernel.lean:512, 558].
Its documentation states that the grid is a Cartesian product of exponential cost and that comparisons between two terms, such as a moving deadline, are refused [Semantica: docs/BOUNDARY.md:46-48].
A BDD or SMT query decides the same fragment without the grid, and `filed ≤ served + grace` is still linear arithmetic.

### 3.2 Function equivalence versus behavioural equivalence

For a rule without state, equivalence is equality of input-output functions, settled by one unsatisfiability query.
Once obligations persist, deadlines run or events arrive in sequence, two readings are processes, and "equivalent" becomes a spectrum from trace equivalence to bisimilarity [van Glabbeek 1990; Sangiorgi 2009] (van Glabbeek not read; general knowledge), with efficient algorithms for finite automata [Bonchi and Pous 2013].
Strand A found no tool that checks equivalence between two readings of a legal text with time and obligations; the nearest work model-checks one contract [Parvizimosaed et al. 2022a] or checks temporal legal properties against system requirements with Z3 [Feng et al. 2023].

Analysis: Semantica compares functions carrying a deontic tag.
Its kernel compares force as structure before content [Semantica: semantica/kernel.py:198-254], its Lean model compares only the outermost force [Semantica: lean/SemanticaKernel.lean:348], and its certificates carry no validity window and amendment versioning is unmodelled [Semantica: docs/KNOWN_LIMITATIONS.md:41-42], although one check restricts a comparison to a window of dates [Semantica: semantica/kernel.py:368-370].
SSVB-1000 has families named "Time conditions", "Obligations and prohibitions" and "Amendments" [Semantica: ssvb/report/README.md:12-17], but its grammar is integer comparisons, Boolean connectives and one optional outer `must`, `must_not` or `may` [Semantica: ssvb/verify.py:24-57].
No system in this part compares two readings as behaviours.

### 3.3 The same comparison, rebuilt for each representation

| System (year) | Compares | Engine | Returns | Source |
|---|---|---|---|---|
| Margrave (2005) | versions of an XACML policy | decision diagrams | "semantic differencing information between versions" | [Fisler et al. 2005] |
| XACML analysers (2007, 2008) | XACML policies | description logic; SAT | comparison, redundancy | [Kolovski et al. 2007; Hughes and Bultan 2008] |
| Firewall analysers (2000-2008) | first-match rule lists | queries; firewall decision diagrams | anomalies; all discrepancies between two designs | [Mayer et al. 2000; Al-Shaer and Hamed 2004; Liu and Gouda 2008] |
| Zelkova (2018) | AWS access policies | SMT | whether one policy is at most as permissive as another (search excerpt of the abstract, not re-read) | [Backes et al. 2018] |
| Cedar analysis (2024-2026) | Cedar policy sets | cvc5 behind a Lean-verified encoding | `check_equivalent`; counterexamples as Cedar inputs | [Cutler et al. 2024; cedar-policy-symcc crate; Torlak 2026] |
| DMN checks (2016-) | rules within one table | geometric algorithms; static analysis | overlapping and missing rules | [Calvanese et al. 2016; dmn-check repo] |
| Hardware equivalence checking | two circuits | BDD, SAT, simulation | a distinguishing input, or equivalence | [Kuehlmann et al. 2002; Mishchenko et al. 2006] |
| LLM formalizations of law (2026) | readings of one provision | Z3 | disagreement cases; a counterexample | [Vernie and Grabmair 2026; Amrollahi et al. 2026] |
| Semantica (2026) | a candidate against a declared reference | enumeration; optional Z3 and cvc5 | VERIFIED, REFUTED with a witness, AMBIGUOUS, refusals | [Semantica: semantica/kernel.py:262, 326; semantica/smt.py:8-12] |

The Margrave page shows a last release of August 2005 and says the tool "should NOT be used to verify policies for applications" [Margrave site].
Strand A found no DMN paper comparing two independently written tables.

Disclosure: the authors' team builds L4, a related system, whose `l4 verify` (a decision diagram over one decision's Boolean skeleton, no solver) and `l4 prove` (z3, then cvc5, on a file's assertions) encode rules for a decision procedure but, as documented, do not compare two readings; its formal-methods paper lists a SAT equivalence backend as "designed, not yet built" [L4 repo: paper/formal-methods-in-law/FORMAL-PAPER.md:291-296]; §11.6 describes them.

Analysis: the pattern named in the organising question holds in one sense and fails in another.
It holds in that each system writes its own encoding into solver input and its own decoding of models into witnesses (Cedar's SymCert extracts finite Cedar inputs [Torlak 2026]; Semantica replays Z3 witnesses through its evaluator [Semantica: semantica/smt.py:8-12]); only the solvers and SMT-LIB are shared, and of the systems in the table only Cedar has a machine-checked proof of its SMT encoding.
It fails in that the comparison is not left "as an exercise": it has been built many times, and Cedar ships it as a library call.
What law lacks is a shared representation that many readers target, so that encoding, decoding and their proof are written once.

Analysis: law also needs a step that policy languages do not.
Two versions of a Cedar policy share one vocabulary; two independent readings of a statute do not, since one reader splits a concept into three conditions where another uses two.
Vernie and Grabmair align vocabularies with an LLM matcher chosen for consistency, whose matchings, they state, were not checked against expert annotation; Amrollahi et al. fix a domain schema in advance; Semantica uses declared variables and declared, per-provision phrase maps developed on its benchmark excerpts [Semantica: README.md:111; semantica/phrase_maps_extra_a.py:1-4].

## 4. Certificates and verified checking

A disagreement carries its own evidence: a case on which both readings can be re-run.
Agreement is a claim that the disagreement query is unsatisfiable, and there are several ways to trust it without trusting the tool that found it.
In proof-carrying code the producer ships a proof that the host validates "without consulting any external agents" [Necula 1997] (abstract); certifying algorithms extend this to any answer with a checkable witness [McConnell et al. 2011] (not read; general knowledge).
SAT solvers emit clausal proofs of unsatisfiability for independent checkers [Goldberg and Novikov 2003; Wetzler et al. 2014], and proof hints made formally verified checkers practical [Heule 2021] (abstract).
SMT proofs, in the Alethe format [Schurr et al. 2021a] or from cvc5, which "supports detailed proofs for most solving components" [Barbosa et al. 2022b], can be reconstructed in Isabelle or Coq so that the solver need not be trusted [Schurr et al. 2021b; Ekici et al. 2017]; whether cvc5's linear-integer proofs replay completely was not established.

| Mechanism | What it establishes | What it still trusts |
|---|---|---|
| DRAT or LRAT proof, unverified checker such as DRAT-trim [Wetzler et al. 2014] | one CNF formula is unsatisfiable | the checker; the encoding of the question into CNF |
| Verified clausal checker: Isabelle [Lammich 2020], CakeML cake_lpr [Tan et al. 2021] | the same, with the checker proved | the proof assistant and CNF semantics; cake_lpr's verified binary extraction removes the compiler (abstract) |
| SMT proof reconstructed in a proof assistant [Schurr et al. 2021b; Ekici et al. 2017] | one SMT query is unsatisfiable | the proof assistant; the encoding into SMT; proof coverage |
| Lean `bv_decide` [Lean bv_decide docs] | a bit-vector goal holds, via an LRAT proof and a checker proved in Lean | Lean's kernel and, through an added axiom, the Lean compiler |
| Cedar SymCC and SymCert [Cutler et al. 2024; Torlak 2026] | the encoding of Cedar into SMT is sound and complete | the solver's answer, which the pages read do not say is checked |

`bv_decide` is for bit-vectors, so an integer threshold rule would need an argument that the chosen width covers its constants (strand A's reasoning); 2026 preprints extend the pattern to other certificate kinds [Szeider 2026; Kaufmann and Saccomani 2026].
Lean's `omega` follows the Omega test [Pugh 1991] and documents itself as "currently without "dark" and "grey" shadows", so it may fail on goals that hold [Lean omega docs].

Analysis: that incompleteness costs proofs, not soundness; it matters for a design that would call `omega` as its decision procedure, not for fixed proofs such as Semantica's [Semantica: lean/SemanticaKernel.lean:402, 411, 416].

**What Semantica's certificates are**, according to its repository.
§10.1 and §10.2 give the details: `verify_certificate` checks a standard certificate offline by re-grounding the source, re-parsing the candidate and re-running the kernel; level 4, "formally equivalent", means exhaustive enumeration over the declared finite domain, not a Lean proof; and above 10,000 worlds a VERIFIED verdict rests on Z3 and, when cvc5 is installed, on cvc5's agreement, with a cvc5 proof that is pinned by SHA-256 but, the module says, "needs an external checker" [Semantica: semantica/proofcheck.py:14-22; docs/SCOPE.md:133-142].
A separate Lean bridge for a caller-supplied Lean declaration includes "a proof for all inputs of the supported Lean declaration" [Semantica: README.md:178], and trusts a proof-statement generator, the SIR-to-Lean mapping, the grounding rules and the toolchain [Semantica: docs/VERIFICATION.md:11; docs/TRUST_BOUNDARY.md:10-35].
The Lean boundary checker is separate from the shipped Python kernel, and their correspondence has no machine-checked proof (§10.2).
The repository lists proof-carrying UNSAT among items not attempted [Semantica: docs/criticisms/AUDIT-RESPONSE.md:232-239].

Analysis: in Necula's terms, a standard Semantica certificate is a replayable record checked by re-running the producer's own decision procedure, not a proof object checked by a smaller, independent checker.
For small enumerated domains that is coherent, but the trusted base is the whole Python kernel with its parser and grounding rules, and the Lean model reduces doubt about the algorithm, not about the code that runs.
A clausal proof checked by a verified checker, or an SMT proof reconstructed in a proof assistant, would shrink that base; the repository names a step towards the second: checking the pinned cvc5 proof with the external checker carcara [Semantica: semantica/proofcheck.py:17-21].
Strand A found no published work that produces such a certificate for agreement between two readings of a legal rule; Semantica's own Lean bridge, which has Lean prove agreement for supported Lean declarations, is the nearest case (§10.2).

## 5. Testing theory and benchmark design

### 5.1 Differential, metamorphic and mutation testing

Differential testing runs one input through independent implementations and treats disagreement as a finding [McKeeman 1998] (not read; general knowledge); comparing two formalizations of one rule is differential testing of rules (analysis).
Grammar-based generators made it industrial: Csmith reports more than 325 previously unknown compiler bugs [Yang et al. 2011] (abstract).
Cedar tests its Rust code differentially against its Lean model and reports 4 bugs found by proofs and 21 more by testing [Disselkoen et al. 2024] (abstract).
Metamorphic testing checks relations between outputs of related inputs when no oracle exists [Chen et al. 1998; Segura et al. 2016]; monotonicity in a numeric input is such a relation for many threshold rules (my illustration).
Mutation testing injects small syntactic faults to measure a test set [DeMillo et al. 1978; Jia and Harman 2011].
Whether injected faults stand in for real ones is empirical: [Just et al. 2014] report a significant correlation between mutants and 357 real faults (abstract), while in a fuzzing study of synthetic bugs eight fuzzers found none of 50 organic bugs [Bundt et al. 2021].

### 5.2 Equivalent mutants and fault hierarchies

A mutant that computes the original function cannot be killed; whether a mutant is equivalent is undecidable for programs in general [Budd and Angluin 1982] (not read; general knowledge), and practical techniques detect only some equivalent mutants [Offutt and Pan 1997], about 30% in one large study [Papadakis et al. 2015] (abstracts).
For Boolean specifications, [Kuhn 1999] shows a coverage hierarchy among fault classes and the test conditions that guarantee detecting each, including MC/DC-adequate tests; [Lau and Yu 2005] and [Kapoor and Bowen 2007] extend it (abstracts).
For numeric conditions, domain testing detects shifted boundaries and changed relational operators with test points near each boundary [White and Cohen 1980] (abstract).

Analysis: for threshold-and-Boolean rules the equivalent-mutant problem is decidable (§3), so a rule benchmark can label every mutant exactly, and SSVB-1000 does: its referee derives each label from truth tables over the declared domain [Semantica: ssvb/verify.py:108-109].
That exactness is relative to a domain that, the report says, "can omit real possibilities" [Semantica: ssvb/report/README.md:31-34].
SSVB's edit classes are connective 94, exception 16, force 42, omission 94, polarity 101 and threshold 103 [Semantica: ssvb/report/README.md:42-51]; connective, polarity, omission and threshold map onto operator, negation, missing-condition and boundary faults above, while force and exception have no counterpart in those hierarchies.

### 5.3 Oracles and the shared-grammar bias

A test needs a way to decide whether an output is right; when automation fails, "the final source of test oracle information remains the human" [Barr et al. 2015] (abstract).
In a rule benchmark the oracle is the reference reading, which for law is itself an interpretation (analysis).
A 2026 preprint shows the cost of an oracle that shares machinery with its generator: a parameter shared by generation and judging produced a replicated but spurious effect that aggregate statistics missed [Balli et al. 2026].

Analysis: strand A found no paper on shared-grammar bias in rule benchmarks, so this is reasoning.
When a generator and its oracle share a grammar, constructs outside it never become items, so their failure rate is unknown rather than zero; family labels describe topics, not semantics; and a checker and referee that read the same domain declaration share any omission in it.
The remedy the literature points to is faults from outside the generator: real faults rather than injected ones [Just et al. 2014], held-out sources, and an independently built oracle.

### 5.4 Semantica's benchmark construction

The SSVB-1000 report states its limits: "The families share a grammar and may share generation mechanisms," and "Zero observed errors cannot prove soundness" [Semantica: ssvb/report/README.md:31-34].
A separate agent specified the synthetic policies and a bit-set oracle before sampling [Semantica: ssvb/report/README.md:71]; the predictor runs the Python kernel [Semantica: ssvb/predict.py:6-19], and the referee, which does not import Semantica, builds truth tables over the same declared domain [Semantica: ssvb/verify.py:1, 79-143].
"No source text is translated here" [Semantica: ssvb/PROTOCOL.md:3].
The repository states who wrote the answer keys: "The author designed the cases and tests together" [Semantica: patterncheck/README.md:15], and the lawcheck grid was "transcribed manually from the agency pages by the same author" [Semantica: lawcheck/README.md:36].

Analysis: with working parsers, two exhaustive enumerations over one domain agree by construction, so SSVB's 900 credits are good evidence that the kernel and the referee implement the same comparison, a differential test of two implementations, and are not evidence about readings of legal text, which the protocol excludes.

### 5.5 Independent formalizations: N-version programming and diverse design

N-version programming prepares several versions from one specification and votes on their outputs [Avizienis 1985], relying on independently written versions failing independently.
[Knight and Leveson 1986] tested that with 27 versions and one million tests: each version was very reliable, but tests on which more than one failed were "substantially more than expected" (abstract).
Diverse firewall design applied the idea to rule sets: teams design one firewall independently from the same specification, an algorithm detects "all functional discrepancies", and the teams resolve them [Liu and Gouda 2008] (abstract; conference version 2004).
LLM work reuses the structure: self-consistency [Wang et al. 2022], selection by symbolic equivalence [Li et al. 2024], Clover's mutual checking of code, docstring and annotations [Sun et al. 2023], and redundant formalization [An et al. 2025]; [Vernie and Grabmair 2026] are the legal instance, and their abstract reports divergences "that mirror genuine controversies in the legal commentary".
Semantica's Level 5 uses sources instead of authors: it requires a competing interpretation grounded in "a source text of its own", such as the French text of the provision [Semantica: README.md:392].

Analysis: diverse firewall design is the template for comparing independent formalizations of law, and Knight and Leveson are the caution.
Agreement between LLM formalizations is weak evidence, since models with overlapping training may share misreadings; the informative output is disagreement, a concrete case an expert can rule on.
A second official language version is an independent version supplied by the legislature, not by a reader.

**The organising question, again.**
The evidence contradicts the claim that disagreement between independent formalizations is a new signal: it is the premise of N-version programming (1985), of diverse firewall design (2004) and of several 2025-2026 legal or near-legal systems.
It supports the view that evaluation against expert gold on held-out real law is thin: Vernie and Grabmair have no gold by design; Amrollahi et al. report NLI drift post hoc and one annotator's check of 25 rules, with no held-out set (appendix, summary only); and Semantica has not yet run the validation and holdout splits of its Supreme Court of Canada case benchmark, which stand at 0 of 20 and 0 of 60 with "No blind result" [Semantica: docs/KNOWN_LIMITATIONS.md:49-50; docs/criticisms/REGISTER.md:542-543].

## 6. From text to formal form

### 6.1 Controlled languages and semantic parsing

Two older routes produce a formal reading from text with no learned model in the loop.
The first restricts the text.
Kuhn surveys 100 English-based controlled natural languages and places them in one scattered cloud between English and propositional logic [Kuhn 2014].
Attempto Controlled English (ACE) translates a defined subset of English into discourse representation structures and Prolog [Schwitter and Fuchs 1996; Fuchs et al. 2008], and Grammatical Framework both parses and generates text from one abstract syntax [Ranta 2004].
Legal examples are Logical English, logic programs written as legal English and applied to ISDA termination clauses [Kowalski and Datoo 2022], and RegelSpraak, a controlled language for executable tax rules, published beside a quality-evaluation framework for such a language [Corsius et al. 2021; Wilmont et al. 2021].
Isomorphism, that a formalisation mirror the structure of its source, is the structural criterion named in the title of [Bench-Capon and Coenen 1992]; the gloss is from later summaries, as the paper itself was not read.
The second route parses unrestricted text, for example through discourse representation structures that Boxer builds from CCG parses and translates to first-order formulas [Kamp and Reyle 1993; Bos 2008; Clark and Curran 2007], through Abstract Meaning Representation [Banarescu et al. 2013], or with neural parsers [Dong and Lapata 2016; van Noord et al. 2018].

The earliest comparison we found of an automatic formal reading of a regulation with a hand-written one ran C&C/Boxer on section 8.2 of an Australian telecommunications code and set the output beside hand-written defeasible logic [Wyner and Governatori 2013].
The authors name "a significant gap between natural language source material and formal, machine-processable representations" [Wyner and Governatori 2013].
Twelve years later the same code was formalised with LLMs, scored by agreement with expert-crafted representations [Horner et al. 2025].

A semi-automatic aid combines dependency trees with its authors' own rules and heuristics to extract the parts of a normative text into a table, which is then converted into a C-O Diagram, a formalism for obligations, permissions and prohibitions whose causality and timing can be checked formally [Camilleri et al. 2016].

Semantica takes the first route.
Its strict reader accepts a provision only if the whole sentence matches one declared clause shape, and otherwise refuses: "Nothing was read partially" [Semantica: semantica/grounding.py:541-544].
An opt-in compositional reader grounds each clause by a declared pattern with its span, or carries it as an opaque predicate [Semantica: semantica/compositional.py:1-33], helped by declared, per-provision phrase maps developed on the benchmark's own excerpts [Semantica: README.md:111].
The repository reports strict grounding of 2 of 139 real federal provisions, and at least one grounded comparison in 60 of 139 for the flexible reader [Semantica: README.md:228; Semantica: README.md:115].

Analysis: this is ACE's trade of coverage for determinism, stated with refusal counts; the controlled-language literature supplies the vocabulary and the earlier measurements to compare it with.

### 6.2 Legal NLP and statutory-reasoning benchmarks

The best-known legal NLP benchmarks score answers, not formal readings: LexGLUE [Chalkidis et al. 2022], LegalBench, whose abstract describes 162 tasks used to evaluate 20 LLMs [Guha et al. 2023], and COLIEE's statute retrieval and entailment tasks [Goebel et al. 2024].
SARA pairs US tax sections with a hand-written Prolog reading and worked cases, and found machine-reading models weak where the Prolog system was not [Holzenberger et al. 2020; Holzenberger and Van Durme 2021].
GPT-3 did poorly on simple synthetic statutes it could not have seen [Blair-Stanek et al. 2023], and leading LLMs answer the same legal question inconsistently even at temperature 0 [Blair-Stanek and Van Durme 2025].
DeonticBench offers 6,232 tasks with released reference Prolog programs [Dou et al. 2026], a tax benchmark scores generated Catala with extended code-generation metrics [Lorenzo et al. 2025], and DAPRECO is a large hand-built LegalRuleML reading of GDPR rules [Robaldo et al. 2020].
In an insurance-coverage study of LLM translation into Prolog, a footnote says "The generated encodings often failed to run on SWISH", and that those were "manually reasoned through" [Kant et al. 2025].

Analysis: we found no dataset that pairs a statute with a gold reading and deliberately wrong readings, so that a checker's detection rate could be scored; our searches were not exhaustive.

### 6.3 LLM autoformalization and how faithfulness is evaluated

Autoformalization was named in mathematics, where 25.3% of competition problems were translated perfectly into Isabelle/HOL [Wu et al. 2022].
In SatLM, Logic-LM and LINC an LLM writes the formal problem and a solver does the inference [Ye et al. 2023; Pan et al. 2023; Olausson et al. 2023].

Analysis: in these the solver checks the inference, not the translation.

Legal versions in 2025 and 2026 generate Python judged by test cases [Singhal and Breaux 2025], Catala judged by synthetic scenario tests and expert review [Ahmad et al. 2026], Prolog [Yadamsuren et al. 2025; Jurayj et al. 2025], SMT constraints [Hsia et al. 2026], span-grounded deontic trees [Chen et al. 2026] and PROLEG validated by legal experts [Zin et al. 2026].
One proposal claims "provable correctness" for the computational components of law after autoformalization into a calculus extending Catala [Heydari and Leowald 2026].

Analysis: as we read its section II.C, its kernel checks properties of the formal program, and its text-to-formal step rests on a syntactic-validity figure from [Lorenzo et al. 2025] and a citation of Amazon's work [An et al. 2025].

Analysis: measurements of faithfulness are newer and weaker than claims of it.
One preprint reports that, across eight Lean systems, compiling overstates faithfulness by 1.3 to 29.5 percentage points when two LLM judges are the criterion, and that for two newer models much of that gap is judge error [Zhang et al. 2026].
FaithAlign labels phrase-level links between informal and formal text, and its abstract reports that the best of eight models finds every defect in only 4.5% of items with two or more defects [Feng et al. 2026]; BEq+ and FormalAlign are earlier metrics [Poiroux et al. 2024; Lu et al. 2025].
For legal text, three failure modes have been named: scope laundering, implicit constraint blindness and program-synthesis failures [Wang et al. 2026].
nl2spec keeps each sub-formula linked to the phrase it came from so that users can correct it [Cosler et al. 2023].

Analysis: that phrase-level unit, shared with FaithAlign, is the granularity of Semantica's declared phrase maps, so these are the natural comparisons for its grounding step.

### 6.4 Prior art that tests a formalisation by round trip or by solver-found disagreement

The survey's organising question names as the new element an LLM autoformalizing into a representation where formal comparisons become routine.
These works already do the core of that.

| Work | Text and scale | Target, solver | Signal | Certificate, gold |
|---|---|---|---|---|
| [Li et al. 2024] | Mathematics | k candidates, automated provers | Symbolic equivalence among candidates | Not in abstract |
| [An et al. 2025] | Policies, in a public cloud service | Body not read | "multiple redundant formalization steps" checked for equivalence; above 99% soundness, per abstract | Abstract mentions auditable artifacts |
| [Amrollahi et al. 2026] | 227 Texas statute rules | First-order logic in SMT-LIB, Z3 | Formalise, back-translate, re-formalise, test equivalence | None found; one annotator on 25 rules (appendix, summary only) |
| [Vernie and Grabmair 2026] | Ten EU provisions, nine LLMs, 90 formalisations | Boolean and/or/nand/nor trees, Z3 | Cases where two readings differ | None found; no gold reading |

We read the main sections of the two legal papers verbatim and their later appendices only as a summary.
In Amrollahi et al. one LLM performs every stage, all prompts share one hand-drafted, LLM-scaled schema of about 200 predicates, and the full repair system raises the share of rules passing the equivalence check from 44.7–67.1% to 78.9–85.7% across four configurations [Amrollahi et al. 2026].
Its limitations say "Verification is heuristic, not a proof" and that it "cannot detect errors that affect both stages in the same way" [Amrollahi et al. 2026].
Vernie and Grabmair have an LLM match nodes across two formalisations, enumerate disagreements with Z3, and turn up to 25 edge cases per provision into scenarios; even in the highest-coverage quartile only 42% of pairs are logically equivalent [Vernie and Grabmair 2026, §4–5].
They write "We take no position on the correct interpretation" [Vernie and Grabmair 2026].

Analysis: the evidence contradicts treating LLM autoformalization, solver comparison and disagreement as the signal as new; it is published for EU provisions, for Texas statutes, and in an industrial service.
What these works, as read, leave open is narrower:

- neither legal paper emits a checkable certificate for its verdicts;
- neither measures faithfulness against expert gold readings of held-out statutes;
- each defines its own representation, so there is no shared one with provenance back to the text;
- Vernie and Grabmair's Boolean trees carry no time, deontic force or defeasibility, and Amrollahi et al. write exceptions (and, per a summary-only reading, time) as ordinary first-order conditions, with no deontic or default-priority constructs reported;
- agreement between readings by one model is weak evidence when errors are correlated, which is Amrollahi et al.'s own limitation and the independence question of §5.5.

Semantica sits beside this line: its README says "No LLM is used anywhere in the verification path" [Semantica: README.md:174], and its LLM code is confined to a benchmark harness [Semantica: benchmark_sclb/arm_runner.py:58] for a six-case pilot that "cannot establish an accuracy advantage" [Semantica: README.md:214].
Its offline certificate bears on the first open point; §10 says what it covers.

## 7. Rules as code: languages, logics, standards, programmes and communities

Disclosure: the authors' team, Legalese, builds L4, which appears below from public pages only.

### 7.1 Languages and engines

| System | What it is | Licence, as reported | Activity seen |
|---|---|---|---|
| Catala | Statute-to-code language on default logic; core compiler steps proved in F* [Merigoux et al. 2021a] | Apache-2.0 | Release 1.3.2, 16 Nov 2026 [Catala repo] |
| L4 | Typed functional language for contracts and legislation [L4 repo] | Apache-2.0 per README; API: NOASSERTION | Push 13 Dec 2026 |
| Blawx | Web rules-as-code tool on s(CASP); its README answers "No" on production readiness [Blawx repo] | MIT | Push 1 Nov 2024 |
| Logical English | Controlled English over logic programs [Logical English repo] | Apache-2.0 | Archived 7 Dec 2026; successor [Logical English 2 repo] |
| OpenFisca, PolicyEngine, Publicodes | Tax-benefit and payroll rule engines [OpenFisca site; PolicyEngine site; Publicodes repo] | AGPL-3.0; AGPL-3.0; MIT | Pushes Dec 2026 |
| eFLINT | Executable norm specifications [van Binsbergen et al. 2020; van Binsbergen et al. 2025] | Not checked | GitLab activity Aug 2026 |
| Accord Project | Contract templates and data models [Accord Project site] | Apache-2.0 | News 9 Dec 2026; Ergo archived 2023 |
| Cedar | Authorization language with a Lean reference implementation [Cutler et al. 2024; cedar-spec repo] | Apache-2.0 | Push 11 Dec 2026 |

Answer-set programming with justifications models legal discretion and deontic modalities [Arias et al. 2023; Gupta et al. 2026]; Blawx runs on s(CASP) [Blawx repo], and Logical English programs translate to Prolog or ASP [Kowalski and Datoo 2022]; PROLEG models burden of proof [Satoh et al. 2011]; Symboleo specifies contracts as obligations and powers [Sharifi et al. 2020].
Mlang, a compiler for the French income-tax computation, is "based on a reverse-engineered formalization" [Merigoux et al. 2021b].
On Catala in production: an EU catalogue entry says it "is used in production by the French tax authority (DGFiP)" [Interoperable Europe Catala page], a Microsoft Research page says the DGFiP "is now officially transitioning to Mlang" [Merigoux et al. 2021b], and CNAF's release of 8 June 2026 announces a partnership with Inria for future projects [CNAF 2026].
We treat production use as UNCONFIRMED.

### 7.2 Logics and standards

Deontic logic is best entered through von Wright and the Stanford Encyclopedia entry, which covers contrary-to-duty puzzles [von Wright 1951; McNamara and Van De Putte 2006]; Hohfeld supplies the positions [Hohfeld 1913].
Contract logics join deontic modalities with actions [Prisacariu and Schneider 2012], defeasible deontic logic underlies SPINdle [Lam and Governatori 2009], the event calculus tracks obligations over time [Farrell et al. 2005], and abstract argumentation frameworks [Dung 1995] and logical models of legal argument, including statutory rules applied in unforeseen circumstances [Prakken and Sartor 2015], offer a way to represent disagreement between readings instead of forcing one answer.
Statute-as-logic-program dates from the British Nationality Act in 1986 [Sergot et al. 1986]; Lawsky argues statutory reasoning is defeasible and fits default logic [Lawsky 2018].
LegalRuleML Core 1.0 became an OASIS Standard on 30 August 2021 [OASIS 2021], and Akoma Ntoso V2.0, the XML vocabulary for legislation, on 13 October 2026 [OASIS 2026]; DMN's current version was not read (OMG refused the fetch), and Camunda documents DMN 1.3 support [Camunda DMN docs].

### 7.3 Public programmes

The OECD's 2020 working paper "Cracking the Code" (Mohun and Roberts, OECD Working Papers on Public Governance No. 42) was read on 13 December 2026 from a PDF copy supplied by the survey's owner; its executive summary and the passages on tools, translation accuracy and legal implications were read, and its other chapters were not [Mohun and Roberts 2020].
It describes Rules as Code as a machine-consumable version of some types of government rules that exists beside the natural-language text [Mohun and Roberts 2020].
It lists as unresolved the legal status of machine-consumable laws, how versions should be governed and how errors in the coded form could be identified and corrected, and it proposes the principles of transparency, accountability, traceability, appropriateness and appealability, availability and interoperability, and security [Mohun and Roberts 2020].
It says, on the research it cites, that no existing tool had completely and automatically derived machine-consumable rules from natural-language rules with one-to-one accuracy, and it reports Data61's claim that its Parse-IT tool understands 50 to 80 per cent of the intent of existing legislation, with policy experts then checking the translation [Mohun and Roberts 2020].
Its survey of tools as of 2020 includes Data61's Regulation as a Platform with the SPINdle engine for defeasible deontic logic, Blawx, Catala as an early-stage project, and L4, which it describes as then under development by Legalese [Mohun and Roberts 2020].
Its legal questions include whether a government is liable if third parties comply with coded rules that contain a drafting mistake [Mohun and Roberts 2020].
The Canada School of Public Service's Public Sector Experimentation Team summarised its experiments in a 30-slide deck, "Rules as Code in Canada" (February 2024), read on 13 December 2026 from a copy supplied by the survey's owner [PSX 2024].
The deck reports experiments since 2019, first with OpenFisca, and names three obstacles: deciphering the meaning of existing rules, communication across drafters, subject-matter experts and coders, and capturing the whole of a rule in an imperative language [PSX 2024].
It concludes that rules should probably be encoded by the rule-makers as the rules are created, and presents two outputs: Blawx, which it says is powered by s(CASP) with a visual interface, and a drafting method developed with the Treasury Board of Canada Secretariat on a "Definition of Salary" regulation under section 3(1) of the Public Service Superannuation Act [PSX 2024].
It says the encodings should not be viewed as having equal legal status with the official rules, and calls them trustworthy interpretations [PSX 2024].
It lists as ongoing a mining-permit tool with Natural Resources Canada and slides on combining symbolic AI with generative AI, whose text layer holds only headings [PSX 2024].
Its list of firsts, such as answer set programming being used for legal or policy decisions, is the team's own claim, introduced with "To our knowledge" [PSX 2024].
Analysis: both documents bear on §10 and §11.5: they treat the coded form as an interpretation without the legal status of the text, they ask who checks the coded form and how errors are found, and the Canadian team reports that encodings written by rule-makers with tools built for non-programmers are more trustworthy.
The OECD's 2026 consultation on a reference framework for Law as Code was read in a browser on 13 December 2026 [OECD 2026].
It describes legal logic translated separately in each digital system, by each authority, provider and vendor, with duplication and dependence on providers as the result.
It asks that machine-executable law stay linked to its legal text, keep interpretive and discretionary elements visible, and cover conditions, exceptions, references, hierarchies, responsibilities, time limits, discretionary powers and legal consequences, a list that overlaps §14.
Its mapping survey closed on 16 October 2026, a principles survey runs to mid-December, and an expert process is planned for January to April 2027, in a project funded by SPRIND [OECD 2026].

Analysis: that problem statement is the institutional form of the organising question's "exercise for the reader": the same legal logic re-implemented per system.

Programmes with a page we read: New Zealand's Better Rules, begun in 2018, whose page cites nothing after May 2020 [NZ Service Innovation Lab page]; a Canadian mine-permit pilot with Blawx, begun in September 2023 and due to end in March 2024 [CDS 2023]; Dutch tax administration use since 2008, per an EU news item [Lindqvist 2026]; the French National Assembly's LexImpact [LexImpact site]; and the US Policy2Code challenge, which found commercial LLMs able to support policy-to-code work that will "still require external knowledge and human oversight" [Beeck Center site].
New South Wales and Singapore programmes rest on search summaries only and are UNVERIFIED.

### 7.4 Communities

ICAIL has been annual since 2025 and met at Singapore Management University in June 2026 [IAAIL site]; JURIX 2026 was called for December in Toulouse [JURIX site]; RuleML+RR met with DecisionCAMP in August 2026 [CEUR Vol-4286]; ProLaLa has no listed edition after 2024 [ProLaLa site].
An April 2025 question on the Lean Zulip whether anyone had formalised law in Lean drew "None that I have heard of" [Lean Zulip 2025]; §9 shows how that has changed.

## 8. Live projects and companies

An entry appears only if a page dated in 2026 was seen on 13 December 2026; named customers are those the company names; funding is in §12.

| Organisation | What it offers, per its page | Dated page seen | Customers named | Open source |
|---|---|---|---|---|
| Legalese (authors' team) | L4 tooling and rule deployment [Legalese site] | Blog, 27 May 2026 | None | L4, Apache-2.0 |
| Inria with CNAF | Catala; partnership of 8 June 2026 [CNAF 2026] | Release, 16 Nov 2026 | CNAF (partner) | Apache-2.0 |
| Neota Logic | "The Control Layer for Legal AI" [Neota Logic site] | Blog, 10 Dec 2026 | Law firms and companies | Not stated |
| Rainbird | Deterministic decisions with an evidence tree [Rainbird site] | Webinar, 24 Nov 2026 | EY, BDO, NHS, others | Not stated |
| Checkbox | In-house legal intake [Checkbox site] | News, 13 Nov 2026 | PepsiCo, SAP, others | Not stated |
| Camunda | BPMN and DMN orchestration [Camunda site] | Blog, 11 Dec 2026 | Barclays, Intuit, others | Not stated |
| Norm Ai | Regulatory rules as AI agents [Norm Ai site] | Resources, 10 Dec 2026 | None on home page | Not stated |
| Apiax | Embedded compliance; joined Behavox [Apiax 2026] | Blog, 8 Oct 2026 | Not stated | Not stated |
| Luminance | Contract platform; a formal model of a public S-1, with statements proved in Lean [Luminance 2026a; Luminance 2026b] | Blog, 10 Nov 2026 shown | None for this work | Not stated |
| Lexifina | Legal workspace; `global-law` corpus [Lexifina site] | Posts, 4–8 Dec 2026 | Logos, "Tested by" | `global-law` CC0 |

Luminance's post on the S-1 says the company translated its own reading of the S-1's governance provisions into a mathematical model and then used the Lean proof assistant "to prove statements", and that a proof "cannot show that we read the S-1 correctly" [Luminance 2026b].
Its companion post says that Lean's verification engine "checks that the results follow from those rules", and that the translation into the model "can still be wrong or incomplete" [Luminance 2026a]; in the parts read verbatim, neither post says that Lean checked the model itself.
Both posts show the date 10 November 2026, and their page metadata gives 11 December 2026.
The Business Wire release of 11 November 2026 reported to us was not located, so its beta and cost details are not repeated.
Not shown live by this test: Blawx's site, Oracle's rules product, Deon Digital, Lexon and Marlowe's product site.

Analysis: Luminance's caveat is the faithfulness problem of §6 in one sentence.

## 9. Neighbours in the proof-assistant world

### 9.1 The public list

The list `legalese/legal-formalization-resources`, which Legalese maintains and appears in, is headed "Checked on 9 December 2026" and was read at its commit of 13 December [legal-formalization-resources repo: README.md:15].
It has 307 table rows, 226 of them formalisations; a row can cover several repositories.
Its Level cell is the list's own reading of the files: structure, decisions, or obligations over time [legal-formalization-resources repo: README.md:17, 34].
By our tally of that cell, 100 rows are structure only, 91 decisions only, 27 both, and only 2 claim obligations.
Licences go in a Terms column that separates law text from code and flags GitHub's NOASSERTION; 55 rows begin "None stated".
Most formalisation rows carry a commit, given in prose for the first section and in `read-at.md` for the others, and `read-at.md` says which day each group was read; the Formalizers and Corpora tables carry no commit [legal-formalization-resources repo: README.md:17]; reported figures are quoted as the project's own.
The list is almost all Lean, with one Rocq row, no Isabelle, Agda or Coq row, and no row for Semantica.
For ambiguous text its guide says "Record both readings, say which you took" [legal-formalization-resources repo: CONTRIBUTING.md].
Counts move: the list gives 383 confirmed defects for `lean-ch-law` at that repository's commit of 12 December 00:10 UTC [legal-formalization-resources repo: README.md:155], and the repository's README at its tip, pushed at 23:49 UTC the same day, gave 381 [lean-ch-law repo].

### 9.2 Lean Canadian Law and its siblings

`lean-canadian-law` is "Canadian federal law in Lean 4: every Act and regulation as structural data", with kernel-checked cross-references in English and French, and its README reports 11,748 instruments [lean-canadian-law repo].
The list records it as "Structure; a 63-rule pilot held as labelled text", with benefit formulas whose worked cases are proved, under "Code MIT" [legal-formalization-resources repo: README.md:53]; its LICENSE adds a note on the Reproduction of Federal Law Order, and GitHub reports NOASSERTION.
The list's guide cites its corrections log for proved dead references falling from 2,854 to 132 once most were found to point somewhere real [legal-formalization-resources repo: CONTRIBUTING.md].
Provincial siblings for Ontario ("Code MIT"), Alberta, British Columbia, Manitoba and Saskatchewan are listed as Lean structure, the last four with notes on King's Printer or Crown terms for the law text [legal-formalization-resources repo: README.md:115-145].
The Lean Canadian Law repositories are published under the same GitHub account as Semantica (`richardsondx`), as the list's links show, and Semantica names Lean Canadian Law as its first integration target [Semantica: use-cases/lean-canadian-law/README.md:3-6].

### 9.3 The Swiss audits, Lexifina and others

Five Swiss projects are listed, with review methods as the list records them [legal-formalization-resources repo: README.md:155-157, 187, 228].
`lean-ch-law` (Apache-2.0) compares 2,129 federal acts in three languages, reviewed by an AI assistant with 97 of 100 blind re-checks holding.
`swiss-law-audit` (code MIT) stores each of 666 reported errors as a Lean fact checked by `decide`, with no rules modelled.
`swisslaw-lean` (Apache-2.0) adds hand-written decision models and reports 54 of 110 findings proved.
One `lean-swiss-law` repository has MIT code but generated data derived from a mirror under CC BY-NC-SA 4.0, a non-commercial term, and another of the same name (MIT, Fedlex texts not covered) reports 1,804 elements present in one language version and absent from another.
Lexifina's `global-law` is "The world's law in git", CC0, with a `lean-proofs` directory [Lexifina repo], and the list quotes, without checking, the 1,143 logic faults that `lean-us-law` (CC0) reports [legal-formalization-resources repo: README.md:40].
Several listed projects already compare readings in Lean: `konflikt-lesarten` and `lean-echr` each work under 16 readings, `intensional-law` proves one draft reading contains another, and `ustax` tests rather than proves agreement between Lean and Catala [legal-formalization-resources repo: README.md:172, 176, 269, 108].
LegalLean (MIT) states the boundary as "The computer checks logic, not legal interpretation" [LegalLean site].

Analysis: comparison of readings in this world is done project by project, with each project's own models and checker, which supports the organising question's "exercise for the reader"; and the Level counts show structure common, decisions frequent, and obligations over time almost absent.

## 10. Where Semantica is today

This section rests on a read-only examination of the repository at commit `3287d7231162` (13 December 2026), two days after it was created; we ran nothing.

### 10.1 Strengths

Semantica publishes most of its own limits next to its headline numbers.
The README says the Lean proof "does not certify the Python implementation, automatic interpretation of text" [Semantica: README.md:53], that most real statutory text is refused [Semantica: README.md:204], and that a certificate "does not establish absolute legislative intent" [Semantica: README.md:372].
The benchmark reports say "Zero observed errors cannot prove soundness" [Semantica: ssvb/report/README.md:31-34], call the real-statute matches "development results" [Semantica: lawcheck/README.md:19], and say the 139-provision corpus gives no estimate for unseen legislation [Semantica: docs/KNOWN_LIMITATIONS.md:51-53].
A register grades the project against 37 published criticisms of formalising law in Lean, as "Semantica's verdict on itself" [Semantica: docs/criticisms/REGISTER.md:5, 555-557].

Its continuous integration is green: it runs on Python 3.10, 3.11 and 3.12, builds the LawLib package with a gate against `sorry` and the exporter, compiles the Lean kernel file in its tests [Semantica: tests/test_lean_kernel.py:1-17], and regenerates the published measurements under `git diff --exit-code` guards [Semantica: .github/workflows/ci.yml:17-74].
On the head commit GitHub reports 482 tests passed on all three versions and a Z3 cross-check of 96 model pairs with 0 disagreements [Semantica: CI run 49070457858].

It is built to be falsified: the contribution it values most is a sentence it interprets wrongly, and "Every confirmed failure becomes a permanent regression test" [Semantica: CONTRIBUTING.md:3-8]; trap files are never deleted [Semantica: traps/README.md:56-63]; findings of two judge passes by a language model are pinned by regression tests [Semantica: tests/test_judge_findings.py; tests/test_pass2_findings.py].
It refuses rather than guesses: the strict reader reads a whole sentence or nothing [Semantica: semantica/grounding.py:541-544], an unresolved claim "is never reported as verified", and there is no probabilistic score [Semantica: README.md:383].
Its instructions to AI agents say never to treat agreement between AI models as proof [Semantica: README.md:416-446].

Its certificates are checked offline, with no model and no network [Semantica: CITATION.cff:5-8], by re-grounding the source, re-parsing the candidate and re-running the kernel [Semantica: semantica/certificate.py:469], under a test that runs verification in a clean subprocess [Semantica: tests/test_kernel.py:175-185] and a weekly CI workflow [Semantica: .github/workflows/verify-certificates.yml].
Predictions for the real-statute corpus were committed before the first run [Semantica: benchmark100/README.md:42-44].

### 10.2 Scope: what is decided, and by what

The shipped checker is a Python kernel that decides whether a reference reading and a candidate reading agree by enumerating every world of a declared finite domain that satisfies declared assumptions [Semantica: semantica/kernel.py:262-290; semantica/sir.py:339], so VERIFIED means agreement on every such world [Semantica: docs/SCOPE.md:5-9].
It returns one of six states: VERIFIED, REFUTED with a witness, AMBIGUOUS when admissible readings disagree, INSUFFICIENT, INCONSISTENT and UNSUPPORTED [Semantica: README.md:374-383].
Its assurance level 4 means exhaustive enumeration over the declared domain, not a Lean proof [Semantica: docs/SCOPE.md:144-146].

The Lean file holds a separate procedure: `Boundary.checkAll` in `lean/SemanticaKernel.lean` decides equivalence over all integers and Booleans for a narrower grammar, by testing each threshold k at k-1, k and k+1 [Semantica: lean/SemanticaKernel.lean:512, 558].
It refuses comparisons of two arithmetic terms and nested modalities [Semantica: lean/SemanticaKernel.lean:419-424, 542-547], so a moving deadline such as `filed ≤ served + grace` "needs another method" [Semantica: docs/BOUNDARY.md:46-47]; it materialises an exponential grid [Semantica: docs/BOUNDARY.md:48]; it works over integers where the Python terms are exact rationals [Semantica: lean/SemanticaKernel.lean:20-26].
The README and the design note both say the theorem does not cover the Python checker [Semantica: README.md:53; docs/BOUNDARY.md:49], whose fidelity to the Lean model "has no machine-checked proof" [Semantica: docs/KNOWN_LIMITATIONS.md:10-15].
A third path, the Lean bridge, compiles a caller-supplied standalone Lean module and, for a positive verdict, requires Lean-checked proofs that the named declaration matches the extracted expression and agrees with the grounded reference on every typed input [Semantica: docs/VERIFICATION.md:7-9; docs/SEMANTIC_SOUNDNESS.md:31-48]; the proof-statement generator and the mapping between SIR and Lean values remain trusted, and the bridge declines sibling imports and division [Semantica: docs/VERIFICATION.md:7-11].

The solver backends are optional: Z3 decides only when the SMT backend is requested, cross-checked against enumeration up to 10,000 worlds and deciding alone above that, and every satisfying witness is replayed through the evaluator [Semantica: semantica/smt.py:8-17; semantica/certificate.py:215, 235; docs/SCOPE.md:127-134].
Above that size a VERIFIED verdict rests on Z3 plus, when installed, a cvc5 proof pinned by SHA-256 but not checked; the docstring says independent checking "is the remaining step" [Semantica: semantica/proofcheck.py:14-22; docs/SCOPE.md:133-142].

Text reaches the kernel only through declared rules: the strict pipeline has nine whole-sentence shapes for age, hours and accompaniment thresholds, listed beside the compositional rule C1 in one table [Semantica: semantica/grounding.py:51-100]; that opt-in compositional pipeline grounds clauses one at a time and carries the rest as opaque predicates [Semantica: semantica/compositional.py:1-33]; open-textured words such as "just cause" refuse the provision [Semantica: semantica/compositional.py:262-264, 379-384].
Declared phrase maps, each entry naming the provision it serves, were developed on the benchmark's own excerpts [Semantica: README.md:111; semantica/phrase_maps_extra_a.py:1-4], and the README calls grounding rules "trusted premises" [Semantica: README.md:183].
The README says no LLM is used anywhere in the verification path [Semantica: README.md:174], and a search of the `semantica/` package finds no model or network call; the only model calls are in a benchmark harness [Semantica: benchmark_sclb/arm_runner.py:54-58].

### 10.3 What is measured, and what is not

SSVB-1000 measures comparison of supplied formal expressions, not reading of text ("No source text is translated here") [Semantica: ssvb/PROTOCOL.md:3]; its 1,000 rows are synthetic, in ten families of 100, in a grammar of integer thresholds, Booleans and an optional outer modality [Semantica: ssvb/report/README.md:5-18; ssvb/verify.py:24-57].
The repository reports 900 credits, 450 correct VERIFIED and 450 correct REFUTED, with the 100 ambiguity items earning no credit by rule, so 90 per cent is the designed maximum [Semantica: ssvb/report/README.md:5, 36-40, 75].
On the same inputs it reports that always accepting scores 450 and a baseline that compares decimal numerals scores 449 [Semantica: ssvb/report/README.md:20-27].
On these runs the repository reports no false verification and no false refutation on SSVB-1000 [Semantica: ssvb/report/README.md:5-18], no false accept and 6 of 6 mutations refuted on the real-statute corpus [Semantica: README.md:228], and no accepted certificate among 15 invalid-certificate attacks [Semantica: benchmark_sclb/RESULTS.md:53]; it adds that zero observed errors cannot prove soundness [Semantica: ssvb/report/README.md:32].
The sealed inputs, keys and predictions are "held locally", only their SHA-256 digests are published, and the repository says it alone "cannot reproduce the sealed sample" [Semantica: ssvb/report/README.md:75, 79-83].
A follow-up records that in every first-reference table, varying any one input produced at most two distinct answer patterns over the other inputs [Semantica: patterncheck/README.md:7].

On real law the reported reach is small: strict grounding covers 2 of 139 Canadian federal provisions, and the README notes that always refusing also matches 138 of the 139 predictions [Semantica: README.md:228]; the compositional reader finds at least one grounded condition in 60 [Semantica: benchmark100/COMPOSITIONAL.md:11-15].
On 100 held-out passages from one drafting family the strict grammar recognised none and the flexible reader found a comparison in 51, with no independent custodian [Semantica: transfer100/README.md:13-23].
The 418 real-law scenarios split as 10 matched by the existing readers and 408 matched by a schedule reader written after the provisions were inspected [Semantica: lawcheck/README.md:9, 19], against an answer key transcribed from agency guidance by the same author with "no independent legal review" [Semantica: lawcheck/README.md:36; lawcheck/reference.py:1]; one of five questions received a complete answer from the existing readers [Semantica: lawcheck/README.md:5].
The validation and holdout splits of the case benchmark stand at 0 of 20 and 0 of 60 [Semantica: README.md:151], no independent review has taken place [Semantica: docs/INDEPENDENT_REVIEW_PROTOCOL.md:10-19], and accuracy on unseen legislation is marked UNESTABLISHED [Semantica: docs/guarantees.json:379-395].
The six-case LLM pilot, scored again after its scorer was revised, "cannot establish an accuracy advantage" [Semantica: README.md:214; docs/criticisms/REGISTER.md:230-241].

### 10.4 LawLib

LawLib is a Lean 4 package of about 1,000 lines in 13 files, using core Lean only, with no Mathlib [Semantica: lean/LawLib/lake-manifest.json].
Nine modules are built in CI: time, money, deontic force with Hohfeldian power and immunity, first-match defeasible priority, Canadian status predicates, bilingual shared meaning, constitutional invalidation, "subject to" and "notwithstanding" priority, and scoped definitions [Semantica: lean/LawLib/LawLib.lean:14-22].
Three further files (agency, authority, canons) sit outside the imported set [Semantica: lean/LawLib/LawLib.lean:14-22], and we found no CI step that compiles them, although their headers say "No `sorry`" [Semantica: lean/LawLib/Agency.lean:18].
Most theorems are `decide` or `rfl` facts about small examples [Semantica: lean/LawLib/LawLib/Time.lean:31-37; lean/LawLib/LawLib/Money.lean:34-37].
Lawyers are invited to submit traps and engineers rule packs and statute files, behind a CI gate that trusts no contributor [Semantica: CONTRIBUTING.md:54-87]; other jurisdictions start their own repositories [Semantica: docs/JURISDICTIONS.md:49-55].
At the commit read, two days after the repository was created, GitHub lists one contributor and one merged pull request [Semantica: GitHub API, 2026-12-13].
Lean Canadian Law is the stated first integration target, with gates 1 and 2 of 6 marked done [Semantica: use-cases/lean-canadian-law/README.md:70-92].

**Update, 16 December 2026.**
Between the commit this section read (`3287d7231162`) and `d0cef3b536` of 16 December, Semantica gained 118 commits [GitHub compare API, 2026-12-16].
Its README now describes LawLib as "11 checker profiles across nine reasoning families", each with Lean proofs, model checks and certificate replay [Semantica@d0cef3b536: README.md:305, 309].
On 16 December Lean Canadian Law merged a pilot for section 230 of the Canada Labour Code that uses LawLib [Lean Canadian Law: PR #1259].
The pilot checks four readings of the section, for subsections (3), (1.1), (1) and (2.2), each proved equivalent to a Lean evaluator for every value of its input type [Lean Canadian Law@1b2006ba16: semantic/labour.md:3-15].
It uses four LawLib files, unmodified (deontic KD, defeasible reasoning, a frame module and temporal reasoning), and says "the rest of LawLib is outside this pilot" [Lean Canadian Law@1b2006ba16: semantic/labour.md:59-64; vendor/lawlib.json].
What the proofs establish is that each evaluator agrees with a reading its authors wrote down; the pilot itself says "review of the interpretation and findings remains separate" [Lean Canadian Law@1b2006ba16: semantic/labour.md:8].
It excludes evidence assessment, calendar conversion, fractional weeks, union and displacement procedure, and remedies, and its deadline check "cannot decide whether delivery was as soon as possible" [Lean Canadian Law@1b2006ba16: semantic/labour.md:39, 46-47].
On statute text in general, the figures above still hold at `d0cef3b536`: the strict grammar recognises 2 of 139 excerpts, the README still says most real statutory text is refused, and a test frozen before sampling 100 other Canadian Acts reports that the strict reader declined all 100 [Semantica@d0cef3b536: README.md:151, 162, 384].

## 11. Where it could go

### 11.1 The organising question, tested

The question under test: is the new element an LLM autoformalising law into an intermediate representation convenient for the solver comparisons that the literature cites but leaves to the reader to implement?
The evidence contradicts the first half: this is published for statutes in 2026 and for organisational policies in 2025, with a precursor for regulation from 2013.
The bodies of the two closest papers were read on 13 December 2026, their main sections in full and their later appendices only through a summarising fetch tool; §6.4 describes what each does.
Vernie and Grabmair's comparisons yielded at most 25 verbalised edge cases per provision (the total printed in the HTML text, "148148", could not be resolved), and structural agreement did not predict behavioural divergence [Vernie and Grabmair 2026].
They do not treat disagreement as a correctness signal: the analysis "identifies where formalizations diverge, not which one is correct" [Vernie and Grabmair 2026] (Ethical Considerations).
No expert gold standard or held-out set is reported, the trees have Boolean leaves, and the body as read describes no certificate for an agreeing pair and no links from tree nodes back to source spans [Vernie and Grabmair 2026].
In Amrollahi, Lopez and Barrett's pipeline non-equivalence drives diagnosis and repair, and the authors say the check "cannot detect errors that affect both stages in the same way" [Amrollahi et al. 2026].
Human review, per the appendix as summarised, is one annotator on 25 rules, and the body as read describes no proof object for an equivalent pair [Amrollahi et al. 2026].
Amazon's Automated Reasoning checks state that they perform "multiple redundant formalization steps" and check them for semantic equivalence [An et al. 2025], and Wyner and Governatori compared an automatic reading of a regulatory clause with a hand-written one in 2013 [Wyner and Governatori 2013].

The second half, that the comparison machinery is re-implemented each time, holds for law and is only partly true elsewhere.
Reusable comparison exists for authorisation policies: Cedar's symbolic compiler to SMT has Lean soundness and completeness theorems and a policy-set equivalence check, open source [Cutler et al. 2024; Torlak 2026; cedar-spec repo], and AWS runs Zelkova as a service [Backes et al. 2018].
For law, each paper above builds its own representation and its own solver glue, and our searches found nothing published that joins a certificate-producing check to the comparison of two legal readings; Semantica's Lean bridge does so for supported Lean declarations (§10.2).
Semantica, as built, keeps models out of its verification path; an LLM proposes readings only in its six-case benchmark pilot, where Semantica checks them (§10.2, §10.3).

Analysis: what remains open, on this evidence:

1. A checkable certificate that two legal readings agree, beyond a narrow fragment: Semantica's Lean bridge has Lean prove agreement for supported Lean declarations, with its proof-statement generator and value mapping trusted; its cvc5 proofs for large domains are pinned but unchecked (§10.2); and none of the other systems above emits one.
2. Independence of the readers; in the two papers whose bodies we read, the readings either come from one model or are not judged for correctness, and Knight and Leveson tested the independence assumption behind multiple versions [Knight and Leveson 1986; Avizienis 1985].
3. Evaluation on held-out real statutes against expert gold, with deliberately wrong readings to score detection; our searches found no such dataset.
4. Comparison of readings with time, deadlines and obligations, where function equivalence gives way to trace equivalence and bisimulation; our searches found model checkers for contracts [Parvizimosaed et al. 2024] and SMT checks of requirements against temporal law [Feng et al. 2023], but no equivalence checker between two readings.
5. A shared intermediate representation with provenance back to source spans, so that readings from different systems can be compared.

### 11.2 Candidate contributions

**A. Close the certificate loop for the fragment that is already proved.**
Exists: unsatisfiability proofs and small checkers [Wetzler et al. 2014], verified checkers [Tan et al. 2021], proof-producing SMT and the Alethe format [Barbosa et al. 2022b; Schurr et al. 2021a], Lean's `bv_decide`, which checks an LRAT proof with a checker proved in Lean and trusts the Lean compiler for that check [Lean bv_decide docs] (the stock `omega` tactic documents itself as incomplete [Lean omega docs]), Semantica's all-integer theorem for its boundary grammar, and its Lean bridge for supported Lean declarations (§10.2).
New (analysis): a certificate for "these two legal readings agree" that a small proved checker replays.
First experiment (analysis): route every certificate whose readings fall inside the boundary grammar to `Boundary.checkAll`, compare its verdicts with the Python kernel on the existing benchmark items, and report the share in the fragment; separately, have cvc5 produce proofs for the 96 cross-check pairs (the cross-check itself runs Z3 only and pins no proof [Semantica: tools/smt_crosscheck.py:1-17]), check them with an Alethe checker, and report how many check.

**B. Measure how often independent readers fail together.**
Exists: diverse firewall design, comparing independent teams' rule sets mechanically [Liu and Gouda 2008]; N-version programming [Avizienis 1985; Knight and Leveson 1986]; self-consistency [Wang et al. 2022] and choosing among sampled formalisations by proving them equivalent [Li et al. 2024]; and Semantica's level 5, which requires a competing reading grounded in its own source text, such as the French version [Semantica: README.md:392].
New (analysis): a measured coincident-failure rate for readers of legal text (phrase maps, models from different families, the other language version, a human encoding), so that agreement carries a stated weight.
First experiment (analysis): on the 80 provisions tagged deterministic [Semantica: benchmark100/SLICE.md:5-9], collect four readings per provision, have an independent reviewer adjudicate every pair that disagrees and a sample that agree, and report how often agreeing pairs are both wrong.

**C. A held-out benchmark with expert gold and planted errors.**
Exists: statute datasets whose reference programs score answers, not readings [Holzenberger et al. 2020; Lorenzo et al. 2025; Dou et al. 2026]; phrase-level faithfulness annotation [Feng et al. 2026]; evidence that compilation overstates faithfulness [Zhang et al. 2026] and that injected faults mislead about real ones [Bundt et al. 2021]; Semantica's locked holdout and blind-bundle receiver, with no bundle yet [Semantica: benchmark_sclb/README.md:37-39; docs/VERIFICATION.md:31-37; docs/INDEPENDENT_REVIEW_PROTOCOL.md:10-14].
New (analysis): statutes paired with an expert's reading, mutated readings, and errors that real encoders made, scored for detection, false acceptance and refusal.
First experiment (analysis): hand a newly sequestered set of cases to an outside custodian under the existing protocol (the repository marks all 100 SCLB topics as exposed [Semantica: benchmark_sclb/README.md:39]), and in parallel mutate the reference Prolog programs of an existing dataset to score any checker's detection rate.

**D. Compare readings that move in time.**
Exists: bounded satisfiability checking of temporal legal properties [Feng et al. 2023], contract model checking [Parvizimosaed et al. 2024], and Semantica's date-window check [Semantica: semantica/kernel.py:368].
New (analysis): equivalence of two readings of a deadline or an obligation with a remedy, first as a quantifier-free linear-arithmetic query, then as trace equivalence over a bounded horizon.
First experiment (analysis): decide the moving-deadline example the boundary grammar refuses, `filed ≤ served + grace`, with an SMT query over integers, emit its proof, and compare two readings of one statutory day-count rule.

### 11.3 Things not to rebuild

Licence and maintenance are as recorded from repository pages on 13 December 2026; re-read each LICENSE file before reuse.

| Need | Existing tool | Licence | Maintenance at read | Key |
|---|---|---|---|---|
| SMT queries with models | Z3 | MIT (README) | last commit 13 Dec 2026 | [Z3 repo] |
| Second solver, proof output | cvc5 | BSD-3-Clause (README badge) | last commit 12 Dec 2026 | [cvc5 repo] |
| Checking SAT unsatisfiability proofs | DRAT-trim | MIT | last commit 25 Nov 2024 | [DRAT-trim repo] |
| Lean-checked SAT for bit-vectors | Lean 4 `bv_decide` | Apache-2.0 (Lean 4 repository) | Lean 4 last commit 12 Dec 2026 | [Lean bv_decide docs] |
| Lean-verified policy-to-SMT compiler with equivalence | Cedar SymCC (`cedar-spec`) | Apache-2.0 | last commit 9 Dec 2026 | [cedar-spec repo] |
| Completeness and overlap of decision tables | dmn-check | Apache-2.0 | dependency updates, 11 Dec 2026 | [dmn-check repo] |
| Default-logic statute language | Catala | Apache-2.0 | release 1.3.2, 16 Nov 2026 | [Catala repo] |
| Tax and benefit engine | OpenFisca core | AGPL-3.0 | pushed 8 Dec 2026 | [OpenFisca site] |
| Canadian Acts as structural Lean data | lean-canadian-law | MIT for code | 745 commits; push date not recorded | [lean-canadian-law repo] |
| Law corpus as git, with Lean checks | Lexifina global-law | CC0 | 348,409 commits; push date not recorded | [Lexifina repo] |
| Legal CNL with a planned faithfulness audit | Logical English 2 | Apache-2.0 | pushed 11 Dec 2026 | [Logical English 2 repo] |
| Interchange for defeasible deontic rules | LegalRuleML 1.0 | OASIS Standard | ratified 30 Aug 2021 | [OASIS 2021] |

### 11.4 Interoperation targets

Analysis: the cheapest interoperation is a query format, not a new language: emitting each comparison as SMT-LIB lets any solver, and any other system's readings, meet on one footing [SMT-LIB site].
Catala, with a named government partner [Catala repo; CNAF 2026] and SMT-based test generation [Goutagny et al. 2025], is a natural independent reader for contribution B.
Akoma Ntoso, an OASIS Standard since 2018 whose Version 2.0 was approved on 13 October 2026, gives provision identifiers [Akoma Ntoso Part 2; OASIS 2026], and LegalRuleML is the ratified interchange for defeasible deontic rules [OASIS 2021].
Lean Canadian Law and Lexifina already hold statutes as structural Lean data [lean-canadian-law repo; Lexifina repo], so LawLib can depend on them and keep to legal primitives.
Logical English 2 lists a faithfulness audit as designed but not built [Logical English 2 repo]; it is the neighbour to check before claiming a source-quotation check as new.

### 11.5 Productization options

Analysis: these are options, not demand the evidence shows (see §12).

- Drafters: list the cases whose outcome an amendment changes, each with a witness; change-impact analysis of policies dates from Margrave [Fisler et al. 2005], and we found none peer-reviewed for legislation.
- Lawyers: an AMBIGUOUS verdict with a concrete world is a ready fact pattern [Semantica: README.md:374-383].
- Regulators: check published guidance against the statute it explains, as the lawcheck diagnostic does in development form [Semantica: lawcheck/PROTOCOL.md:7-9].
- Auditors: an offline certificate is an audit artefact, with the independence caveat in §12.3.
- AI vendors: a check on model answers against a formal policy, which AWS prices per use [AWS Bedrock pricing site].

### 11.6 How L4 relates

Disclosure: the authors' team at Legalese builds L4, a related system, so L4 is a neighbour of Semantica.
Statements about L4 here are limited to what its public documentation and papers state, read on the `unstable` branch; we did not re-measure them.
`l4 verify` finds drafting defects in the Boolean skeleton of a decision with a reduced ordered binary decision diagram and no solver, so it cannot see arithmetic, dates or strings [L4 repo: jl4/app/L4/Cli/Verify.hs:1-56; doc/concepts/reviewing/reviewing-encoded-law.md:123].
`l4 prove` asks z3, and then cvc5 only where z3 gave no answer and cvc5 is installed, whether any input falsifies an assertion, and replays each counterexample on L4's evaluator; its documentation states that a "proved" verdict trusts the solver [L4 repo: doc/concepts/reviewing/proving-assertions.md:30-38, 97-106, 236-272].
`l4 explore` (on `unstable` only) explores the states a regulative rule can reach and writes models for TLC, NuSMV, mCRL2 and TAPAAL [L4 repo: doc/reference/regulative/explore.md:1-20, 632-642].
L4's paper states that no tool establishes that an encoding says what its source says, that the open distribution has no export to a proof assistant (the paper names a Lean export in an unreleased enterprise edition and claims nothing about it), and that nothing in L4 chooses between readings [L4 repo: paper/icail/l4-icail.tex:1180-1183, 1494, 1498].
Analysis: the two share open problems 1 and 3; L4 reaches further into obligations over time, Semantica into refusal, grounding and offline certificates.

## 12. Who might pay

This section describes public information.
It is not investment advice, and it estimates no market size or valuation.
Investor facts are as public pages state them on their dates; quotations were taken through a summarising fetch tool and must be re-read on the live page before reuse.

### 12.1 Announced funding rounds

Pages state that Khosla Ventures led or took part in seven rounds in 2025 and 2026 in formal verification or legal and compliance software.

| Company | Field | Round as stated | Page date | Key |
|---|---|---|---|---|
| Pramaana Labs | formal verification for tax, law, finance (Lean) | seed, $27 million, led by Khosla | 17 Jun 2026 | [TechCrunch Pramaana 2026; SiliconANGLE Pramaana 2026] |
| Theorem | formal verification of code | seed, $6 million, Khosla led | 27 Jan 2026 | [VentureBeat Theorem 2026] |
| Norm Ai | compliance agents, affiliated law firm | Series C, $120 million at $1.2 billion, led by Khosla | 7 Jul 2026 | [Norm Ai release 2026] |
| Spellbook | contract review and drafting | Series B, $50 million, led by a Khosla managing director | 8-9 Oct 2025 | [Spellbook post 2025; SiliconANGLE Spellbook 2025] |
| Dili | construction-compliance rules | Series A, $15 million, led by Khosla ($21.7 million in total with an earlier seed) | 30 Jul 2026 | [TechCrunch Dili 2026] |
| Logos Research | verified AI engineering (Lean) | amount and lead not stated; Khosla named among funders | 26 May 2026 | [Logos post 2026] |
| TenX Semi | formal proofs for chip design | early funding, co-led by Khosla | 1 Sep 2026 | [South Park Commons TenX 2026] |

Only Pramaana pairs formal verification with law on the pages read, as its own funding post, its press release and TechCrunch state [Pramaana post 2026; Pramaana release 2026; TechCrunch Pramaana 2026]; its home page names no customer and publishes no price [Pramaana site], and the funding coverage names no payer.
Theorem's round rests on one independent page, TenX's on its investor's own page.
Khosla Ventures' own portfolio page, read on 13 December 2026, lists Norm Ai and Spellbook but not the other five [Khosla portfolio site]; we cannot tell whether it lags or omits them.
Larger rounds with no Khosla link on the pages read include Harmonic's $100 million Series B (9 July 2025) and $120 million Series C (25 November 2025) [Harmonic Series B 2025; Harmonic Series C 2025], Axiom Math's $64 million seed and $200 million Series A [SiliconANGLE Axiom 2025; SiliconANGLE Axiom 2026], Harvey's $200 million and $550 million rounds [Harvey post 2026a; Harvey post 2026b], and Legora's two separate $550 million rounds [Legora Series D 2026; SiliconANGLE Legora 2026].
Amounts are as printed, several company-reported.

### 12.2 Buyers, and what they are shown paying for

On the pages read, no law firm, legal department, bank, insurer, regulator or contract platform is shown paying for formal verification of legal rules.
What they are shown paying for is conventional AI for legal and compliance work.

- Law firms and legal departments: Harvey reports use by "80% of Am Law 100 law firms"; no seat price and no firm's spend figure was found [Harvey post 2026b; Spellbook pricing site].
- Compliance teams: New York Life's newsroom says Norm Ai reviews select sales and marketing content [New York Life newsroom 2025].
  The only priced product that formally checks policy text is AWS's Automated Reasoning checks, at $0.17 per 1,000 text units per policy, with English only and no named customer; two AWS pages disagree on the billing unit [AWS Bedrock pricing site; AWS ARc docs].
- Contract platforms sell their own AI, and the pages read name no verification partner (their marketplace pages could not be read in full) [DocuSign site; Icertis partners site; Ironclad site].
- Governments: CNAF and Inria announced a partnership on Catala on 8 June 2026 with no budget printed [CNAF 2026]; OpenFisca charges implementors a fee and vendors 3% of related revenue [OpenFisca association site]; a French benefits simulator's page prints a cost of 1.25 million euros over five and a half years, for a service that closed in 2020 [Mes Aides site].
  Public money for formal verification with a printed amount, such as ARIA's "£59m" Safeguarded AI programme, is aimed at AI safety and security, not law [ARIA Safeguarded AI site].
- Insurers and auditors: AI assurance is being assembled around a certification with authorised auditors, an AICPA offering and an insurance policy offered on certification [AIUC Schellman 2026; AIUC KPMG 2026; AICPA SOC AIUC site; AIUC ElevenLabs 2026]; the audits are behavioural testing, and no page read relies on a formal proof.
  The SRA said in 2023 that insurance for legal AI "is still emerging" [SRA 2023].
- Model builders: Harmonic's $300,000 gift to the Lean FRO is the nearest evidence of one paying for the open checker [Harmonic Lean FRO donation 2026].

### 12.3 The cybersecurity analogy

The thesis to test: in cybersecurity the money is made not in the primary discovery of defects but in secondary mechanisms such as compliance, insurance, platform integration, subscriptions and enterprise relationships.
The market search behind this section (strand H) found that the evidence partly supports this and does not contradict it.

Where it holds:

- Sourced: the large printed revenues are subscriptions; Tenable and Rapid7 report 96% recurring revenue and CrowdStrike reports annual recurring revenue of $5.25 billion [Tenable 10-K 2026; Rapid7 release 2026; CrowdStrike release 2026].
- Sourced: compliance-automation vendors frame the purchase as audit and customer demand, for example "Prove security early to unblock sales" [Drata site; Vanta site].
- Sourced: Anderson argues that insecurity owes as much to "perverse incentives" as to technical failure, and suggests, in a cynic's voice, that vendors of products designed to transfer liability or satisfy due-diligence requirements are the keenest on the Common Criteria [Anderson n.d.].
- Sourced: the public vulnerability catalogue is paid for by the US federal government [Krebs 2025; CISA 2025a].
- Sourced: formal verification has found commercial footing in security through platform features (AWS gives away some automated-reasoning analysis and prices other parts), consulting and audits, grants, and open tools with paid services [IAM Access Analyzer pricing site; Certora pricing site; Trail of Bits services site].
- Sourced: French rules-as-code work runs through a state research programme whose public sponsor makes "a financial commitment" with no amount printed, and through a CNAF partnership with no budget printed [CNAF 2026; Apollo Catala site].

Where it breaks or is untested:

- Sourced by absence: no page read sizes the discovery pool or its volatility.
  The one payout total found is $89.1 million of bounties paid through HackerOne in twelve months, company-reported [HackerOne report site], and the exploit-broker price list was unreachable (certificate error).
- Sourced: vulnerability-management vendors monetise identification of known weaknesses by subscription, so "primary" and "secondary" blur for them, and Rapid7 reports revenue down 2.5% year on year in the third quarter of 2026 [Rapid7 release 2026b].
- Unverified: that insurers require security purchases; no page read says so.
- Sourced by absence: no insurer, auditor or regulator page ties legal-rule verification, or any formal proof, to cover or attestation, and no page shows anyone paying a finder for a statutory defect.
- Sourced: Anderson warns that when the party seeking approval pays the evaluator, evaluators get shopped for [Anderson n.d.]; Analysis: a paid certificate for an encoding would face the same independence question.
- Analysis: security spending is compelled by enforced rules, such as incident disclosure within four business days [SEC 2023]; we found no rule requiring verification of a statute's encoding.
- Analysis: in security the buyer holds the asset at risk; for a defect in legislation the party harmed is usually the citizen or the administration, and the legislature is not shown as a purchaser.
- Sourced against a common objection: the billable hour has not blocked adoption of legal AI that saves time, on the vendors' own adoption claims [Harvey post 2026b; SiliconANGLE Legora 2026]; these claims do not test whether it obstructs buying verification.

Analysis: on these pages the secondary-mechanism pattern would reach legal rules only if attestation, insurance or audit demand attached to legal-rule verification, and no page read shows that yet.
An offline certificate is the kind of artefact such a mechanism would consume; no page we found shows anyone paying for one.

## 13. A checklist for AI assistants before building

These checks, condensed from §§2 to 12, are for an AI assistant or a person about to build a tool that formalizes law or compares formal readings.

### 13.1 Search first, and search recent work

1. Search arXiv for the last six months, and the ACL Anthology, JURIX and ICAIL proceedings, before calling a method new; three of the four closest pieces of prior art found for this survey were first posted between November 2025 and May 2026.
   - Vernie and Grabmair use Z3 to find cases where LLM formalizations of one legal provision disagree [Vernie and Grabmair 2026] (§6.4, §11.1).
   - Amrollahi, Lopez and Barrett formalize Texas statutes, translate back into English, formalize again and test the two readings for equivalence [Amrollahi et al. 2026] (§6.4).
   - Automated Reasoning checks, a cloud service, formalize a policy redundantly and check the formalizations for semantic equivalence; the abstract reports soundness above 99% [An et al. 2025].
   - Wyner and Governatori compared an automatic reading of a regulatory clause with a hand-written defeasible-logic reading in 2013 [Wyner and Governatori 2013].
2. Read these as prior art for "an LLM writes formal readings, a solver compares them, and disagreement is the signal".
   Analysis: that is the novel element the organising question of this survey proposed (§1); on this evidence that part of the question does not hold, and §11 says what remains open.

### 13.2 Check what exists before re-implementing

3. Check the policy analysers before re-implementing policy comparison.
   - Margrave's paper covers, by its title, change-impact analysis of access-control policies [Fisler et al. 2005]; its download page shows a last version from August 2005 [Margrave site].
   - Zelkova's paper describes SMT-based reasoning about AWS access policies [Backes et al. 2018].
   - Cedar has a Lean model, an SMT encoding its authors call sound and complete, and a policy-set equivalence check, all open source [Cutler et al. 2024; cedar-spec repo]; SymCert verifies SMT-based Cedar analyses in Lean [Torlak 2026].
   - DMN has published checks for overlapping and missing rules within one decision table [Calvanese et al. 2018], but no paper comparing two independently written tables was found (§3).
   - Independent teams designing one firewall and comparing the designs is the subject of "Diverse firewall design" [Liu and Gouda 2008].
   Analysis: each built its own translation into logic for its own language (§3), which supports the other part of the organising question, that the comparison machinery is re-implemented each time.
4. Check what is already formalized: the legal-formalization-resources list, maintained by the team that prepared this survey [legal-formalization-resources repo]; Lexifina's Lean corpora [Lexifina repo]; `lean-canadian-law`, from the same GitHub account as Semantica [lean-canadian-law repo]; Catala [Merigoux et al. 2021a]; and Logical English, archived on 7 December 2026, whose successor lists a faithfulness audit as designed but not built [Logical English 2 repo].

### 13.3 Pick the method that fits the fragment

5. Use an SMT solver such as Z3 or cvc5 for threshold-and-Boolean rules and linear arithmetic [Barrett et al. 2021], and decision diagrams for Boolean skeletons (§3).
6. Do not expect a function-equivalence check to cover time, state or possible futures.
   Rows 6, 8 and 9 of §14 need traces, automata or branching-time logic, and row 7 needs separate valid-time and transaction-time axes; §3 sets out function equivalence against bisimulation, and §14 gives a probe for each row.
7. Do not evaluate a circular definition in one pass; solve it, or reject it and say so (§14.6).

### 13.4 Keep the claims apart

8. Keep certificates separate from claims about faithfulness.
   A certificate such as a DRAT or LRAT proof shows that a solver's "unsatisfiable" answer to a formal question is right [Heule 2021], and its checker can itself be verified [Tan et al. 2021].
   It says nothing about whether either formula is a faithful reading of the text.
   Semantica states this boundary itself: a certificate "establishes equivalence to a *declared reference interpretation*" [Semantica: README.md:372].
9. Do not treat compilation, or a model judge, as a measure of faithfulness.
   One study reports that compiling overstates the faithfulness of Lean formalizations by 1.3 to 29.5 percentage points across eight systems, and adds that for two newer models much of the gap is error in the model judges [Zhang et al. 2026].
   Another reports that the best of eight models finds every defect in only 4.5% of items with two or more defects [Feng et al. 2026].

### 13.5 Evaluate with independent evidence

10. Choose benchmarks with their limits in view.
    SARA, the Catala benchmark and DeonticBench have reference programs and score answers [Holzenberger et al. 2020; Lorenzo et al. 2025; Dou et al. 2026]; the search for this survey found no dataset that pairs a statute with a gold reading and with deliberately wrong readings (§5, §6).
11. When a benchmark's fault generator and its oracle share one grammar, anything outside the grammar is invisible to both; no paper measuring that bias for rule benchmarks was found (§5).
12. Do not read agreement between two independent formalizations as proof that either is faithful, since their writers may share a misreading; the independence of separately written versions is the assumption Knight and Leveson's experiment examined for multiversion programs [Knight and Leveson 1986].
13. Say what the oracle is [Barr et al. 2015], hold out real statutes, and label development results as such; Semantica labels its own real-law results "development results" [Semantica: lawcheck/README.md:19].

### 13.6 Report with evidence labels

14. Cite a source for each claim about a work, call it verified only when its own page was opened, and write "the abstract states" when only the abstract was read.
15. Attribute every number to whoever reports it, and mark your own illustrations and analysis as yours.
16. Check the market before building for it (§12).
    On the public pages read for §12, no buyer is shown paying for formal verification of legal rules; that money came from investors, research funders and a priced cloud policy checker.
17. Before claiming that a representation captures a body of law, run the probes of §14 for the rows that body of law needs.

## 14. A catalog of logics and semantic features for machine-readable law

### 14.0 Why a catalog

Statutes and contracts use more than Boolean conditions over numeric thresholds.
They carve exceptions out of exceptions, count periods by calendar rules, run several obligations at once, quantify over possible futures, define quantities in terms of themselves, allocate the burden of proof, and change their own rules.
Each feature has a literature that says what logic it needs, and each can be tested with a short probe whose right answer is known.
The 27 rows below give, for each feature, a canonical legal example, a probe in one line, the formal toolbox the literature names, and its status in Semantica at commit `3287d7231162`.

"Supported" means the shipped Python kernel or a LawLib module does what the row needs; "partial" means part of it, as the cell says; "not covered" means no construct was found; "not applicable" was not used.
The statuses describe the code as read; nobody ran the probes against Semantica.
A "not covered" without a citation rests on the design of the Semantic Intermediate Representation (SIR), a Boolean expression evaluated on one world of a declared finite domain [Semantica: semantica/sir.py:23] [Semantica: semantica/kernel.py:262], and on a text search of `semantica/` and `lean/`.
In the probe column, [I] marks my illustration, a scenario no source supplied, and [S] a probe taken from the cited source or computed by applying its rule.

| No. | Logic or feature | Canonical example | Probe (one line) | Toolbox | Status in Semantica |
|---|---|---|---|---|---|
| 1 | Boolean conditions and thresholds | IRC s 121: use "for periods aggregating 2 years or more" [Merigoux et al. 2021a] | A count of exactly 10 meets "at least 10" and fails "more than 10"; periods of 14 and 11 months aggregate to 2 years [I] | Propositional logic; linear integer and rational arithmetic (SMT); units; fixed-point decimals | Supported: comparisons, connectives, exact rationals, units, dates [Semantica: semantica/sir.py:23]; the all-integer Lean theorem covers the Lean model, not the Python kernel [Semantica: README.md:53] |
| 2 | Exceptions and priorities (defeasibility) | The s 121(b)(1) cap displaced by (b)(2)(A) [Merigoux et al. 2021a] | Two equally ranked rules disagree and no priority is stated: report a conflict, not the rule typed first [I] | Prioritised default logic; defeasible logic; argumentation | Partial: reports unprioritised conflicts with a witness [Semantica: semantica/kernel.py:389-402]; priority is a first-match list [Semantica: lean/LawLib/LawLib/Defeasible.lean:17-20] |
| 3 | Definitions, deeming, fictions, counts-as | Employees "deemed to be employed in the Public Service" for one Act [Legistics Deem] | The deemed employee counts under that Act and not under another Act using the same words [I] | Typed definitions; description logic; counts-as conditionals | Partial: definitions scoped to an Act, Part or section [Semantica: semantica/definitions.py:80]; no deeming construct found |
| 4 | Obligation, permission, prohibition; contrary-to-duty | Late payment plus a 10% fine in Hvitved's sales contract [Hvitved 2012] | Pay 100 by 1 March, else 110 within 7 days: 110 paid on 5 March is fulfilled, not breached [I] (§14.3) | Standard and dyadic deontic logic; reparation chains; trace verdicts (CSL) | Partial: force compared as structure [Semantica: semantica/kernel.py:198-254]; no reparation or breach (§14.0 note) |
| 5 | Hohfeldian relations and powers | Claim, privilege, power and immunity [Wenar and Cruft 2005] | The landlord's waiver ends the tenant's duty; a stranger's identical waiver does not [I] | Normative positions; counts-as; powers as operators on positions | Partial: `Power`, `Immunity`, `Exemption` as tags on a proposition [Semantica: lean/LawLib/LawLib/Deontic.lean:59-71]; no change of positions |
| 6 | Time, qualitative and metric | 14 days to return goods, then 7 days to repay [Hvitved 2012] | Delivery on day 0, payment on day 9: meets "after delivery", fails "within 5 days" [I] | Interval algebra; LTL and MTL; timed automata | Partial: dates and a date-window check [Semantica: semantica/kernel.py:368]; the Python kernel compares a deadline that moves with another date [Semantica: README.md:49], which the Lean checker refuses [Semantica: docs/BOUNDARY.md:46-47] |
| 7 | Legal time, calendars and versions of law | BGB s 188(3), month-end rule [BGB pages] | One month from 31 January 2026 ends on 28 February 2026 [S] (§14.5) | Calendar rule tables; valid and transaction time; temporal defeasible logic | Partial: `ageOn` [Semantica: lean/LawLib/LawLib/Time.lean:69], dated invalidation; "Certificates carry no validity window" and "Amendment versioning is unmodelled" [Semantica: docs/KNOWN_LIMITATIONS.md:41-42] |
| 8 | State and concurrency | Flood and Goodenough's loan automaton [Flood and Goodenough 2015] | A payment and an acceleration notice at the same instant, run in both orders [I] (§14.2) | Product automata; statecharts; Petri nets; process algebra; CSL | Not covered |
| 9 | Branching time | Rule Against Perpetuities: "to A's children who reach 25" [Dukeminier and Krier 2003] | Void at creation at common law [S]; valid under wait-and-see if every child is 4 or over at A's death [I] (§14.1) | CTL and CTL*; modal logic with varying domains | Not covered |
| 10 | Fixpoints and circular definitions | SEP-IRA deduction [IRS Publication 560]; post-money SAFE [van der Meyden and Maher 2023] | X = 0.1 × (110,000 − X) gives 10,000, not 11,000 [S] (§14.6) | Least fixpoints; well-founded and stable semantics; equation solving | Not covered |
| 11 | Counting and aggregation over structure | Company control through controlled companies [Sagiv and Ross n.d.] | A owns 60% of B and B owns 60% of C: A controls C, and A's economic interest is 36% [S] | Datalog with aggregates; look-through rules per regime | Not covered: no quantifier syntax [Semantica: docs/KNOWN_LIMITATIONS.md:26-29] |
| 12 | Money, rounding, day counts | 30/360 and Actual/360 [SIX Swiss Exchange 2025] | 1,000,000 at 6% over February 2026: Actual/360 gives 4,666.67; "30/360" gives 5,000.00 by one published formula [Day count convention page] and 4,666.67 on the SIX table's reading [S] | Exact decimals; named rounding modes; day-count functions | Partial: exact rationals; integer cents with rounding left to each file [Semantica: lean/LawLib/LawLib/Money.lean:29-31]; no day-count convention found |
| 13 | Negation as failure, burden of proof, presumptions | Abandoned infant in the British Nationality Act program [Sergot et al. 1986] | No record of June's rent: "not paid", "unknown", or "the party with the burden loses" [I] (§14.7) | Closed-world assumption; three-valued logic; Carneades | Partial: missing facts are not defaulted [Semantica: docs/criticisms/REGISTER.md:245-251]; no burden allocation found |
| 14 | Argumentation and precedent | Fox, ducks, whale and baseball cases [Bench-Capon n.d.] | A new case matches neither precedent fully: the answer is "open", not the first rule listed [I] | Abstract and structured argumentation; factor models | Partial: declared precedent graph by court tier and date [Semantica: semantica/authority.py:87]; no argument evaluation found |
| 15 | Open texture and vagueness | "No vehicle in the park" [Hart 1958] | A bicycle, or a tank on a plinth: "undetermined, needs a decision" [I] | Three-valued logic; supervaluation; argumentation | Partial: open-textured words refuse the provision [Semantica: docs/BENCHMARK_METHOD.md:21-33]; declared conditions enter as opaque predicates [Semantica: README.md:410-412] |
| 16 | Causation | Two fires, defendant liable for the whole loss [Kingston 1927] | Two simultaneous fatal shots: but-for clears both shooters, NESS and Halpern-Pearl count both [I] | NESS test; structural causal models | Not covered |
| 17 | Mental states | Purposely, knowingly, recklessly, negligently [Model Penal Code 1962] | Told, suspected, suspected and avoided checking: three different answers to "knowingly" [I] | Epistemic logic; stit; probability thresholds | Not covered |
| 18 | Probability and standards of proof | The Blue Bus hypothetical [Tribe 1971] | A 70% share of buses: "above 0.5" says liable; Smith v Rapid Transit, the case behind the hypothetical, had no statistics and held such chances "not enough" [I] | Thresholds; Bayesian networks; belief functions | Not covered |
| 19 | Remedies as allocation | The Talmud's estate division [Aumann and Maschler 1985] | Debts 100, 200, 300 and estate 200: Talmud 50, 75, 75; pro rata 33.33, 66.67, 100 [S] | Claims problems; nucleolus; apportionment | Not covered |
| 20 | Self-amendment | US Constitution, Article V [US Constitution art V] | A rule amendable only by unanimity, and 7 of 10 vote to delete it [I] (§14.8) | Layered rules; versioned rule sets; theory revision | Not covered |
| 21 | Cross-references | Incorporation by specific reference [Hassett v Welch 1938] | A applies notwithstanding B and B notwithstanding A: report a cycle [I] | Override graphs with cycle detection; dated reference targets | Partial: declared subject-to and notwithstanding links [Semantica: semantica/priority.py:56-119]; dependency resolution unbuilt [Semantica: docs/KNOWN_LIMITATIONS.md:38-40] |
| 22 | Conflict of laws | Choice of law by the parties, renvoi excluded [HCCH 2015] | The same contract before an EU, a New York and a Singapore court [I] | Conflict rules as a layer; a stopping rule for renvoi | Not covered |
| 23 | Multilingual authoritative texts | A bilingual Criminal Code, both versions equally authoritative [R v Daoust 2004] | English says "may", French says "doit": flag it and apply the stated rule [I] | One abstract form per text; the divergence rule as data | Partial: shared meaning and divergence for two language versions of a condition [Semantica: lean/LawLib/LawLib/Bilingual.lean:19-48] [Semantica: semantica/canons.py:221]; where two declared interpretations disagree, the kernel reports AMBIGUOUS [Semantica: semantica/kernel.py:326-334] |
| 24 | Procedure and evidence as state | Dismissal operating as an adjudication on the merits [FRCP 41] | A second suit after dismissal for failure to prosecute is barred; after dismissal for lack of jurisdiction it is not [S] | Transition systems; dialogue games | Not covered |
| 25 | Provenance and explanation | "Why" and "how" explanations [Sergot et al. 1986] | Two refusal grounds hold: report both, or say that only the first is shown [I] | Proof trees; provenance semirings; contrastive explanation | Partial: source spans and boundary counterexamples [Semantica: semantica/kernel.py:56] [Semantica: semantica/kernel.py:305] |
| 26 | Interpretive canons | Ejusdem generis [Wex ejusdem generis] | A scooter under "cars, trucks, motorcycles or other vehicles" [I] | Defeasible meta-rules; argument schemes | Partial: six canons as declared rules [Semantica: semantica/canons.py:282]; a Lean mirror of two of them is not among the modules the CI build imports [Semantica: lean/LawLib/Canons.lean:1-7; lean/LawLib/LawLib.lean:14-22] |
| 27 | A fine is a price (with row 4) | Day-care fine [Gneezy and Rustichini 2000]; the penalty rule [Cavendish v Makdessi 2015] | The row 4 clause read as sanction and as price: equal on the late-payment trace, different for termination, guarantees and penalty review [I] (§14.4) | Sanction-based deontic logic; reparation chains; options | Partial: a duty and a permission over the first act differ in force, which the kernel compares [Semantica: semantica/kernel.py:198-228]; no violation marker or price construct found; in LawLib both hold as `p` [Semantica: lean/LawLib/LawLib/Deontic.lean:23-26] |

Note on deontic force in LawLib.
`Deontic.lean` defines `Holds` with `.obligation p` equal to `p`, `.permission p` equal to `p`, and `.prohibition p` equal to `¬ p` [Semantica: lean/LawLib/LawLib/Deontic.lean:23-26].
Its header says a model that turns "must" into "may" is refuted "on force alone" [Semantica: lean/LawLib/LawLib/Deontic.lean:4-6], and the kernel compares force as structure before content [Semantica: semantica/kernel.py:198-254].
Analysis: read as a semantics, the file carries force as a tag: an obligation and a permission over `p` state the same proposition, and nothing in the file says what follows when an obligation fails, so a breach, a reparation, a sanction or a price is not representable there.
This is a reading of one file at one commit, and the module's stated purpose is to compare force, not to be a deontic logic.

### 14.1 Branching time: the Rule Against Perpetuities

The common-law Rule, as a 1974 student Note states Gray's formulation, is that "no interest is good unless it must vest, if at all," within twenty-one years after some life in being at its creation [Note 1974].
The Law Reform Commission of Ireland states the logical point: the rule is "concerned with what may possibly happen, rather than what does happen" [Law Reform Commission of Ireland 2000].

Analysis: the test quantifies over every branch of a tree of possible family histories, with the measuring lives fixed at creation and the domain of persons growing along each branch, so it needs a branching-time logic such as CTL [SEP Temporal Logic] over a domain that varies from world to world [SEP Modal Logic].

Wait-and-see moves the test to the one history that happens: Pennsylvania's 1947 statute, which Dukeminier and Krier call the first, judged validity by "what actually happens, as opposed to what might" [Dukeminier and Krier 2003].
Statutory wait-and-see invalidates an interest once late vesting is "established" [Law Reform Commission of Ireland 2000], and the New South Wales scheme keeps the creation-time lives, so waiting cannot save a gift that fails because of an unborn spouse [Law Reform Commission of NSW 1976].
The Uniform Statutory Rule of 1986 keeps the common-law test, adds a 90-year test, and reforms an interest still unvested after 90 years (analysis: the 90-year test quantifies over no persons); Dukeminier and Krier report the period was chosen partly because "it is easier to tick ninety years off a calendar" [Dukeminier and Krier 2003].

Published computing work is sparse.
Finan and Leyerle's Perp Rule Program (1987 or 1988) is described as "essentially a decision tree based on a series of yes-no questions" [Basu et al. 2019; Finan and Leyerle 1988].
Becker's 1989 law review article sets out a step-by-step method with no implementation [Becker 1989; Basu et al. 2022].
The Littleton interpreter for the Orlando conveyance language "can even apply the Rule Against Perpetuities", and its authors list wait-and-see among topics "ripe for formalization" [Basu et al. 2022].
Searches for a formalization in Prolog, Alloy, Coq or Lean found none.
The Perpetuities and Accumulations Act 2009 implemented the Law Commission's 1998 report, according to the Commission [Law Commission projects table]; legislation.gov.uk returned empty content, so the Act's wording was not read [Perpetuities and Accumulations Act 2009].

Probe (Dukeminier and Krier's Case 3; the wait-and-see outcome is my illustration): "to A for life, then to A's children who reach 25", with A alive.
At common law the gift is void at creation, because A may leave a child under four [Dukeminier and Krier 2003]; under wait-and-see it is valid if A dies leaving only children aged 4 or over.
A representation with facts only cannot say "void" at creation, and one that only enumerates possible futures cannot answer the wait-and-see question.

### 14.2 State and concurrency: the Flood and Goodenough loan

Flood and Goodenough argue that "a well-written financial contract is a finite-state machine in a formal sense", and model a US$1,000 loan with two repayments, a warranty, a covenant and a two-day cure after notice as a deterministic finite automaton [Flood and Goodenough 2015; Flood and Goodenough 2022].
They note that "The DFA implicitly presumes that default events cannot occur simultaneously", and call this "a cosmetic simplification": product events could be added as extra states, which "would proliferate states" without going beyond a DFA [Flood and Goodenough 2015].
Their tables have the shape of such a race (analysis): once the borrower is notified of a payment default, "payment made" leads to one state and "two days pass" to acceleration, and nothing says what happens when both occur together; the loan settles one other tie by rule, "the first to occur shall take precedence" [Flood and Goodenough 2015].
Watt, Goodenough and Wong render the same loan in L4 with an operational semantics with granular timing, implemented in Maude, according to the abstract, the only page read [Watt et al. 2023]; L4 is built by the team that prepared this survey, and the open L4 distribution has no Maude target (§11.6).

Statecharts add orthogonal regions [Harel 1987]; Petri nets keep several live obligations as tokens [van der Aalst 1998] and have been applied to contracts [Daskalopulu 2000]; process algebras compose parties in parallel [Hoare 1978; Milner 1980]; timed automata make a grace period a clock guard [Alur and Dill 1994].
For contracts, CSL maps traces to verdicts and, when breaches coincide, "all breaching parties are to be blamed" [Hvitved 2012]; Symboleo gives each obligation its own lifecycle, model-checked with nuXmv [Parvizimosaed et al. 2022b]; CL takes synchronous actions from Milner's SCCS [Prisacariu and Schneider 2012].
The literature disagrees whether simultaneous acts are interleaved or synchronised.

Probe (my illustration): an instalment's grace period ends at 17:00; the lender's acceleration notice takes effect at 17:00; the borrower's payment, sent at 16:59, is credited at 17:01.
With expiry first, an event of default is continuing and acceleration is valid; with the notice first, it is premature and the credit cures the default.
The correct output is "valid in one order, premature in the other"; a one-event-at-a-time, first-match representation returns one answer with no sign of the other.

### 14.3 Contrary-to-duty and reparation chains

A contrary-to-duty obligation says what is owed once a primary duty is violated.
Chisholm's four sentences (one ought to go and help one's neighbours; if one goes one ought to tell them; if not, one ought not to tell them; one does not go) are the classic puzzle for Standard Deontic Logic [Chisholm 1963; McNamara and Van De Putte 2006], and Prakken and Sergot state the gentle murderer as "it is forbidden to kill, but if one kills, one ought to kill gently" [Prakken and Sergot 1996b].
The repairs differ in kind: dyadic logics with preference orderings [Prakken and Sergot 1996a], a reparation connective in a Gentzen system [Governatori and Rotolo 2006], a dynamic logic attaching reparations to modalities [Prisacariu and Schneider 2012], and trace semantics with no such operator, where "only neglecting to pay the fine constitutes a breach of contract" [Hvitved 2012].

Probe (my illustration, modelled on Hvitved's late-payment clause): pay 100 by 1 March, or else 110 within 7 days.
Paid 100 on 28 February: fulfilled.
Paid 110 on 5 March: the primary duty violated, the reparation met, the contract fulfilled and not breached.
Never paid: in reparation from 1 March and breached on 8 March, while a trace that stops before 1 March is "still owed".
Semantica refutes a reading that changes force [Semantica: lean/LawLib/LawLib/Deontic.lean:4-6], but no construct for a reparation or a breach was found (note above).

### 14.4 A fine is a price

Row 27 sits with contrary-to-duty (row 4, §14.3): it asks whether a payment that follows non-compliance is a sanction for breaching a prohibition or obligation, or the price of a permitted option.
Gneezy and Rustichini report a field study in ten day-care centres in Haifa in 1998: a NIS 10 fine for late collection was introduced in six centres chosen at random, late collections rose to a level "almost twice as large as the initial one", and they did not fall when the fine was removed [Gneezy and Rustichini 2000].
"A fine is a price" is a norm the authors suggest parents adopted, not their own claim, and they say they cannot refute either of two explanations [Gneezy and Rustichini 2000].
The study does not compare two drafted readings of one clause: the contract before it made no mention of late collection, so what it shows is the effect of adding a payment term to an incomplete contract.

Holmes's bad man asks "what is the difference between being fined and taxed a certain sum" [Holmes 1897].
Kelsen, as the Stanford Encyclopedia reports him, makes every law "a conditional order, directed at the courts, to apply sanctions" [Green and Adams 2003], and Anderson defines obligation through a sanction constant [Anderson 1958; McNamara and Van De Putte 2006].
Migotti argues that "penalties are not prices" [Migotti 2015], and Calabresi and Melamed's liability rule lets an entitlement be taken at an objectively determined value [Calabresi and Melamed 1972].
English law draws the line in the instrument: the penalty rule "regulates only the remedies available for breach" [Cavendish v Makdessi 2015, para 13]; a sum due on failing to perform an obligation can be a penalty, a sum due on not doing what the contract does not require is a conditional primary obligation that cannot (para 14), and substance decides, not label (para 15).

Probe (my illustration): take the clause of §14.3, "pay 100 on 1 March; if not, pay 110 within 7 days", under two readings.
Under S (sanction) the 110 is a secondary obligation triggered by breach; under P (price) the debtor may pay 100 on 1 March or 110 by 8 March.
On the trace "110 paid on 5 March" both end with nothing owed, so a verdict of fulfilled or breached cannot tell them apart.
They part where other clauses read the history: three late months count as three failures under S and none under P for a termination clause; a guarantee or cross-default keyed to failure to pay on 1 March fires under S only; and under S a larger sum is open to penalty review, while under P it "cannot be a penalty" (para 14).
A representation passes if it records whether the first act is a duty or one arm of a choice, and keeps a violation marker that later clauses can read.
L4's norm-log design note, mostly proposed and not built, distinguishes a violation marker that the reparation clears from one that survives it [L4 norm-log note]; L4 is built by the team that prepared this survey.
The same note says that in L4's runtime today "a `LEST` that reaches `FULFILLED` is indistinguishable from performance", so L4 does not yet pass this probe either [L4 norm-log note].
In LawLib the obligation and permission readings of the first act differ only by a force tag [Semantica: lean/LawLib/LawLib/Deontic.lean:23-26], and nothing records a violation for other rules to read.

### 14.5 Amendments and legal time

Statutes fix how periods are counted, and the law itself changes, sometimes retroactively.
The BGB ends a month-based period on the last day of a short month (section 188(3)), counts the day of birth in computing age (section 187(2)), and moves a deadline for a declaration or a performance that falls on a Saturday, Sunday or public holiday to the next working day (section 193) [BGB pages].
English law's corresponding-date rule, in Lord Diplock's words as O'Connor Utilities quotes them, ends such a period on "the day of that month that bears the same number" [O'Connor Utilities 2009], and the judgment read does not say what happens when no such day exists.
The Family Law Reform Act 1969 section 9 and the Interpretation Act 1978 section 17 were leads for this row, recalled from memory; legislation.gov.uk returned empty content and their wording was not read [Family Law Reform Act 1969 s 9; Interpretation Act 1978 s 17].

Probe 1 (computed on BGB section 188): a one-month period from 31 January 2026 ends on 28 February 2026, and from 31 January 2028 on 29 February 2028; adding 30 days gives 2 March 2026; one month and then another gives 28 March 2026, but two months give 31 March 2026, so month addition is not associative.
Probe 2 (my illustration): an Act passed on 1 July 2026 changes a rule from 1 January 2026, and a transaction took place on 15 March 2026.
Asked on 1 June the old rule governs, as far as anyone then knew; asked on 1 August the new one does.
A representation with only an "in force on date D" axis gives one answer; one that keeps event time and as-known-on time gives both.

The toolbox: calendar rule tables; separate valid-time and transaction-time axes [Jensen and Snodgrass 1997]; temporal defeasible logics of norm modification [Governatori et al. 2007; Palmirani and Brighi 2006]; dated lifecycle events [Akoma Ntoso Part 2].
Semantica has a date-window check [Semantica: semantica/kernel.py:368], `ageOn` and `daysWithin` [Semantica: lean/LawLib/LawLib/Time.lean:62-72], dated invalidation [Semantica: lean/LawLib/LawLib/Invalidation.lean:35], and a non-retroactivity canon that applies an amendment by its declared effective, fact and hearing dates [Semantica: semantica/canons.py:245]; its limits say "Certificates carry no validity window" and "Amendment versioning is unmodelled" [Semantica: docs/KNOWN_LIMITATIONS.md:41-42], and no month-addition function was found in LawLib.

### 14.6 Circular definitions

Some rules define a quantity in terms of itself.
IRS Publication 560 says the self-employed SEP deduction and net earnings "depend on each other", and resolves the circle with a reduced rate, 0.090909 for a 10% plan rate [IRS Publication 560].
Van der Meyden and Maher write the conversion of a post-money SAFE as an equation that "explicitly displays that the SAFE gives a circular definition", and solve it [van der Meyden and Maher 2023].
Catala takes the opposite design: "Cycles are rejected, since the law is not supposed to have dependency cycles" [Merigoux et al. 2021a]; analysis: an author would then have to pre-solve such a rule into closed form, as the IRS table does.

Probe 1 (computed on Publication 560's rule): X = 0.1 × (110,000 − X) has the unique solution 10,000; one evaluation with X taken as 0 gives 11,000, and iteration converges.
Probe 2 (computed on the SAFE equation): a 1,000,000 SAFE with an 8,000,000 post-money cap and 10,000,000 founder shares converts to about 1,428,571.43 shares, 12.5 percent.
Probe 3 (my illustration): "X is exempt unless X is exempt" has no stable model, and "A is eligible unless B is; B is eligible unless A is" has two; a representation must say which it returns.
The toolbox has least fixpoints [Tarski 1955], stratified negation, the three-valued well-founded semantics [Van Gelder et al. 1991], stable models [Gelfond and Lifschitz 1988], equation solving, and Catala's acyclicity check.
Semantica's SIR evaluates expressions on one world [Semantica: semantica/sir.py:23], a text search found no fixpoint or cycle handling, and its notes call for "a versioned dependency graph with cycle detection" for references [Semantica: docs/VERIFICATION.md:29].

### 14.7 Burden of proof and presumptions

A fact nobody has proved is neither true nor false in law; burden-of-proof rules decide who loses if it stays unproved, and presumptions which way it is taken.
The British Nationality Act program read "not" as negation as failure under the closed-world assumption, "Anything which is not known is assumed to be false", and said this is inappropriate where that assumption is unreasonable [Sergot et al. 1986].
PROLEG [Satoh et al. 2011] writes civil-code rules as a rule plus exceptions, according to Satoh's undated slides [Satoh slides]; Carneades separates the "burden of production and burden of persuasion" [Gordon et al. 2007]; Prakken and Sartor analyse burdens in argumentation logics [Prakken and Sartor 2009]; strong Kleene logic supplies an "unknown" value [SEP Many-Valued Logic].

Probe (my illustration): a tenant has paid June's rent if a payment is recorded, and none is.
A closed-world engine says "not paid", an open-world engine "unknown", and a burden-aware engine says the party bearing the burden of proving payment loses, an answer that flips when the burden moves to the landlord.
Semantica's register requires missing facts to yield "unknown", with "no silent defaults in evaluation" [Semantica: docs/criticisms/REGISTER.md:245-251]; its verdicts describe a reading and its evidence, and no allocation of a burden between parties was found.

### 14.8 Self-amendment

Law has rules for changing rules, entrenches some against ordinary change, and can in principle apply an amendment clause to itself.
Article V of the US Constitution entrenches the rule that "no State, without its consent, shall be deprived of its equal suffrage in the Senate" [US Constitution art V].
Ross's 1969 paper and Suber's 1990 book The Paradox of Self-Amendment address whether such a clause can amend itself [Ross 1969; Suber 1990]; only their records were read, so their arguments are not reported here.
Suber's game Nomic, in which an immutable rule must be "transmuted" before it can change, dates from 1982 according to a secondary page [Nomic page].
Gelinas's abstract argues that basic first-order logic cannot represent self-reference and that a temporal reading helps [Gelinas 2015]; AGM theory change models minimal revision [Alchourron et al. 1985]; SoliNomic encodes a Nomic-like system as self-modifying smart-contract code [Ellul and Pace 2022].

Probe (my illustration): a rule says "this rule may be amended only by unanimity", and seven of ten members vote to delete it.
A representation that checks only an ordinary majority lets it pass; one that keeps the entrenchment in a higher layer rejects it.
If all ten vote, it goes, and a later seven-to-three vote is judged under the new rules: the rules at the next step result from applying the rules at this one.
Semantica's kernel compares two fixed readings [Semantica: semantica/kernel.py:138], and no construct for rules that change rules was found.

### 14.9 The OECD consultation's elements against this catalog

§7.3 describes the OECD's consultation on a reference framework for "Law as Code", which takes submissions from 29 July 2026 to 30 April 2027 [OECD 2026].
Its elements, listed there, are conditions, exceptions, references, hierarchies, responsibilities, time limits, discretionary powers and legal consequences, a link to the source text, and interpretive and discretionary elements kept visible rather than silently made deterministic; its third phase, a collaborative expert process, runs from January to April 2027 [OECD 2026].

Analysis: conditions map to rows 1 and 3; exceptions to 2 and 26; references to 21; hierarchies to 2, 21 and 22; responsibilities to 4, 5 and 17; time limits to 6 and 7; discretionary powers to 5 and 15; legal consequences to 4, 19 and 27; the link to the text to 25; visible interpretive elements to 15 and 26.
Rows 8 to 14, 16, 18, 20, 23 and 24 have no named counterpart, although concurrency, circular definitions, burden of proof, multilingual texts and amendment all arise in enacted law.
The third phase is one place to offer a catalog like this.

### 14.10 How to use the checklist

Before claiming that a representation "captures" a body of law, list the rows that law needs and say, row by row, whether the representation passes, fails or refuses each probe, with the date and commit tested.
A refusal is an honest answer, as Semantica's UNSUPPORTED verdict is [Semantica: README.md:374-383]; a silent wrong answer is not.

Analysis: the catalog qualifies the organising question of this survey (§1).
A representation over Boolean facts and thresholds is a convenient setting for function-equivalence comparison, and rows 1 and 2 are where the tools of §3 apply directly.
For rows 6 to 9, 13, 15 and 20 the objects to compare are sets of traces, trees of futures, three-valued or burden-dependent outcomes, or changing rule sets; the search reported in §3.2 found model checkers for contracts but no equivalence checker between two such readings, and for several rows the literature still disagrees about the right logic.
For most rows, what is missing is not only an implementation left to the reader but an agreed semantics to implement.

The catalog is a working list, uneven in depth and certainly incomplete; the references say which sources were read only as abstracts or secondary pages.
Additions, corrections and sharper probes are invited, each ideally with a legal example, a probe with its expected output, and a source whose own page has been read.

## References

Each entry gives the key used in the text, the work, a link, and a status with its basis (§1 explains the labels).
Where two writers gave the same work different statuses, the weaker is shown.

### A. Equivalence checking, solvers and certificates

- [Barbosa et al. 2022a] Barbosa, H., Barrett, C., Brain, M., Kremer, G., Lachnitt, H., Mann, M., Mohamed, A., Mohamed, M., Niemetz, A., Notzli, A., Ozdemir, A., Preiner, M., Reynolds, A., Sheng, Y., Tinelli, C., Zohar, Y. (2022). cvc5: a versatile and industrial-strength SMT solver. LNCS (TACAS 2022; acronym not shown by the record), pp. 415-442. https://doi.org/10.1007/978-3-030-99524-9_24 . STATUS: VERIFIED (basis: OpenAlex record, strand A; DOI registry record matched, Crossref, 2026-12-13).
- [Barbosa et al. 2022b] Barbosa, H., Reynolds, A., Kremer, G., Lachnitt, H., Niemetz, A., Notzli, A., Ozdemir, A., Preiner, M., Viswanathan, A., Viteri, S., Zohar, Y., Tinelli, C., Barrett, C. (2022). Flexible proof production in an industrial-strength SMT solver. LNCS (IJCAR 2022), pp. 15-35. https://doi.org/10.1007/978-3-031-10769-6_3 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Barrett et al. 2021] Barrett, C., Sebastiani, R., Seshia, S. A., Tinelli, C. (2021). Satisfiability modulo theories. Handbook of Satisfiability, 2nd edition, Frontiers in Artificial Intelligence and Applications vol. 336, chapter 33, pp. 1267-1329. https://doi.org/10.3233/FAIA201017 . STATUS: VERIFIED (basis: OpenAlex record, strand A, for the year; the publisher page, opened by the link check, confirms title, authors, volume, chapter and pages and shows no year).
- [Bonchi and Pous 2013] Bonchi, F., Pous, D. (2013). Checking NFA equivalence with bisimulations up to congruence. POPL 2013, pp. 457-468. https://doi.org/10.1145/2429069.2429124 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Bryant 1986] Bryant, R. E. (1986). Graph-based algorithms for Boolean function manipulation. IEEE Transactions on Computers C-35(8): 677-691. https://doi.org/10.1109/TC.1986.1676819 . STATUS: VERIFIED (basis: Crossref record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Bryant 1992] Bryant, R. E. (1992). Symbolic Boolean manipulation with ordered binary-decision diagrams. ACM Computing Surveys 24(3): 293-318. https://doi.org/10.1145/136035.136043 . STATUS: VERIFIED (basis: Crossref record, strand A; content from general knowledge, not read; DOI registry record matched, Crossref, 2026-12-13).
- [cvc5 repo] cvc5/cvc5. https://github.com/cvc5/cvc5 . STATUS: VERIFIED (basis: strand A; licence from README badge as relayed, LICENSE file not read).
- [de Moura and Bjorner 2008] de Moura, L., Bjorner, N. (2008). Z3: an efficient SMT solver. LNCS (TACAS 2008; acronym not shown by the record), pp. 337-340. https://doi.org/10.1007/978-3-540-78800-3_24 . STATUS: VERIFIED (basis: OpenAlex record, strand A; DOI registry record matched, Crossref, 2026-12-13).
- [DRAT-trim repo] marijnheule/drat-trim. https://github.com/marijnheule/drat-trim . STATUS: VERIFIED (basis: strand A, repository page).
- [Ekici et al. 2017] Ekici, B., Mebsout, A., Tinelli, C., Keller, C., Katz, G., Reynolds, A., Barrett, C. (2017). SMTCoq: a plug-in for integrating SMT solvers into Coq. LNCS (CAV 2017), pp. 126-133. https://doi.org/10.1007/978-3-319-63390-9_7 . STATUS: VERIFIED (basis: OpenAlex record, strand A; content from title; DOI registry record matched, Crossref, 2026-12-13).
- [Goldberg and Novikov 2003] Goldberg, E. I., Novikov, Y. (2003). Verification of proofs of unsatisfiability for CNF formulas. DATE 2003, pp. 886-891. https://doi.org/10.1109/DATE.2003.1253718 . STATUS: VERIFIED (basis: OpenAlex record, strand A; content from title; DOI registry record matched, Crossref, 2026-12-13).
- [Heule 2021] Heule, M. J. H. (2021). Proofs of unsatisfiability. Chapter 15 of Handbook of Satisfiability, 2nd edition, pp. 635-668. https://doi.org/10.3233/FAIA200998 . STATUS: VERIFIED (basis: OpenAlex record, strand A; the publisher page, opened by the link check, shows chapter and pages but no year; abstract read via OpenAlex by a writing agent).
- [Kaufmann and Saccomani 2026] Kaufmann, D., Saccomani, P. (2026). Composing SAT and algebraic certificates in Lean for end-to-end circuit verification. arXiv:2611.37210. https://arxiv.org/abs/2611.37210 . STATUS: VERIFIED (basis: arXiv page, strand A; preprint).
- [Kuehlmann et al. 2002] Kuehlmann, A., Paruthi, V., Krohm, F., Ganai, M. K. (2002). Robust Boolean reasoning for equivalence checking and functional property verification. IEEE Transactions on CAD of Integrated Circuits and Systems 21(12): 1377-1394. https://doi.org/10.1109/TCAD.2002.804386 . STATUS: VERIFIED (basis: Crossref record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Lammich 2020] Lammich, P. (2020; online first 2019). Efficient verified (UN)SAT certificate checking. Journal of Automated Reasoning 64(3): 513-532. https://doi.org/10.1007/s10817-019-09525-z . STATUS: VERIFIED (basis: OpenAlex record, strand A; the record's year is 2019, the volume year 2020; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Lean bv_decide docs] Lean 4 API documentation, `bv_decide`. https://lean-lang.org/doc/api/Lean/Elab/Tactic/BVDecide.html . STATUS: VERIFIED (basis: page read for strand A and by a helper, summariser's reading; quotes as relayed).
- [Lean omega docs] Lean 4 API documentation, `omega`. https://lean-lang.org/doc/api/Lean/Elab/Tactic/Omega.html . STATUS: VERIFIED (basis: page read for strand A, summariser's reading; quotes as relayed).
- [McConnell et al. 2011] McConnell, R. M., Mehlhorn, K., Naher, S., Schweitzer, P. (2011). Certifying algorithms. Computer Science Review 5(2): 119-161. https://doi.org/10.1016/j.cosrev.2010.09.009 . STATUS: VERIFIED (basis: Crossref record, strand A; content from general knowledge, not read; DOI registry record matched, Crossref, 2026-12-13).
- [Mishchenko et al. 2006] Mishchenko, A., Chatterjee, S., Brayton, R., Een, N. (2006). Improvements to combinational equivalence checking. ICCAD 2006, pp. 836-843. https://doi.org/10.1109/ICCAD.2006.320087 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Necula 1997] Necula, G. C. (1997). Proof-carrying code. POPL 1997, pp. 106-119. https://doi.org/10.1145/263699.263712 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Pugh 1991] Pugh, W. (1991). The Omega test: a fast and practical integer programming algorithm for dependence analysis. Supercomputing 1991, pp. 4-13. https://doi.org/10.1145/125826.125848 . STATUS: VERIFIED (basis: OpenAlex record, strand A; DOI registry record matched, Crossref, 2026-12-13).
- [Sangiorgi 2009] Sangiorgi, D. (2009). On the origins of bisimulation and coinduction. ACM Transactions on Programming Languages and Systems 31(4): 1-41. https://doi.org/10.1145/1516507.1516510 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Schurr et al. 2021a] Schurr, H.-J., Fleury, M., Barbosa, H., Fontaine, P. (2021). Alethe: towards a generic SMT proof format (extended abstract). EPTCS 336 (PxTP 2021): 49-54. https://doi.org/10.4204/EPTCS.336.6 . STATUS: VERIFIED (basis: OpenAlex record, strand A; the DOI resolves to arXiv:2107.02354, which shows the same fields; abstract read via OpenAlex by a writing agent).
- [Schurr et al. 2021b] Schurr, H.-J., Fleury, M., Desharnais, M. (2021). Reliable reconstruction of fine-grained proofs in a proof assistant. LNCS (CADE 2021), pp. 450-467. https://doi.org/10.1007/978-3-030-79876-5_26 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [SMT-LIB site] The SMT-LIB Initiative. The SMT-LIB Standard, version 2.7 (Barrett, Fontaine, Tinelli named on the language page). https://smt-lib.org/ . STATUS: VERIFIED (basis: pages read for strand A, 2026-12-13; the home page, reopened by the link check, shows version 2.7 and 27 March 2026; the authors and a 2026-09-09 PDF file name come from strand A's reading of the language page, which the link check did not open).
- [Szeider 2026] Szeider, S. (2026). PBLean: pseudo-Boolean proof certificates for Lean 4. arXiv:2602.08692. https://arxiv.org/abs/2602.08692 . STATUS: VERIFIED (basis: arXiv page, strand A; preprint).
- [Tan et al. 2021] Tan, Y. K., Heule, M. J. H., Myreen, M. O. (2021). cake_lpr: verified propagation redundancy checking in CakeML. LNCS (TACAS 2021), pp. 223-241. https://doi.org/10.1007/978-3-030-72013-1_12 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [van Glabbeek 1990] van Glabbeek, R. J. (1990). The linear time - branching time spectrum. CONCUR '90, LNCS, pp. 278-297. https://doi.org/10.1007/bfb0039066 . STATUS: PARTIAL (basis: a helper's Crossref record, not confirmed by a strand report; the OpenAlex record, read by a writing agent, shows the same title and year and no abstract; content from general knowledge; DOI registry record matched, Crossref, 2026-12-13).
- [Wetzler et al. 2014] Wetzler, N., Heule, M. J. H., Hunt, W. A. (2014). DRAT-trim: efficient checking and trimming using expressive clausal proofs. LNCS (SAT 2014; acronym not shown by the record), pp. 422-429. https://doi.org/10.1007/978-3-319-09284-3_31 . STATUS: VERIFIED (basis: OpenAlex record, strand A; content from title; DOI registry record matched, Crossref, 2026-12-13).
- [Z3 repo] Z3Prover/z3. https://github.com/Z3Prover/z3 . STATUS: VERIFIED (basis: strand A; licence from README as relayed, LICENSE file not read).

### B. Policy, firewall and decision-table analysis

- [Al-Shaer and Hamed 2004] Al-Shaer, E. S., Hamed, H. (2004). Discovery of policy anomalies in distributed firewalls. IEEE INFOCOM, vol. 4, pp. 2605-2616. https://doi.org/10.1109/INFCOM.2004.1354680 . STATUS: VERIFIED (basis: OpenAlex record, strand A; the record's year field says 2005, the DOI says 2004; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Backes et al. 2018] Backes, J., Bolignano, P., Cook, B., Dodge, C., Gacek, A., Luckow, K. S., Rungta, N., Tkachuk, O., Varming, C. (2018). Semantic-based automated reasoning for AWS access policies using SMT. FMCAD 2018, pp. 1-9. https://doi.org/10.23919/FMCAD.2018.8602994 . STATUS: VERIFIED (basis: OpenAlex record, strand A, which gives the venue; the Amazon Science page, read by a helper agent, shows no venue; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Calvanese et al. 2016] Calvanese, D., Dumas, M., Laurson, U., Maggi, F. M., Montali, M., Teinemaa, I. (2016). Semantics and analysis of DMN decision tables. BPM 2016, pp. 217-233. https://doi.org/10.1007/978-3-319-45348-4_13 ; arXiv:1603.07466. STATUS: VERIFIED (basis: arXiv page, strand A; full abstract read on the arXiv page by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Calvanese et al. 2018] Calvanese, D., Dumas, M., Laurson, U., Maggi, F. M., Montali, M., Teinemaa, I. (2018). Semantics, analysis and simplification of DMN decision tables. Information Systems 78, 112-125. https://doi.org/10.1016/j.is.2018.01.010. STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [cedar-policy-symcc crate] Rust crate `cedar-policy-symcc`, version 0.9.1. https://docs.rs/cedar-policy-symcc . STATUS: VERIFIED (basis: page read for strand A, 2026-12-13, summariser's reading; no licence shown on that page).
- [cedar-spec repo] cedar-policy/cedar and cedar-policy/cedar-spec (Apache-2.0). https://github.com/cedar-policy/cedar ; https://github.com/cedar-policy/cedar-spec. STATUS: VERIFIED (basis: repository pages read 2026-12-13).
- [Cutler et al. 2024] Cutler, J. W., Disselkoen, C., Eline, A., He, S., Headley, K., Hicks, M., Hietala, K., Ioannidis, E., Kastner, J., Mamat, A., McAdams, D., McCutchen, M., Rungta, N., Torlak, E., Wells, A. (2024). Cedar: a new language for expressive, fast, safe, and analyzable authorization. Proceedings of the ACM on Programming Languages 8(OOPSLA1): 670-697. https://doi.org/10.1145/3649835 . STATUS: VERIFIED (basis: Crossref record and arXiv page, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Disselkoen et al. 2024] Disselkoen, C., Eline, A., He, S., Headley, K., Hicks, M., Hietala, K., Kastner, J., Mamat, A., McCutchen, M., Rungta, N., Shah, B., Torlak, E., Wells, A. (2024). How we built Cedar: a verification-guided approach. ESEC/FSE 2024, pp. 351-357. https://doi.org/10.1145/3663529.3663854 . STATUS: VERIFIED (basis: OpenAlex record and arXiv page, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [dmn-check repo] red6/dmn-check. https://github.com/red6/dmn-check . STATUS: VERIFIED (basis: GitHub API, strand A, for the last commit, 2026-12-11; the repository page, opened by the link check, shows Apache-2.0 and no commit date; not run).
- [Fisler et al. 2005] Fisler, K., Krishnamurthi, S., Meyerovich, L. A., Tschantz, M. C. (2005). Verification and change-impact analysis of access-control policies. ICSE 2005, pp. 196-205. https://doi.org/10.1145/1062455.1062502 . STATUS: VERIFIED (basis: OpenAlex record, strand A; author page read by a helper agent; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Hughes and Bultan 2008] Hughes, G., Bultan, T. (2008). Automated verification of access control policies using a SAT solver. International Journal on Software Tools for Technology Transfer 10(6): 503-520. https://doi.org/10.1007/s10009-008-0087-9 . STATUS: VERIFIED (basis: OpenAlex record, strand A; content from title only; DOI registry record matched, Crossref, 2026-12-13).
- [Kolovski et al. 2007] Kolovski, V., Hendler, J., Parsia, B. (2007). Analyzing web access control policies. WWW 2007, pp. 677-686. https://doi.org/10.1145/1242572.1242664 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Liu and Gouda 2008] Liu, A. X., Gouda, M. G. (2008). Diverse firewall design. IEEE Transactions on Parallel and Distributed Systems 19(9): 1237-1251. https://doi.org/10.1109/TPDS.2007.70802 ; conference version DSN 2004, pp. 595-604, https://doi.org/10.1109/DSN.2004.1311930 . STATUS: VERIFIED (basis: OpenAlex records, strand A; both abstracts read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Margrave site] Brown University PLT. Download Margrave. https://cs.brown.edu/research/plt/software/margrave/download/index.html . STATUS: VERIFIED (basis: page read for strand A, 2026-12-13; latest version shown dated 2005-August-16; no licence shown).
- [Mayer et al. 2000] Mayer, A., Wool, A., Ziskind, E. (2000). Fang: a firewall analysis engine. IEEE Symposium on Security and Privacy, pp. 177-187. https://doi.org/10.1109/SECPRI.2000.848455 . STATUS: VERIFIED (basis: OpenAlex record, strand A; the record's year field says 2002, the DOI says 2000; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Torlak 2026] Torlak, E. (2026). SymCert: verifying SMT-based policy analyses. In Dutertre, B., Konighofer, B. (eds.), Proceedings of FMCAD 2026, TU Wien Academic Press, pp. 238-247. https://doi.org/10.34727/2026/isbn.978-3-85448-093-8_30 . STATUS: VERIFIED (basis: repository record page read for strand A, summariser's reading; the Cedar Lean README, https://raw.githubusercontent.com/cedar-policy/cedar-spec/main/cedar-lean/README.md , read for strand A, is the source for the soundness and completeness theorems).

### C. Testing theory

- [Avizienis 1985] Avizienis, A. (1985). The N-version approach to fault-tolerant software. IEEE Transactions on Software Engineering SE-11(12): 1491-1501. https://doi.org/10.1109/TSE.1985.231893 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Balli et al. 2026] Balli, S., and three others not named on the abstract page (2026). The test oracle problem in synthetic LLM-as-judge corpora: disappearance, distortion and a validation protocol. arXiv:2607.13707. https://arxiv.org/abs/2607.13707 . STATUS: VERIFIED (basis: arXiv page, strand A, summariser's reading; preprint; author list unresolved).
- [Barr et al. 2015] Barr, E. T., Harman, M., McMinn, P., Shahbaz, M., Yoo, S. (2015). The oracle problem in software testing: a survey. IEEE Transactions on Software Engineering 41(5): 507-525. https://doi.org/10.1109/TSE.2014.2372785 . STATUS: VERIFIED (basis: OpenAlex record, strand A; the record's year field says 2014, the volume is 2015; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Budd and Angluin 1982] Budd, T. A., Angluin, D. (1982). Two notions of correctness and their relation to testing. Acta Informatica 18(1): 31-45. https://doi.org/10.1007/BF00625279 . STATUS: VERIFIED (basis: OpenAlex record, strand A; no abstract in the record; the undecidability point is from general knowledge; DOI registry record matched, Crossref, 2026-12-13).
- [Bundt et al. 2021] Bundt, J., Fasano, A., Dolan-Gavitt, B., Robertson, W., Leek, T. (2021). Evaluating synthetic bugs. ASIA CCS 2021, pp. 716-730; arXiv:2208.11088. https://arxiv.org/abs/2208.11088 . STATUS: VERIFIED (basis: arXiv page, strand A; abstract as summarised).
- [Chen et al. 1998] Chen, T. Y., Cheung, S. C., Yiu, S. M. (1998). Metamorphic testing: a new approach for generating next test cases. Technical report HKUST-CS98-01; arXiv:2002.12543 (2020). https://arxiv.org/abs/2002.12543 . STATUS: VERIFIED (basis: arXiv page, strand A; the 1998 date comes from the report number only).
- [DeMillo et al. 1978] DeMillo, R. A., Lipton, R. J., Sayward, F. G. (1978). Hints on test data selection: help for the practicing programmer. Computer 11(4): 34-41. https://doi.org/10.1109/C-M.1978.218136 . STATUS: VERIFIED (basis: Crossref record, strand A; DOI registry record matched, Crossref, 2026-12-13).
- [Jia and Harman 2011] Jia, Y., Harman, M. (2011). An analysis and survey of the development of mutation testing. IEEE Transactions on Software Engineering 37(5): 649-678. https://doi.org/10.1109/TSE.2010.62 . STATUS: VERIFIED (basis: OpenAlex record, strand A; the record's year field says 2010, the volume is 2011; DOI registry record matched, Crossref, 2026-12-13).
- [Just et al. 2014] Just, R., Jalali, D., Inozemtseva, L., Ernst, M. D., Holmes, R., Fraser, G. (2014). Are mutants a valid substitute for real faults in software testing? ESEC/FSE 2014, pp. 654-665. https://doi.org/10.1145/2635868.2635929 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Kapoor and Bowen 2007] Kapoor, K., Bowen, J. P. (2007). Test conditions for fault classes in Boolean specifications. ACM TOSEM 16(3), article 10. https://doi.org/10.1145/1243987.1243988 . STATUS: VERIFIED (basis: Crossref record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Knight and Leveson 1986] Knight, J. C., Leveson, N. G. (1986). An experimental evaluation of the assumption of independence in multiversion programming. IEEE Transactions on Software Engineering SE-12(1): 96-109. https://doi.org/10.1109/TSE.1986.6312924 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent, which is the source of the 27 versions, one million tests and the quoted finding; DOI registry record matched, Crossref, 2026-12-13).
- [Kuhn 1999] Kuhn, D. R. (1999). Fault classes and error detection capability of specification-based testing. ACM TOSEM 8(4): 411-424. https://doi.org/10.1145/322993.322996 . STATUS: VERIFIED (basis: OpenAlex record, strand A; Crossref record in a helper's report; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Lau and Yu 2005] Lau, M. F., Yu, Y. T. (2005). An extended fault class hierarchy for specification-based testing. ACM TOSEM 14(3): 247-276. https://doi.org/10.1145/1072997.1072998 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [McKeeman 1998] McKeeman, W. M. (1998). Differential testing for software. Digital Technical Journal 10: 100-107. No DOI. STATUS: PARTIAL (basis: record or page 1 only: an OpenAlex record, strand A; issue not shown; two PDF mirrors returned 404; a helper found only a Wikipedia citation; the paper was not read and its content is described from general knowledge).
- [Offutt and Pan 1997] Offutt, A. J., Pan, J. (1997). Automatically detecting equivalent mutants and infeasible paths. Software Testing, Verification and Reliability 7(3): 165-192. https://doi.org/10.1002/(SICI)1099-1689(199709)7:3<165::AID-STVR143>3.0.CO;2-U . STATUS: VERIFIED (basis: Crossref record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Papadakis et al. 2015] Papadakis, M., Jia, Y., Harman, M., Le Traon, Y. (2015). Trivial compiler equivalence: a large scale empirical study of a simple, fast and effective equivalent mutant detection technique. ICSE 2015, vol. 1, pp. 936-946. https://doi.org/10.1109/ICSE.2015.103 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Segura et al. 2016] Segura, S., Fraser, G., Sanchez, A. B., Ruiz-Cortes, A. (2016). A survey on metamorphic testing. IEEE Transactions on Software Engineering 42(9): 805-824. https://doi.org/10.1109/TSE.2016.2532875 . STATUS: VERIFIED (basis: Crossref record, strand A; DOI registry record matched, Crossref, 2026-12-13).
- [White and Cohen 1980] White, L. J., Cohen, E. I. (1980). A domain strategy for computer program testing. IEEE Transactions on Software Engineering SE-6(3): 247-257. https://doi.org/10.1109/TSE.1980.234486 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Yang et al. 2011] Yang, X., Chen, Y., Eide, E., Regehr, J. (2011). Finding and understanding bugs in C compilers. PLDI 2011, pp. 283-294. https://doi.org/10.1145/1993498.1993532 . STATUS: VERIFIED (basis: OpenAlex record, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).

### D. From text to formal form, and LLMs

- [Ahmad et al. 2026] Ahmad, Komarov, Hillmann, Möller (2026). Law to Code: An End-to-End Pipeline for Catala Code Generation and Evaluation from German Statutory Text. AI for Law Workshop at ICML 2026, PMLR 356:2–20. https://proceedings.mlr.press/v356/ahmad26a.html STATUS: VERIFIED (basis: PMLR page).
- [Amrollahi et al. 2026] Amrollahi, D., Lopez, J., Barrett, C. (2026). Faithful Autoformalization via Roundtrip Verification and Repair. arXiv:2604.25031, v3 21 Sep 2026. https://arxiv.org/abs/2604.25031 STATUS: VERIFIED (basis: arXiv abstract page per strand B; HTML v3 read by a fetch agent for this survey on 13 Dec 2026, sections 1–8 and Limitations verbatim, Appendices A–H as a summary only; the full PDF text of v3 was also read by a writing agent; a venue listing seen only in a search snippet is UNVERIFIED).
- [An et al. 2025] An, C., Bayless, S., Buliani, S., Cassel, D., Cook, B., et al. (30 authors) (2025). A Neurosymbolic Approach to Natural Language Formalization and Verification. arXiv:2511.09008, v1 12 Nov 2025, v2 13 Jul 2026. https://arxiv.org/abs/2511.09008 . STATUS: VERIFIED (basis: strand B, arXiv page; author order differs in a later citation; body not read).
- [Banarescu et al. 2013] Banarescu, L., et al. (10 authors) (2013). Abstract Meaning Representation for Sembanking. 7th Linguistic Annotation Workshop, pp. 178–186. https://aclanthology.org/W13-2322/ STATUS: VERIFIED (basis: ACL Anthology page and PDF first page).
- [Bench-Capon and Coenen 1992] Bench-Capon, T. J. M., Coenen, F. P. (1992). Isomorphism and legal knowledge based systems. Artificial Intelligence and Law 1(1):65–86. https://doi.org/10.1007/bf00118479 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Blair-Stanek and Van Durme 2025] Blair-Stanek, A., Van Durme, B. (2025). LLMs Provide Unstable Answers to Legal Questions. arXiv:2502.05196. https://arxiv.org/abs/2502.05196 STATUS: VERIFIED (basis: arXiv abstract page).
- [Blair-Stanek et al. 2023] Blair-Stanek, A., Holzenberger, N., Van Durme, B. (2023). Can GPT-3 Perform Statutory Reasoning? arXiv:2302.06100. https://arxiv.org/abs/2302.06100 STATUS: VERIFIED (basis: arXiv abstract page).
- [Bos 2008] Bos, J. (2008). Wide-Coverage Semantic Analysis with Boxer. STEP 2008, College Publications, pp. 277–286. https://aclanthology.org/W08-2222/ STATUS: VERIFIED (basis: ACL Anthology page and PDF first page).
- [Chalkidis et al. 2022] Chalkidis, I., et al. (7 authors) (2022). LexGLUE: A Benchmark Dataset for Legal Language Understanding in English. ACL 2022, pp. 4310–4330. https://aclanthology.org/2022.acl-long.297/ STATUS: VERIFIED (basis: ACL Anthology page).
- [Camilleri et al. 2016] Camilleri, J. J., Gruzitis, N., Schneider, G. (2016). Extracting Formal Models from Normative Texts. Natural Language Processing and Information Systems (NLDB 2016), Lecture Notes in Computer Science 9612, Springer, pp. 403–408; arXiv:1607.01485. https://arxiv.org/abs/1607.01485 STATUS: VERIFIED (basis: arXiv abstract page; DOI registry record 10.1007/978-3-319-41754-7_40 matched, Crossref, 2026-12-29; body not read).
- [Chen et al. 2026] Chen, Li, Wan, Yuan (2026). From Statute to Control Flow: Span-Grounded Deontic Trees for Defeasible Scope Parsing. arXiv:2606.08932. https://arxiv.org/abs/2606.08932 STATUS: VERIFIED (basis: arXiv abstract page).
- [Clark and Curran 2007] Clark, S., Curran, J. R. (2007). Wide-Coverage Efficient Statistical Parsing with CCG and Log-Linear Models. Computational Linguistics 33(4):493–552. https://aclanthology.org/J07-4004/ STATUS: VERIFIED (basis: ACL Anthology page and PDF first page).
- [Corsius et al. 2021] Corsius, M., Hoppenbrouwers, S., Lokin, M., Baars, E., Sangers-Van Cappellen, G., Wilmont, I. (2021). RegelSpraak: a CNL for Executable Tax Rules Specification. CNL 2020/21. https://aclanthology.org/2021.cnl-1.6/ STATUS: VERIFIED (basis: ACL Anthology page; paper not read).
- [Cosler et al. 2023] Cosler, M., Hahn, C., Mendoza, D., Schmitt, F., Trippel, C. (2023). nl2spec: Interactively Translating Unstructured Natural Language to Temporal Logics with Large Language Models. arXiv:2303.04864. https://arxiv.org/abs/2303.04864 STATUS: VERIFIED (basis: arXiv abstract page; venue not on the page).
- [Dong and Lapata 2016] Dong, L., Lapata, M. (2016). Language to Logical Form with Neural Attention. ACL 2016, pp. 33–43. https://aclanthology.org/P16-1004/ STATUS: VERIFIED (basis: ACL Anthology page).
- [Dou et al. 2026] Dou, G., Brena, L., Deo, A., Jurayj, W., Zhang, J., Holzenberger, N., Van Durme, B. (2026). DeonticBench: A Benchmark for Reasoning over Rules. arXiv:2604.04443. https://arxiv.org/abs/2604.04443 . STATUS: VERIFIED (basis: strand B, arXiv page).
- [Feng et al. 2026] Feng, Y., Mao, T., Arekar, D., Zhong, T., Huang, J., Si, X., Li, Z. (2026). Aligning Faithfulness for Theory-Scale Autoformalization. arXiv:2610.18498. https://arxiv.org/abs/2610.18498 . STATUS: VERIFIED (basis: strand B, arXiv page).
- [Fuchs et al. 2008] Fuchs, N. E., Kaljurand, K., Kuhn, T. (2008). Attempto Controlled English for Knowledge Representation. Reasoning Web, LNCS, Springer, pp. 104–124. https://doi.org/10.1007/978-3-540-85658-0_3 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Goebel et al. 2024] Goebel, R., Kano, Y., Kim, M.-Y., Rabelo, J., Satoh, K., Yoshioka, M. (2024). Overview and Discussion of the Competition on Legal Information, Extraction/Entailment (COLIEE) 2023. Review of Socionetwork Strategies 18(1):27–47. https://pmc.ncbi.nlm.nih.gov/articles/PMC11026282/ STATUS: VERIFIED (basis: PMC page, read for strand B; the page was not reproducible by automated fetch on 2026-12-13, which met a reCAPTCHA).
- [Guha et al. 2023] Guha, N., Nyarko, J., Ho, D. E., Ré, C., and 36 others (2023). LegalBench: A Collaboratively Built Benchmark for Measuring Legal Reasoning in Large Language Models. arXiv:2308.11462. https://arxiv.org/abs/2308.11462 STATUS: VERIFIED (basis: arXiv abstract page).
- [Heydari and Leowald 2026] Heydari, A., Leowald, T. (2026). Closing the Loop: Formally Verified Law as a Reward Signal for Self-Improving Legal AI. arXiv:2606.23913. https://arxiv.org/abs/2606.23913 STATUS: VERIFIED (basis: arXiv page; PDF sections II.B, II.C, III.A read).
- [Holzenberger and Van Durme 2021] Holzenberger, N., Van Durme, B. (2021). Factoring Statutory Reasoning as Language Understanding Challenges. arXiv:2105.07903 (page says to appear in ACL 2021). https://arxiv.org/abs/2105.07903 STATUS: VERIFIED (basis: arXiv abstract page).
- [Holzenberger et al. 2020] Holzenberger, N., Blair-Stanek, A., Van Durme, B. (2020). A Dataset for Statutory Reasoning in Tax Law Entailment and Question Answering. arXiv:2005.05257. https://arxiv.org/abs/2005.05257 . STATUS: VERIFIED (basis: strand B, arXiv page).
- [Horner et al. 2025] Horner, E., Mateis, C., Governatori, G., Ciabattoni, A. (2025). Toward Robust Legal Text Formalization into Defeasible Deontic Logic using LLMs. arXiv:2506.08899. https://arxiv.org/abs/2506.08899 STATUS: VERIFIED (basis: arXiv abstract page).
- [Hsia et al. 2026] Hsia, Y.-S., Yu, F., Jiang, J.-H. R. (2026). Neuro-Symbolic Compliance: Integrating LLMs and SMT Solvers for Automated Financial Legal Analysis. arXiv:2601.06181 (the arXiv comments say accepted by the 2nd ACM AIware Conference). https://arxiv.org/abs/2601.06181 . STATUS: VERIFIED (basis: arXiv abstract page).
- [Jurayj et al. 2025] Jurayj, W., Holzenberger, N., Van Durme, B. (2025; v3 2026). Language Models and Logic Programs for Trustworthy Tax Reasoning. arXiv:2508.21051 (page: accepted to AAAI 2026). https://arxiv.org/abs/2508.21051 STATUS: VERIFIED (basis: arXiv abstract page).
- [Kamp and Reyle 1993] Kamp, H., Reyle, U. (1993). From Discourse to Logic. Springer. https://doi.org/10.1007/978-94-017-1616-1 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Kant et al. 2025] Kant, M., Nabi, S., Kant, M., Scharrer, R., Ma, M., Nabi, M. (2025). Towards Robust Legal Reasoning: Harnessing Logical LLMs in Law. arXiv:2502.17638. https://arxiv.org/abs/2502.17638 STATUS: VERIFIED (basis: arXiv page and PDF, footnote 3).
- [Kowalski and Datoo 2022] Kowalski, R., Datoo, A. (2022; online first 2021). Logical English meets legal English for swaps and derivatives. Artificial Intelligence and Law 30(2):163–197. https://doi.org/10.1007/s10506-021-09295-3 STATUS: VERIFIED (basis: Crossref record only, including its abstract field; DOI registry record matched, Crossref, 2026-12-13).
- [Kuhn 2014] Kuhn, T. (2014). A Survey and Classification of Controlled Natural Languages. Computational Linguistics 40(1):121–170. https://aclanthology.org/J14-1005/ STATUS: VERIFIED (basis: ACL Anthology page and PDF first page).
- [Li et al. 2024] Li, Z., Wu, Y., Li, Z., Wei, X., Zhang, X., Yang, F., Ma, X. (2024). Autoformalize mathematical statements by symbolic equivalence and semantic consistency. arXiv:2410.20936 (the page's comments say NeurIPS 2024). https://arxiv.org/abs/2410.20936 . STATUS: VERIFIED (basis: arXiv page, strand B).
- [Lorenzo et al. 2025] Lorenzo, G., Pietromatera, A., Holzenberger, N. (2025). Translating Tax Law to Code with LLMs: A Benchmark and Evaluation Framework. Proceedings of the Natural Legal Language Processing Workshop 2025, pp. 31-47. https://aclanthology.org/2025.nllp-1.4/. STATUS: VERIFIED (basis: ACL Anthology page).
- [Lu et al. 2025] Lu, J., Wan, Y., Huang, Y., Xiong, J., Liu, Z., Guo, Z. (2025). FormalAlign: Automated Alignment Evaluation for Autoformalization. ICLR 2025. https://arxiv.org/abs/2410.10135 STATUS: VERIFIED (basis: arXiv page and ICLR proceedings page, read for strand B; the link check opened only the arXiv page, which names no venue).
- [Olausson et al. 2023] Olausson, T. X., et al. (7 authors) (2023). LINC: A Neurosymbolic Approach for Logical Reasoning by Combining Language Models with First-Order Logic Provers. EMNLP 2023, pp. 5153–5176. https://arxiv.org/abs/2310.15164 STATUS: VERIFIED (basis: arXiv abstract page).
- [Pan et al. 2023] Pan, L., Albalak, A., Wang, X., Wang, W. Y. (2023). Logic-LM: Empowering Large Language Models with Symbolic Solvers for Faithful Logical Reasoning. arXiv:2305.12295 (page comment: Findings of EMNLP 2023). https://arxiv.org/abs/2305.12295 STATUS: VERIFIED (basis: arXiv abstract page).
- [Poiroux et al. 2024] Poiroux, A., Weiss, G., Kunčak, V., Bosselut, A. (2024; v3 2025). Reliable Evaluation and Benchmarks for Statement Autoformalization. arXiv:2406.07222 (page: accepted to EMNLP 2025). https://arxiv.org/abs/2406.07222 STATUS: VERIFIED (basis: arXiv abstract page).
- [Ranta 2004] Ranta, A. (2004). Grammatical Framework. Journal of Functional Programming 14(2):145–189. https://doi.org/10.1017/S0956796803004738 STATUS: VERIFIED (basis: publisher page via DOI).
- [Robaldo et al. 2020] Robaldo, L., Bartolini, C., Lenzini, G. (2020). The DAPRECO Knowledge Base: Representing the GDPR in LegalRuleML. LREC 2020, pp. 5688–5697. https://aclanthology.org/2020.lrec-1.698/ STATUS: VERIFIED (basis: ACL Anthology page).
- [Schwitter and Fuchs 1996] Schwitter, R., Fuchs, N. E. (1996). Attempto – From Specifications in Controlled Natural Language towards Executable Specifications. arXiv cmp-lg/9603004. https://arxiv.org/abs/cmp-lg/9603004 STATUS: VERIFIED (basis: arXiv abstract page).
- [Singhal and Breaux 2025] Singhal, A., Breaux, T. (2025). Legal Requirements Translation from Law. arXiv:2507.02846 (page: accepted at RE 2025). https://arxiv.org/abs/2507.02846 STATUS: VERIFIED (basis: arXiv abstract page).
- [Sun et al. 2023] Sun, C., Sheng, Y., Padon, O., Barrett, C. (2023). Clover: closed-loop verifiable code generation. arXiv:2310.17807. https://arxiv.org/abs/2310.17807 . STATUS: VERIFIED (basis: arXiv page, strand B).
- [van Noord et al. 2018] van Noord, R., Abzianidze, L., Toral, A., Bos, J. (2018). Exploring Neural Methods for Parsing Discourse Representation Structures. TACL 6:619–633. https://aclanthology.org/Q18-1043/ STATUS: VERIFIED (basis: ACL Anthology page).
- [Vernie and Grabmair 2026] Vernie, J., Grabmair, M. (2026). By their fruits you will know them: comparing formalizations of law by the decisions they encode. arXiv:2605.25186, v2 17 Sep 2026 (arXiv comments say accepted at EMNLP 2026). https://arxiv.org/abs/2605.25186 ; code and data https://doi.org/10.5281/zenodo.22128911 . STATUS: VERIFIED (basis: strand A, arXiv page; body and Zenodo record read for this survey through a summarising fetch tool, 2026-12-13; the full PDF text of v2, and the HTML of v2 for sections 1–5.3 and Appendix D.1 verbatim with later appendices as a summary only, were also read by writing agents).
- [Wang et al. 2022] Wang, X., Wei, J., Schuurmans, D., Le, Q., Chi, E., Narang, S., Chowdhery, A., Zhou, D. (2022). Self-consistency improves chain of thought reasoning in language models. arXiv:2203.11171 (the page's comments say ICLR 2023). https://arxiv.org/abs/2203.11171 . STATUS: VERIFIED (basis: arXiv page, strand B).
- [Wang et al. 2026] Wang, O. P., Wong-Toropainen, S., Amrollahi, D., Bai, R., Bansal, T., Garg, A., Gilpin, L. H. (2026). Know Your Limits: On the Faithfulness of LLMs as Solvers and Autoformalizers in Legal Reasoning. arXiv:2606.16118. https://arxiv.org/abs/2606.16118 STATUS: VERIFIED (basis: arXiv abstract page).
- [Wilmont et al. 2021] Wilmont, I., Dulfer, D., Hof, J., Corsius, M., Hoppenbrouwers, S. (2021). A quality evaluation framework for a CNL for agile law execution. CNL 2020/21. https://aclanthology.org/2021.cnl-1.9/ STATUS: VERIFIED (basis: listing in the ACL Anthology volume; paper not read).
- [Wu et al. 2022] Wu, Y., Jiang, A. Q., Li, W., Rabe, M. N., Staats, C., Jamnik, M., Szegedy, C. (2022). Autoformalization with Large Language Models. arXiv:2205.12615. https://arxiv.org/abs/2205.12615 STATUS: VERIFIED (basis: arXiv abstract page; venue not on the page).
- [Wyner and Governatori 2013] Wyner, A., Governatori, G. (2013). A study on translating regulatory rules from natural language to defeasible logic. Joint Proceedings of RuleML 2013 (Rule Challenge, Human Language Technology track, Doctoral Consortium), CEUR Workshop Proceedings vol. 1004, paper 16. https://ceur-ws.org/Vol-1004/paper16.pdf . STATUS: VERIFIED (basis: CEUR index and PDF pages 1-2 read for strand B; the contents page spells the title "Defeasible Logics"; the link check saw PDF page 1, which prints no venue).
- [Yadamsuren et al. 2025] Yadamsuren, Platt, Diaz (2025). LLM-Assisted Formalization Enables Deterministic Detection of Statutory Inconsistency in the Internal Revenue Code. arXiv:2511.11954. https://arxiv.org/abs/2511.11954 STATUS: VERIFIED (basis: arXiv abstract page).
- [Ye et al. 2023] Ye, X., Chen, Q., Dillig, I., Durrett, G. (2023). SatLM: Satisfiability-Aided Language Models Using Declarative Prompting. arXiv:2305.09656 (page comment: NeurIPS 2023). https://arxiv.org/abs/2305.09656 STATUS: VERIFIED (basis: arXiv abstract page).
- [Zhang et al. 2026] Zhang, K., Gallardo Candela, P., Murthy, S., Xie, Y., Wang, Z., Raissi, M. (2026). Beyond compilation: evaluating faithful natural-language-to-Lean statement formalization. arXiv:2606.31002. https://arxiv.org/abs/2606.31002 . STATUS: VERIFIED (basis: arXiv page, strand B; preprint).
- [Zin et al. 2026] Zin et al. (10 authors) (2026). Can Legislation Be Made Machine-Readable in PROLEG? arXiv:2601.01477. https://arxiv.org/abs/2601.01477 STATUS: VERIFIED (basis: arXiv abstract page).

### E. Rules as code: languages, logics, standards, programmes and communities

- [Accord Project site] https://accordproject.org/ ; https://github.com/accordproject/template-archive STATUS: VERIFIED (basis: site and GitHub API).
- [Akoma Ntoso Part 2] OASIS (2018). Akoma Ntoso Version 1.0, Part 2: Specifications (Version 1.0 an OASIS Standard since 29 August 2018, per strand G's reading of Part 1). https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part2-specs.html. STATUS: VERIFIED (basis: page read, for the existence of the elements only).
- [Alchourron et al. 1985] Alchourron, C. E., Gardenfors, P., Makinson, D. (1985). On the logic of theory change: Partial meet contraction and revision functions. Journal of Symbolic Logic 50(2), 510-530. https://www.cambridge.org/core/product/7ED837BAD5FB6D9A7C77906D73527F9C. STATUS: VERIFIED (basis: publisher page with abstract).
- [Alur and Dill 1994] Alur, R., Dill, D. L. (1994). A theory of timed automata. Theoretical Computer Science 126(2), 183-235. https://www.cis.upenn.edu/~alur/TCS94.pdf. STATUS: VERIFIED (basis: PDF header).
- [Anderson 1958] Anderson, A. R. (1958). A Reduction of Deontic Logic to Alethic Modal Logic. Mind 67(265), 100-103. https://doi.org/10.1093/mind/LXVII.265.100. STATUS: VERIFIED (basis: publisher page for the fields; the content as described in the Stanford Encyclopedia's "Deontic Logic", section 3.1).
- [Arias et al. 2023] Arias, J., Moreno-Rebato, M., Rodriguez-Garcia, J. A., Ossowski, S. (2023). Automated legal reasoning with discretion to act using s(LAW). Artificial Intelligence and Law. https://arxiv.org/abs/2401.14511 STATUS: VERIFIED (basis: arXiv abstract page).
- [Basu et al. 2019] Basu, S., Foster, N., Grimmelmann, J. (2019). Property Conveyances as a Programming Language. Onward! 2019. https://doi.org/10.1145/3359591.3359734 ; https://www.cs.cornell.edu/~jnfoster/papers/conveyances19.pdf. STATUS: VERIFIED (basis: PDF read; DOI registry record matched, Crossref, 2026-12-13).
- [Basu et al. 2022] Basu, S., Foster, N., Grimmelmann, J., Parikh, S., Richardson, R. (2022). A Programming Language for Future Interests. 24 Yale Journal of Law & Technology 75. https://yjolt.org/sites/default/files/grimmelmann_-_a_programming_language_for_future_interests.pdf. STATUS: PARTIAL (basis: record or page 1 only for the citation: the PDF was read for strand G and the quoted phrases re-checked by an independent reader, but the first page number is inferred from the contents list, and the link check saw no year, journal or page on page 1).
- [Beeck Center site] Georgetown Beeck Center. AI-Powered Rules as Code: Experiments with Public Benefits Policy (web page, no date shown; its first experiments, June to September 2024, ran during the Policy2Code Prototyping Challenge). https://beeckcenter.georgetown.edu/?p=10660 . STATUS: VERIFIED (basis: page fetched; title as the link check read it).
- [Bench-Capon n.d.] Bench-Capon, T. J. M. (no date on the page). HYPO's Legacy: Introduction to the Virtual Special Issue. Artificial Intelligence and Law (volume not shown). https://www.csc.liv.ac.uk/~tbc/publications/hypoLegacy.pdf. STATUS: PARTIAL (basis: author manuscript; year and volume not shown).
- [Blawx repo] Lexpedite/blawx. https://github.com/Lexpedite/blawx STATUS: VERIFIED (basis: repository page and GitHub API).
- [Camunda DMN docs] https://docs.camunda.io/docs/components/modeler/dmn/ STATUS: VERIFIED (basis: page fetched; OMG specification UNREACHED, HTTP 403).
- [Catala repo] CatalaLang/catala. https://github.com/CatalaLang/catala . STATUS: VERIFIED (basis: strands A and C, repository page and API, 2026-12-13).
- [CDS 2023] CanmetMINING Team, Natural Resources Canada (2023). Mining for ideas to simplify a complex process. Canadian Digital Service blog, 12 Oct 2023. https://digital.canada.ca/2023/10/12/mining-for-ideas-to-simplify-a-complex-process STATUS: VERIFIED (basis: page fetched).
- [CEUR Vol-4286] Companion proceedings of RuleML+RR 2026. https://ceur-ws.org/Vol-4286/ STATUS: VERIFIED (basis: CEUR page).
- [Chisholm 1963] Chisholm, R. M. (1963). Contrary-To-Duty Imperatives and Deontic Logic. Analysis 24(2), 33-36. https://academic.oup.com/analysis/article-lookup/doi/10.1093/analys/24.2.33. STATUS: VERIFIED (basis: publisher page; it shows no abstract or text).
- [CNAF 2026] CNAF (2026). La Cnaf et Inria s'engagent ensemble pour développer Catala, press release, 8 Jun 2026. https://caf.fr/professionnels/presse/publications/la-cnaf-et-inria-s-engagent-ensemble-pour-developper-catala-une-solution-souveraine-de-calcul-des . STATUS: VERIFIED (basis: strands C and H; the link check timed out).
- [Daskalopulu 2000] Daskalopulu, A. (2000). Model Checking Contractual Protocols. JURIX 2000, 35-47. https://arxiv.org/abs/cs/0106009. STATUS: VERIFIED (basis: arXiv page).
- [Day count convention page] Wikipedia, "Day count convention" (opened 2026-12-13; it attributes several of its formulas to section 4.16 of the 2006 ISDA Definitions, which were not opened). https://en.wikipedia.org/wiki/Day_count_convention. STATUS: VERIFIED (basis: page read; a secondary source).
- [Dung 1995] Dung, P. M. (1995). On the acceptability of arguments and its fundamental role in nonmonotonic reasoning, logic programming and n-person games. Artificial Intelligence 77(2):321–357. https://doi.org/10.1016/0004-3702(94)00041-X STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Ellul and Pace 2022] Ellul, J., Pace, G. J. (2022). SoliNomic: a self-modifying smart contract game exploring reflexivity in law. In Disruptive Technologies in Media, Arts and Design, Lecture Notes in Networks and Systems 382, Springer, 3-14. https://www.um.edu.mt/library/oar/handle/123456789/136411. STATUS: VERIFIED (basis: university repository record with abstract).
- [Farrell et al. 2005] Farrell, A. D. H., Sergot, M., Sallé, M., Bartolini, C. (2005). Using the event calculus for tracking the normative state of contracts. IJCIS 14, pp. 99–129. https://doi.org/10.1142/s0218843005001110 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Feng et al. 2023] Feng, N., Marsso, L., Sabetzadeh, M., Chechik, M. (2023). Early verification of legal compliance via bounded satisfiability checking. CAV 2023, LNCS, pp. 374-396. https://doi.org/10.1007/978-3-031-37709-9_18 ; arXiv:2209.04052. STATUS: VERIFIED (basis: Crossref record and arXiv page, strand A; abstract read via OpenAlex by a writing agent; DOI registry record matched, Crossref, 2026-12-13).
- [Finan and Leyerle 1988] Finan and Leyerle (1987 or 1988). The Perp Rule Program: Computerizing the Rule Against Perpetuities. Jurimetrics Journal 28, 317-335. STATUS: UNVERIFIED (basis: no page of the paper opened; fields from citations in Basu et al. 2019 and Basu et al. 2022, which give different years).
- [Flood and Goodenough 2015] Flood, M. D., Goodenough, O. R. (2015, revised 27 March 2017). Contract as Automaton: The Computational Representation of Financial Agreements. Office of Financial Research Working Paper 15-04. https://www.financialresearch.gov/working-papers/files/OFRwp-2015-04_Contract-as-Automaton-The-Computational-Representation-of-Financial-Agreements.pdf. STATUS: VERIFIED (basis: PDF read in full for strand G; quotations re-checked by an independent reader; the link check saw page 1 only).
- [Flood and Goodenough 2022] Flood, M. D., Goodenough, O. R. (2022; online 13 October 2021). Contract as automaton: representing a simple financial agreement in computational form. Artificial Intelligence and Law 30, 391-416. https://doi.org/10.1007/s10506-021-09300-9. STATUS: VERIFIED (basis: Springer page, metadata and abstract only; DOI registry record matched, Crossref, 2026-12-13).
- [Gelfond and Lifschitz 1988] Gelfond, Lifschitz (1988). The stable model semantics for logic programming. Proceedings of the International Logic Programming Conference and Symposium, MIT Press, 1070-1080. https://www.cs.utexas.edu/~ai-lab/pub-view.php?PubID=961. STATUS: VERIFIED (basis: publication page with abstract).
- [Gordon et al. 2007] Gordon, T. F., Prakken, H., Walton, D. (2007). The Carneades Model of Argument and Burden of Proof. Artificial Intelligence 171(10-15), 875-896. https://tfgordon.github.io/publications/GordonPrakkenWalton2007b.pdf. STATUS: PARTIAL (basis: authors, title, year and abstract from the preprint; journal, volume and pages from a bibliography page).
- [Goutagny et al. 2025] Goutagny, P., Fromherz, A., Monat, R. (2025). CUTECat: concolic execution for computational law. LNCS, pp. 31-61. https://doi.org/10.1007/978-3-031-91121-7_2 . STATUS: VERIFIED (basis: strand A, OpenAlex record and arXiv page; venue ESOP 2025 UNVERIFIED; DOI registry record matched, Crossref, 2026-12-13).
- [Governatori and Rotolo 2006] Governatori, G., Rotolo, A. (2006). Logic of Violations: A Gentzen System for Reasoning with Contrary-To-Duty Obligations. Australasian Journal of Logic 4, 193-215. https://ojs.victoria.ac.nz/ajl/article/view/1780. STATUS: PARTIAL (basis: record or page 1 only: journal page and PDF header read for strand G; the journal page, reopened by the link check, does not show the pages).
- [Governatori et al. 2007] Governatori, Rotolo, Riveret, Palmirani, Sartor (2007). Variants of temporal defeasible logics for modelling norm modifications. ICAIL 2007. https://www.sciweavers.org/node/183712. STATUS: VERIFIED (basis: listing page with title, authors, venue, year and abstract; pages not shown).
- [Gupta et al. 2026] Gupta, G., Rajasekharan, A., Tudor, A., Salazar, E., Arias, J. (2026). Modeling Deontic Modal Logic in ASP. EPTCS 450 (ICLP 2026), pp. 325–345. https://arxiv.org/abs/2507.05519 STATUS: VERIFIED (basis: arXiv abstract page).
- [Harel 1987] Harel, D. (1987). Statecharts: a visual formalism for complex systems. Science of Computer Programming 8, 231-274. https://www.state-machine.com/doc/Harel87.pdf. STATUS: VERIFIED (basis: first-page image).
- [Hoare 1978] Hoare (1978). Communicating sequential processes. Communications of the ACM 21(8), from p. 666. https://www.cs.cmu.edu/~crary/819-f09/Hoare78.pdf. STATUS: VERIFIED (basis: PDF read).
- [Hohfeld 1913] Hohfeld, W. N. (1913). Some Fundamental Legal Conceptions as Applied in Judicial Reasoning. Yale Law Journal 23(1). https://doi.org/10.2307/785533 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Hvitved 2012] Hvitved, T. (2012). Contract Formalisation and Modular Implementation of Domain-Specific Languages. PhD dissertation, University of Copenhagen. https://di.ku.dk/english/research/phd/phd-theses/2011/hvitved12phd.pdf. STATUS: VERIFIED (basis: PDF text read).
- [IAAIL site] https://iaail.org/ STATUS: VERIFIED (basis: page fetched).
- [Interoperable Europe Catala page] EU OSS catalogue entry for Catala, dated 13/11/2026. https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/catala STATUS: VERIFIED (basis: page fetched; its production claim is UNCONFIRMED).
- [Jensen and Snodgrass 1997] Jensen and Snodgrass (1997). Temporal Data Management. TimeCenter Technical Report TR-17, 9 June 1997. https://homes.cs.aau.dk/~csj/Papers/Files/1997_jensenTR-17.pdf. STATUS: VERIFIED (basis: report read; the 1999 journal version is UNVERIFIED and not cited).
- [JURIX site] https://jurix.nl/ STATUS: VERIFIED (basis: call-for-papers page; does not itself confirm the event took place).
- [Lam and Governatori 2009] Lam, H.-P., Governatori, G. (2009). The Making of SPINdle. RuleML 2009, pp. 315–322. https://doi.org/10.1007/978-3-642-04985-9_29 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Lawsky 2018] Lawsky, S. B. (2018; online first 2017). A Logic for Statutes. Florida Tax Review 21(1). https://scholarship.law.ufl.edu/ftr/vol21/iss1/2/ STATUS: VERIFIED (basis: repository page, which shows 2018; the Crossref DOI 10.5744/ftr.2017.0002 carries 2017).
- [Lean Zulip 2025] Lean Zulip archive, "Legal and Lean". https://leanprover-community.github.io/archive/stream/236449-Program-verification/topic/Legal.20and.20Lean.html STATUS: VERIFIED (basis: archive page).
- [lean-canadian-law repo] richardsondx/lean-canadian-law. https://github.com/richardsondx/lean-canadian-law STATUS: VERIFIED (basis: repository page, some figures from a fetch summary of the README; LICENSE read for strand D; the link check saw the LICENSE file listed and "MIT" only in a summarised part of the README).
- [lean-ch-law repo] lean-ch-law, Swiss federal law in Lean. https://github.com/swissspidy/lean-ch-law . STATUS: VERIFIED (basis: README at the repository's tip, pushed 2026-12-12T23:49Z, read for strand D, which reports "Confirmed (381)"; licence Apache-2.0).
- [LegalLean site] Aguilar Pelaez, E. LegalLean. https://legal-lean.aguilar-pelaez.co.uk/ STATUS: VERIFIED (basis: page fetched).
- [Lexifina repo] Lexifina, `global-law` and `lean-us-law`. https://github.com/lexifina/global-law ; https://github.com/Lexifina. STATUS: VERIFIED (basis: repository pages and GitHub API, strand C; the link check opened only `global-law`, which shows CC0 and does not name `lean-us-law`).
- [LexImpact site] https://leximpact.an.fr/ STATUS: VERIFIED (basis: page fetched).
- [Lindqvist 2026] Lindqvist, A. (2026). Rules as Code in practice. Interoperable Europe news, 25 Mar 2026. https://interoperable-europe.ec.europa.eu/collection/eugovtech/news/rules-code-practice STATUS: VERIFIED (basis: page fetched).
- [Logical English 2 repo] LogicalContractsOrg/LogicalEnglish (archived 7 December 2026) and LogicalContractsOrg/LogicalEnglish2 (Apache-2.0). https://github.com/LogicalContractsOrg/LogicalEnglish ; https://github.com/LogicalContractsOrg/LogicalEnglish2. STATUS: VERIFIED (basis: repository pages and API records, strands B and C; the link check opened only the archived repository, whose page shows Apache-2.0 and points to the successor, and did not see the successor's licence).
- [Logical English repo] LogicalContractsOrg/LogicalEnglish (archived 7 Dec 2026). https://github.com/LogicalContractsOrg/LogicalEnglish STATUS: VERIFIED (basis: repository page and API).
- [McNamara and Van De Putte 2006] McNamara, P., Van De Putte, F. (2006, substantive revision 23 November 2026). Deontic Logic. Stanford Encyclopedia of Philosophy. https://plato.stanford.edu/entries/logic-deontic/. STATUS: VERIFIED (basis: page read, partly through a summarising fetch).
- [Merigoux et al. 2021a] Merigoux, D., Chataing, N., Protzenko, J. (2021). Catala: a programming language for the law. Proceedings of the ACM on Programming Languages 5 (ICFP 2021), 1-29. https://doi.org/10.1145/3473582 ; https://arxiv.org/abs/2103.03198. STATUS: PARTIAL (basis: authors, title, year and full text verified on arXiv v2; the venue was verified from a Crossref record and the Microsoft Research page by two readings and left unverified by a third, which could not open the ACM page; DOI registry record matched, Crossref, 2026-12-13).
- [Merigoux et al. 2021b] Merigoux, D., Monat, R., Protzenko, J. (2021). A Modern Compiler for the French Tax Code. arXiv:2011.07966. https://www.microsoft.com/en-us/research/?p=725464 STATUS: PARTIAL (basis: Microsoft Research page read; venue and DOI not verified).
- [Milner 1980] Milner (listed as editor on the page) (1980). A Calculus of Communicating Systems. Lecture Notes in Computer Science 92, Springer. https://link.springer.com/book/10.1007/3-540-10235-3. STATUS: VERIFIED (basis: publisher page; DOI registry record matched, Crossref, 2026-12-13).
- [Mohun and Roberts 2020] Mohun, J., Roberts, A. (2020). Cracking the Code: Rulemaking for humans and machines. OECD Working Papers on Public Governance No. 42. DOI 10.1787/3afe6ba5-en. https://ideas.repec.org/p/oec/govaaa/42-en.html STATUS: VERIFIED (basis: a 110-page PDF copy supplied by the survey's owner, read on 13 December 2026: cover, forward, contents, executive summary and selected passages from its text layer; RePEc record; the OPSI page itself still refuses automated fetches).
- [NZ Service Innovation Lab page] New Zealand Service Innovation Lab. Better Rules and Legislation as Code (web page, no date shown). https://serviceinnovationlab.github.io/projects/legislation-as-code STATUS: VERIFIED (basis: page fetched).
- [OASIS 2021] OASIS (2021). LegalRuleML Core Specification Version 1.0, OASIS Standard, 30 August 2021. https://docs.oasis-open.org/legalruleml/legalruleml-core-spec/v1.0/os/legalruleml-core-spec-v1.0-os.html . STATUS: VERIFIED (basis: strand C).
- [OASIS 2026] OASIS (2026). "Akoma Ntoso V2.0 Approved as OASIS Standard", news, 13 October 2026. https://www.oasis-open.org/2026/10/13/ . STATUS: VERIFIED (basis: strand C, OASIS news page; specification not read).
- [OECD 2026] OECD (2026). Consultation on the digital provision of law: Towards a shared reference framework for Law as Code (public consultation, submissions 29 July 2026 to 30 April 2027). https://www.oecd.org/en/events/public-consultations/2026/07/consultation-on-the-digital-provision-of-law-towards-a-shared-reference-framework-for-law-as-code.html. STATUS: VERIFIED (basis: page text read in a browser on 2026-12-13; no links followed; paraphrased here; the link check met HTTP 403 and could not reopen it).
- [OpenFisca site] https://openfisca.org/en/ ; https://github.com/openfisca/openfisca-core STATUS: VERIFIED (basis: pages and GitHub API).
- [Palmirani and Brighi 2006] Palmirani and Brighi (2006). Time model for managing the dynamic of normative system. In Electronic Government, Springer. https://doi.org/10.1007/11823100_19. STATUS: VERIFIED (basis: Springer Professional page; series, volume and pages not shown; DOI registry record matched, Crossref, 2026-12-13).
- [Parvizimosaed et al. 2022a] Parvizimosaed, A., Roveri, M., Rasti, A., Amyot, D., Logrippo, L., Mylopoulos, J. (2022). Model-checking legal contracts with SymboleoPC. MODELS 2022, pp. 278-288. https://doi.org/10.1145/3550355.3552449 . STATUS: VERIFIED (basis: Crossref record, strand A; content from title; DOI registry record matched, Crossref, 2026-12-13).
- [Parvizimosaed et al. 2022b] Parvizimosaed, A., Sharifi, S., Amyot, D., Logrippo, L., Roveri, M., Rasti, A., Roudak, A., Mylopoulos, J. (2022). Specification and analysis of legal contracts with Symboleo. Software and Systems Modeling 21, 2395-2427. https://doi.org/10.1007/s10270-022-01053-6. STATUS: VERIFIED (basis: Springer page; DOI registry record matched, Crossref, 2026-12-13).
- [Parvizimosaed et al. 2024] Parvizimosaed, A., Roveri, M., Rasti, A., Anda, A., Alfuhaid, A., Amyot, D., Logrippo, L., Mylopoulos, J. (2024). SymboleoPC: checking properties of legal contracts. Software and Systems Modeling 24(4): 1093-1126. https://doi.org/10.1007/s10270-024-01180-2 . STATUS: VERIFIED (basis: strand A, OpenAlex record; DOI registry record matched, Crossref, 2026-12-13).
- [PolicyEngine site] https://policyengine.org/ ; https://github.com/PolicyEngine/policyengine-us STATUS: VERIFIED (basis: pages and GitHub API).
- [Prakken and Sartor 2009] Prakken, H., Sartor, G. (2009). A Logical Analysis of Burdens of Proof. In Kaptein, Prakken and Verheij (eds.), Legal Evidence and Proof: Statistics, Stories, Logic, Ashgate, 223-253. https://webspace.science.uu.nl/~prakk101/pubs/p+sbop09.pdf. STATUS: VERIFIED (basis: author's copy).
- [Prakken and Sartor 2015] Prakken, H., Sartor, G. (2015). Law and logic: a review from an argumentation perspective. Artificial Intelligence 227:214–245. https://doi.org/10.1016/j.artint.2015.06.005 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [Prakken and Sergot 1996a] Prakken, H., Sergot, M. (1996). Contrary-to-duty obligations. Studia Logica 57, 91-115. https://link.springer.com/article/10.1007/BF00370671. STATUS: VERIFIED (basis: Springer page, abstract only; DOI registry record matched, Crossref, 2026-12-13).
- [Prakken and Sergot 1996b] Prakken, H., Sergot, M. Dyadic deontic logic and contrary-to-duty obligations (a proof dated 27 September 1996). https://webspace.science.uu.nl/~prakk101/pubs/DyadicCTD.pdf. STATUS: PARTIAL (basis: authors, title and abstract on the PDF; venue and year not shown).
- [Prisacariu and Schneider 2012] Prisacariu, C., Schneider, G. (2012). A dynamic deontic logic for complex contracts. Journal of Logic and Algebraic Programming 81. https://www.cse.chalmers.se/~gersch/jlap2012.pdf. STATUS: PARTIAL (basis: author preprint of 2 August 2011 read; a Crossref record seen for strand C gives pp. 458–490 and https://doi.org/10.1016/j.jlap.2012.03.003 , but the published version was not opened, so its issue and final year are UNVERIFIED).
- [PSX 2024] Public Sector Experimentation Team (PSX), Canada School of Public Service (2024). Rules as Code in Canada: Summary of Experiments and Lessons Learned (slide deck, 30 slides, February 2024). https://oecd-opsi.org/wp-content/uploads/2024/04/Rules-as-Code-in-Canada.pdf STATUS: VERIFIED (basis: a PDF copy supplied by the survey's owner, read on 13 December 2026 from its text layer and first slides; the URL is the OPSI-hosted address recorded by the research strands, which refused automated fetches; slides whose text layer holds only headings were not examined as images).
- [ProLaLa site] https://prolala.github.io/ STATUS: VERIFIED (basis: page fetched).
- [Publicodes repo] https://github.com/publicodes/publicodes ; https://mon-entreprise.urssaf.fr/ STATUS: VERIFIED (basis: GitHub API and page).
- [Sagiv and Ross n.d.] Sagiv and Ross (no date on the copy read). Monotonic Aggregation in Deductive Databases. https://static.aminer.org/pdf/PDF/000/545/459/monotonic_aggregation_in_deductive_databases.pdf. STATUS: PARTIAL (basis: title, authors and content from the copy; venue and year not shown).
- [Satoh et al. 2011] Satoh, K., Asai, K., Kogawa, T., Kubota, M., Nakamura, M., Nishigai, Y., Shirakawa, K., Takano, C. (2011). PROLEG: An Implementation of the Presupposed Ultimate Fact Theory of Japanese Civil Code by PROLOG Technology. In New Frontiers in Artificial Intelligence, Springer. https://doi.org/10.1007/978-3-642-25655-4_14. STATUS: VERIFIED (basis: Springer Professional page; pages not shown; DOI registry record matched, Crossref, 2026-12-13).
- [Satoh slides] Satoh, K. (undated). PROLEG slides ("PROLEG_ksatoh", 16 pages). https://prologyear.logicprogramming.org/docs/PROLEG_KenSatoh.pdf . STATUS: VERIFIED (basis: PDF read for strand G; an independent spot-check matched the rule-plus-exception translation).
- [SEP Many-Valued Logic] Stanford Encyclopedia of Philosophy, "Many-Valued Logic". https://plato.stanford.edu/entries/logic-manyvalued/. STATUS: VERIFIED (basis: page read; author line not seen).
- [SEP Modal Logic] Stanford Encyclopedia of Philosophy, "Modal Logic", section 16. https://plato.stanford.edu/entries/logic-modal/. STATUS: VERIFIED (basis: page read).
- [SEP Temporal Logic] Stanford Encyclopedia of Philosophy, "Temporal Logic", sections 5.2 to 5.4. https://plato.stanford.edu/entries/logic-temporal/. STATUS: VERIFIED (basis: page read; authors not shown in the fetch).
- [Sergot et al. 1986] Sergot, M. J., Sadri, F., Kowalski, R. A., Kriwaczek, F., Hammond, P., Cory, H. T. (1986). The British Nationality Act as a logic program. Communications of the ACM 29(5), 370-386. https://www.doc.ic.ac.uk/~rak/papers/British%20Nationality%20Act.pdf. STATUS: VERIFIED (basis: first page of the author-hosted PDF shows volume, issue, May 1986 and first page; the end page is from a reference list).
- [Sharifi et al. 2020] Sharifi, S., Parvizimosaed, A., Amyot, D., Logrippo, L., Mylopoulos, J. (2020). Symboleo: Towards a Specification Language for Legal Contracts. IEEE RE 2020, pp. 364–369. https://doi.org/10.1109/re48521.2020.00049 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [SIX Swiss Exchange 2025] SIX Swiss Exchange (2025). Guide to the Calculation of Accrued Interest on SWXess, SSX-ACI-CALC-501/E, Version 5.0.1, 21 January 2025. https://www.six-group.com/dam/download/the-swiss-stock-exchange/trading/trading-provisions/clearing-and-settlement/guide-to-calculation-of-accrued-interest-on-swxess.pdf. STATUS: VERIFIED (basis: PDF text layer).
- [Tarski 1955] Tarski (1955). A lattice-theoretical fixpoint theorem and its applications. Pacific Journal of Mathematics 5(2), 285-309. https://msp.org/pjm/1955/5-2/p11.xhtml. STATUS: VERIFIED (basis: metadata page).
- [van Binsbergen et al. 2020] van Binsbergen, L. T., Liu, L.-C., van Doesburg, R., van Engers, T. (2020). eFLINT: a domain-specific language for executable norm specifications. GPCE 2020, pp. 124–136. https://doi.org/10.1145/3425898.3426958 STATUS: VERIFIED (basis: Crossref record only; DOI registry record matched, Crossref, 2026-12-13).
- [van Binsbergen et al. 2025] van Binsbergen, L. T., Esterhuyse, C., Müller, T. (2025). Reflections on the design, applications and implementations of the normative specification language eFLINT. arXiv:2511.12276 (v1 15 Nov 2025; v3 4 Aug 2026); the arXiv page says a version, retitled, is published in the Journal of Computer Languages (2026), https://doi.org/10.1016/j.cola.2026.101411 , not opened. https://arxiv.org/abs/2511.12276 . STATUS: VERIFIED (basis: arXiv abstract page; journal version as the arXiv page states it).
- [van der Aalst 1998] van der Aalst, W. M. P. (1998). The application of Petri nets to workflow management. Journal of Circuits, Systems and Computers 8(1), 21-66. https://www.informatik.uni-hamburg.de/TGI/pnbib/v/van_der_aalst_w_m_p72.html. STATUS: VERIFIED (basis: bibliographic entry and the author's copy).
- [van der Meyden and Maher 2023] van der Meyden and Maher (2023). Simple Agreements for Future Equity - not so simple? Working paper, version 2, 18 April 2023. https://cgi.cse.unsw.edu.au/~meyden/research/SAFEnss.pdf. STATUS: VERIFIED (basis: PDF text layer).
- [Van Gelder et al. 1991] Van Gelder, Ross, Schlipf (1991). The well-founded semantics for general logic programs. Journal of the ACM 38(3). https://projects.csail.mit.edu/jacm/References/gelderrs1991:620.html. STATUS: VERIFIED (basis: index page; page ranges differ between indexes).
- [von Wright 1951] von Wright, G. H. (1951). Deontic Logic. Mind LX(237):1–15. https://doi.org/10.1093/mind/LX.237.1 STATUS: VERIFIED (basis: Crossref record only).

### F. Companies, investors and market

- [AICPA SOC AIUC site] AICPA-CIMA. SOC 2 + AIUC-1 resources. https://www.aicpa-cima.com/resources/landing/socaiuc . STATUS: VERIFIED (basis: strand H; launch date not printed).
- [AIUC ElevenLabs 2026] AIUC (2026). ElevenLabs secures first-of-its-kind AI agent insurance, 11 Feb 2026. https://aiuc.com/research/announcements/elevenlabs-secures-first-of-its-kind-ai-agent-insurance . STATUS: VERIFIED as a company claim (basis: strand H; insurer not named).
- [AIUC KPMG 2026] AIUC (2026). KPMG LLP becomes first Big Four firm with AIUC-1 certified AI capability, 27 Aug 2026. https://aiuc.com/research/announcements/kpmg-llp-becomes-first-big-four-firm-with-aiuc-1-certified-ai-capability . STATUS: VERIFIED (basis: strand H).
- [AIUC Schellman 2026] AIUC (2026). Schellman achieves AIUC-1 accreditation, 3 Feb 2026 (the page calls Schellman "the first authorized auditor of AIUC-1"). https://aiuc.com/research/announcements/schellman-becomes-first-aiuc1-auditor . STATUS: VERIFIED as a promotional claim (basis: strand H).
- [Anderson n.d.] Anderson, R. Why Information Security is Hard: An Economic Perspective. PDF, no year or venue printed (metadata creation date October 2001). https://www.cl.cam.ac.uk/~rja14/Papers/econ.pdf . STATUS: VERIFIED as to text (basis: strand H, PDF read in full); year and venue UNVERIFIED.
- [Apiax 2026] Apiax (2026). Apiax joins Behavox to bring Embedded Compliance to a Global Controls Platform. 8 Oct 2026. https://apiax.com/blog/apiax-joins-behavox STATUS: VERIFIED (basis: page fetched).
- [Apollo Catala site] Inria Apollo programme, Catala project page. https://apollo.inria.fr/projets/catala/ . STATUS: VERIFIED (basis: strand H; undated).
- [ARIA Safeguarded AI site] ARIA, Safeguarded AI programme page. https://www.aria.org.uk/opportunity-spaces/mathematics-for-safe-ai/safeguarded-ai/ . STATUS: VERIFIED in parts (basis: strand H; figure as printed in December 2026).
- [AWS ARc docs] AWS, Automated Reasoning checks, Bedrock user guide. https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html . STATUS: VERIFIED (basis: strand H).
- [AWS Bedrock pricing site] AWS, Amazon Bedrock pricing. https://aws.amazon.com/bedrock/pricing/ . STATUS: VERIFIED (basis: strand H; billing unit differs from the documentation page; the $0.17 figure came from a summarised part of the page and should be re-read before reuse).
- [Camunda site] https://camunda.com/ STATUS: VERIFIED (basis: home page and blog post of 11 Dec 2026; the link check opened only the home page).
- [Certora pricing site] Certora, pricing. https://www.certora.com/pricing . STATUS: VERIFIED, company-reported (basis: strand H).
- [Checkbox site] https://www.checkbox.ai/ STATUS: VERIFIED (basis: home and news pages; the link check opened only the home page).
- [CISA 2025a] CISA (2025). CISA statement on CVE program, 16 Apr 2025. https://www.cisa.gov/news-events/news/cisa-statement-cve-program . STATUS: VERIFIED (basis: strand H; prints no amount).
- [CrowdStrike release 2026] CrowdStrike (2026). Fiscal 2026 results, exhibit 99.1, 3 Mar 2026. https://www.sec.gov/Archives/edgar/data/1535527/000153552726000007/crwd-20260303xex991.htm . STATUS: VERIFIED, company-reported (basis: strand H).
- [DocuSign site] https://www.docusign.com . STATUS: VERIFIED (basis: strand H).
- [Drata site] https://drata.com . STATUS: VERIFIED, marketing (basis: strand H).
- [HackerOne report site] HackerOne (2026). HackerOne Security Research Report 2026, 10th edition (formerly the Hacker-Powered Security Report; $89.1 million of payouts for July 2025 to June 2026). https://www.hackerone.com/hacker-powered-security-report . STATUS: VERIFIED, company-reported (basis: strand H; title as the link check read it).
- [Harmonic Lean FRO donation 2026] Harmonic (2026). Donation to the Lean FRO, 11 Feb 2026. https://www.harmonic.fun/news/lean-fro-donation/ . STATUS: VERIFIED (basis: strand H).
- [Harmonic Series B 2025] Harmonic (2025). Series B, 9 Jul 2025. https://www.harmonic.fun/news/series-b/ . STATUS: VERIFIED, company-reported (basis: strand H).
- [Harmonic Series C 2025] Harmonic (2025). Series C, 25 Nov 2025. https://www.harmonic.fun/news/series-c/ . STATUS: VERIFIED, company-reported (basis: strand H; SiliconANGLE agrees).
- [Harvey post 2026a] Harvey (2026). $200M round, 25 Mar 2026, harvey.ai blog. URL not recorded. STATUS: VERIFIED, company-reported (basis: strand H; the exact URL was not recorded, so the check cannot be repeated from this line).
- [Harvey post 2026b] Harvey (2026). $550M round, 9 Sep 2026, harvey.ai blog. URL not recorded. STATUS: VERIFIED, company-reported (basis: strand H; the exact URL was not recorded, so the check cannot be repeated from this line).
- [IAM Access Analyzer pricing site] AWS, IAM Access Analyzer pricing. https://aws.amazon.com/iam/access-analyzer/pricing/ . STATUS: VERIFIED (basis: strand H).
- [Icertis partners site] https://www.icertis.com/partners . STATUS: VERIFIED (basis: strand H).
- [Ironclad site] https://ironcladapp.com . STATUS: VERIFIED (basis: strand H).
- [Khosla portfolio site] Khosla Ventures, portfolio. https://www.khoslaventures.com/portfolio . STATUS: VERIFIED (basis: strand H; undated page, read 2026-12-13).
- [Krebs 2025] Krebs, B. (2025). Funding Expires for Key Cyber Vulnerability Database, 15 Apr 2025. https://krebsonsecurity.com/2025/04/funding-expires-for-key-cyber-vulnerability-database/ . STATUS: VERIFIED, single outlet (basis: strand H; CISA later called it a contract administration issue).
- [Legalese site] https://legalese.com/ STATUS: VERIFIED (basis: page fetched 13 Dec 2026).
- [Legora Series D 2026] Legora (2026). Series D, 10 Mar 2026. https://legora.com/blog/series-d . STATUS: VERIFIED, company-reported (basis: strand H).
- [Lexifina site] https://lexifina.com/ STATUS: VERIFIED (basis: site posts of 4–8 Dec 2026).
- [Logos post 2026] Logos Research (2026). News post, 26 May 2026. https://www.logosresearch.ai/news/imperial-ai-reasoning-trustworthy/ . STATUS: VERIFIED (basis: strand H; amount, round and lead not stated).
- [Luminance 2026a] Booth-Clibborn, W. (2026). What Formal Verification can teach us about the Anthropic IPO. Luminance blog (visible date 10 Nov 2026; metadata 11 Dec 2026). https://www.luminance.com/blogs/what-formal-verification-can-teach-us-about-the-anthropic-ipo STATUS: VERIFIED (basis: page read in full by a fetch agent for this survey, 13 Dec 2026, and again the same day, verbatim, 15,542 characters; it does not contain the two phrases §8 takes from [Luminance 2026b]; not in the strand C report).
- [Luminance 2026b] Booth-Clibborn, W. (2026). Anthropic IPO: Findings from a formal model of the form S-1. Luminance blog (same two dates). https://www.luminance.com/blogs/formal-verification-applied-to-anthropic-s-1 STATUS: VERIFIED (basis: about four fifths read verbatim by a fetch agent for this survey, 13 Dec 2026, the rest as a summary, and re-read the same day, when the two phrases quoted or paraphrased in §8 were found verbatim in the first 39,911 of 50,698 characters; the last part of the page, about 10,800 characters, was seen only as a summary and is unverified; not in the strand C report). The Business Wire release of 11 Nov 2026 named in strand C: UNREACHED (not located).
- [Mes Aides site] beta.gouv.fr, Mes Aides. https://beta.gouv.fr/startups/mes-aides.html . STATUS: VERIFIED, single fetch (basis: strand H; undated; re-read before printing).
- [Neota Logic site] https://www.neotalogic.com/ STATUS: VERIFIED (basis: home page and blog post of 10 Dec 2026; the link check opened only the home page, which showed no post of 10 Dec 2026).
- [New York Life newsroom 2025] New York Life, partnership with Norm Ai. https://www.newyorklife.com/newsroom/partnership-with-norm-ai-to-transform-compliance . STATUS: VERIFIED (basis: strand H; page date 17 Jun 2025 conflicts with Norm's index, 9 Oct 2025).
- [Norm Ai release 2026] Norm Ai (2026). Series C release, 7 Jul 2026. https://www.norm.ai/resources/norm-ai-raises-20-million-at-a-1-2-billion-valuation . STATUS: VERIFIED, company-reported (basis: strand H; the URL slug says 20 million but the page's title and body say $120 million; SiliconANGLE and FinTech Global agree).
- [Norm Ai site] https://www.norm.ai/ STATUS: VERIFIED (basis: home and resources pages; the link check opened only the home page).
- [OpenFisca association site] https://openfisca.org/en/association . STATUS: VERIFIED (basis: strand H).
- [Pramaana post 2026] Pramaana Labs (2026). We raised $27M to build a compiler for mission-critical AI, company blog, 17 Jun 2026. https://pramaanalabs.ai/blog/we-raised-27m-to-build-a-compiler-for-mission-critical-ai . STATUS: VERIFIED, company-reported (basis: strand H; names tax, law, healthcare and finance as targets and does not name the lead investor).
- [Pramaana release 2026] Pramaana Labs (2026). Press release on its $27 million round led by Khosla Ventures, carried by The AI Insider, 29 Jun 2026. https://theaiinsider.tech/2026/06/29/pramaana-labs-raises-27m-led-by-khosla-ventures-to-build-the-ai-layer-that-proves-it-is-telling-the-truth/ . STATUS: VERIFIED, company-reported (basis: strand H).
- [Pramaana site] Pramaana Labs, home page. https://pramaanalabs.ai/ . STATUS: VERIFIED (basis: strand H; lists "Legal & regulatory compliance" as a domain, names no customer and publishes no price).
- [Rainbird site] https://rainbird.ai/ STATUS: VERIFIED (basis: home page and webinar page of 24 Nov 2026).
- [Rapid7 release 2026] Rapid7 (2026). Q4 and FY2025 results, 10 Feb 2026. https://www.sec.gov/Archives/edgar/data/1560327/000156032726000004/q42025rapid78-kex991.htm . STATUS: VERIFIED, company-reported (basis: strand H).
- [Rapid7 release 2026b] Rapid7 (2026). Q3 2026 results. https://www.sec.gov/Archives/edgar/data/1560327/000156032726000049/q32026rapid78-kex991.htm . STATUS: VERIFIED, company-reported (basis: strand H).
- [SEC 2023] US Securities and Exchange Commission (2023). Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure, Release 33-11216, 26 Jul 2023. https://www.sec.gov/files/rules/final/2023/33-11216.pdf . STATUS: VERIFIED (basis: strand H, final-rule PDF).
- [SiliconANGLE Axiom 2025] SiliconANGLE, 2 Oct 2025. https://siliconangle.com/2025/10/02/ai-startup-axiom-gets-64m-develop-new-knowledge-advanced-mathematics/ . STATUS: VERIFIED (basis: strand H).
- [SiliconANGLE Axiom 2026] SiliconANGLE, 12 Mar 2026. https://siliconangle.com/2026/03/12/verifiable-ai-startup-axiom-raises-200m-prove-ai-generated-code-safe/ . STATUS: VERIFIED (basis: strand H).
- [SiliconANGLE Legora 2026] SiliconANGLE, 21 Oct 2026. https://siliconangle.com/2026/10/21/legal-ai-startup-legora-raises-550m-at-8-8b-to-change-the-face-of-law/ . STATUS: VERIFIED (basis: strand H; Legora's customer counts differ across pages).
- [SiliconANGLE Pramaana 2026] SiliconANGLE, 17 Jun 2026. https://siliconangle.com/2026/06/17/pramaana-labs-raises-27m-make-ai-prove-answers/ . STATUS: VERIFIED (basis: strand H; this page does not use the word law).
- [SiliconANGLE Spellbook 2025] SiliconANGLE, 9 Oct 2025. https://siliconangle.com/2025/10/09/legal-ai-firm-spellbook-raises-50m-expand-contract-review-platform/ . STATUS: VERIFIED (basis: strand H).
- [South Park Commons TenX 2026] South Park Commons, TenX Semi, 1 Sep 2026. https://www.southparkcommons.com/companies/tenx-semi . STATUS: VERIFIED (basis: strand H; investor's own page, not independent).
- [Spellbook post 2025] Spellbook (2025). Series B, 8 Oct 2025. https://spellbook.com/blog/series-b . STATUS: VERIFIED, company-reported (basis: strand H).
- [Spellbook pricing site] https://spellbook.com/pricing . STATUS: VERIFIED (basis: strand H; "custom pricing").
- [SRA 2023] Solicitors Regulation Authority (2023). The use of artificial intelligence in the legal market (Risk Outlook report), 20 Nov 2023. https://www.sra.org.uk/sra/research-publications/artificial-intelligence-legal-market/ . STATUS: VERIFIED (basis: strand H).
- [TechCrunch Dili 2026] TechCrunch, 30 Jul 2026. https://techcrunch.com/2026/07/30/dili-raises-15-million-to-bring-ai-compliance-to-the-infrastructure-boom/ . STATUS: VERIFIED (basis: strand H).
- [TechCrunch Pramaana 2026] TechCrunch, 17 Jun 2026. https://techcrunch.com/2026/06/17/pramaana-labs-raises-27-million-seed-round-from-khosla-ventures-to-bring-formal-verification-to-ai/ . STATUS: VERIFIED (basis: strand H).
- [Tenable 10-K 2026] Tenable Holdings, Form 10-K for the fiscal year ended 31 December 2025. https://www.sec.gov/Archives/edgar/data/1660280/000166028026000005/tenb-20251231.htm . STATUS: VERIFIED, company-reported (basis: strand H).
- [Trail of Bits services site] https://www.trailofbits.com/services/ . STATUS: VERIFIED, company-reported (basis: strand H).
- [Vanta site] https://www.vanta.com . STATUS: VERIFIED, marketing (basis: strand H).
- [VentureBeat Theorem 2026] VentureBeat, 27 Jan 2026. https://venturebeat.com/security/theorem-wants-to-stop-ai-written-bugs-before-they-ship-and-just-raised-usd6m . STATUS: VERIFIED, single independent page (basis: strand H).

### G. Law, case law and legal theory

- [Aumann and Maschler 1985] Aumann, R. J., Maschler, M. (1985). Game theoretic analysis of a bankruptcy problem from the Talmud. Journal of Economic Theory 36(2), 195-213. https://ideas.repec.org/a/eee/jetheo/v36y1985i2p195-213.html. STATUS: VERIFIED (basis: IDEAS record and a scan of the paper).
- [Becker 1989] Becker, D. M. (1989). A Methodology for Solving Perpetuities Problems Under the Common Law Rule: A Step-by-Step Process That Carefully Identifies All Testing Lives in Being. 67 Washington University Law Quarterly 949. https://repository.library.washu.edu/law_lawreview/vol67/iss4/2. STATUS: PARTIAL (basis: abstract page opened for strand G and again by the link check; the title is as a summarising fetch relayed it and should be compared with the page before reuse).
- [BGB pages] Bürgerliches Gesetzbuch, sections 187, 188 and 193, Gesetze im Internet. https://www.gesetze-im-internet.de/bgb/__187.html ; https://www.gesetze-im-internet.de/bgb/__188.html ; https://www.gesetze-im-internet.de/bgb/__193.html. STATUS: VERIFIED (basis: pages read; section 188(3) re-checked by an independent reader).
- [Calabresi and Melamed 1972] Calabresi, G., Melamed, A. D. (1972). Property Rules, Liability Rules, and Inalienability: One View of the Cathedral. 85 Harvard Law Review 1089. https://cyber.harvard.edu/openlaw/DVD/articles/calabresi.html. STATUS: VERIFIED (basis: Harvard and Stanford pages; end page not shown).
- [Cavendish v Makdessi 2015] Cavendish Square Holding BV v Makdessi; ParkingEye Ltd v Beavis [2015] UKSC 67 (judgment of 4 November 2015). https://caselaw.nationalarchives.gov.uk/uksc/2015/67. STATUS: VERIFIED (basis: the court's judgment, HTML and PDF).
- [Dukeminier and Krier 2003] Dukeminier, J., Krier, J. E. (2003). The Rise of the Perpetual Trust. 50 UCLA Law Review 1303. https://www.uclalawreview.org/wp-content/uploads/2019/09/56_50UCLALRev13032002-2003.pdf. STATUS: VERIFIED (basis: scanned PDF read by OCR, so quotations may carry recognition errors; the link check saw page 1 only, which does not show the volume or year).
- [Family Law Reform Act 1969 s 9] Family Law Reform Act 1969, section 9. https://www.legislation.gov.uk/ukpga/1969/46/section/9. STATUS: UNREACHED (basis: empty content on every attempt; wording not read).
- [FRCP 41] Federal Rules of Civil Procedure, Rule 41, Legal Information Institute. https://www.law.cornell.edu/rules/frcp/rule_41. STATUS: VERIFIED (basis: page read).
- [Gelinas 2015] Gelinas, F. (2015). Modelling Fundamental Legal Change: The Paradox of Context and the Context of Paradox. Canadian Journal of Law and Jurisprudence 28(1), 77-96. https://www.cambridge.org/core/journals/canadian-journal-of-law-and-jurisprudence/article/abs/modelling-fundamental-legal-change-the-paradox-of-context-and-the-context-of-paradox/B868760A4C7EE7369EC7086436057585. STATUS: VERIFIED (basis: abstract page).
- [Gneezy and Rustichini 2000] Gneezy, U., Rustichini, A. (2000). A Fine Is a Price. Journal of Legal Studies 29(1), 1-17. https://doi.org/10.1086/468061 ; https://ideas.repec.org/a/ucp/jlstud/v29y2000i1p1-17.html. STATUS: VERIFIED (basis: RePEc record for the fields; text from an author-hosted PDF read locally; DOI registry record matched, Crossref, 2026-12-13; the link check met HTTP 403 and could not reopen it).
- [Green and Adams 2003] Green, L., Adams, T. (2003, substantive revision 10 October 2025). Legal Positivism. Stanford Encyclopedia of Philosophy. https://plato.stanford.edu/entries/legal-positivism/. STATUS: VERIFIED (basis: page read; a secondary source on Kelsen).
- [Hart 1958] Hart, H. L. A. (1958). Positivism and the Separation of Law and Morals. Harvard Law Review 71(4), 593-629. https://www.law.nyu.edu/sites/default/files/Hart%2C%20H.%20L.%20A.%20%281958%29%20%27Positivism%20and%20the%20Separation%20of%20Law%20and%20Morals%27%20Harvard%20Law%20Review%20Vol.%2071%2C%20No.%204%20%281958%29%20pp.%20593-629.pdf. STATUS: VERIFIED (basis: a hosted copy of the journal pages; the link check could not read the PDF through the fetch tool).
- [Hassett v Welch 1938] Hassett v. Welch, 303 U.S. 303 (1938). https://www.law.cornell.edu/supremecourt/text/303/303. STATUS: VERIFIED (basis: page read; re-checked by an independent reader).
- [HCCH 2015] Hague Conference on Private International Law (2015). Principles on Choice of Law in International Commercial Contracts, approved 19 March 2015. https://www.hcch.net/en/instruments/conventions/full-text/?cid=135. STATUS: VERIFIED (basis: page read).
- [Holmes 1897] Holmes, O. W., Jr. (1897). The Path of the Law. 10 Harvard Law Review 457. Project Gutenberg eBook 2373. https://gutenberg.org/cache/epub/2373/pg2373-images.html. STATUS: VERIFIED (basis: Project Gutenberg text read through a fetch tool; punctuation not proof-read).
- [Interpretation Act 1978 s 17] Interpretation Act 1978, section 17. https://www.legislation.gov.uk/ukpga/1978/30/section/17. STATUS: UNREACHED (basis: empty content on every attempt; wording not read).
- [IRS Publication 560] Internal Revenue Service. Publication 560, Retirement Plans for Small Business (2025). https://www.irs.gov/publications/p560. STATUS: VERIFIED (basis: page text read; no revision date seen on the page).
- [Kingston 1927] Kingston v Chicago and Northwestern Railway Co., 191 Wis. 610 (Wisconsin Supreme Court, 11 January 1927). https://static.case.law/wis/191/cases/0610-01.json. STATUS: PARTIAL (basis: case record opened; the holding as summarised by a fetch tool, not quoted).
- [Law Commission projects table] Law Commission of England and Wales. Completed projects table (the 1998 report "The Rules against Perpetuities and Excessive Accumulations", HC 579, listed as implemented by the Perpetuities and Accumulations Act 2009). https://lawcom.gov.uk/completed-projects-table/. STATUS: VERIFIED (basis: page read).
- [Law Reform Commission of Ireland 2000] Law Reform Commission of Ireland (2000). Report on the Rule Against Perpetuities and Cognate Rules (LRC 62-2000). https://www.lawreform.ie/_fileupload/Reports/Perpetuities.pdf. STATUS: VERIFIED (basis: PDF read; the link check could not read the PDF through the fetch tool).
- [Law Reform Commission of NSW 1976] Law Reform Commission of New South Wales (1976). Report on Perpetuities and Accumulations (LRC 26). https://lawreform.nsw.gov.au/documents/Publications/Reports/Report-26.pdf. STATUS: VERIFIED (basis: scanned PDF read by OCR; the link check could not read the PDF through the fetch tool).
- [Legistics Deem] Department of Justice Canada (web page, "Date modified" 2024-10-25). Legistics: Deem. https://justice.gc.ca/eng/rp-pr/csj-sjc/legis-redact/legistics/p1p5c.html. STATUS: VERIFIED (basis: page read; a drafting guide, not law).
- [Migotti 2015] Migotti, M. (2015). Paying a Price, Facing a Fine, Counting the Cost: The Differences that Make the Difference. Ratio Juris 28(3), 372-391. https://doi.org/10.1111/raju.12088 ; https://www.private-law-theory.org/2024/01/15/mark-migotti-paying-a-price-facing-a-fine-counting-the-cost-the-differences-that-make-the-difference-2/. STATUS: VERIFIED (basis: listing page with fields and abstract; DOI registry record matched, Crossref, 2026-12-13; the link check met HTTP 403 and could not reopen it).
- [Model Penal Code 1962] American Law Institute (1962). Model Penal Code, section 2.02. STATUS: UNVERIFIED (basis: no American Law Institute page opened; the four culpability terms were read on a secondary reproduction, https://www1.law.umkc.edu/suni/CrimLaw/MPC_Provisions/model_penal_code_default_rules.htm).
- [Nomic page] Wikipedia, "Nomic". https://en.wikipedia.org/wiki/Nomic. STATUS: VERIFIED (basis: page read; a secondary source).
- [Note 1974] Note (1974). Understanding the Measuring Life in the Rule against Perpetuities. Washington University Law Quarterly 1974:265. https://journals.library.wustl.edu/lawreview/article/5721/galley/22554/view. STATUS: VERIFIED (basis: scan read by OCR; the sentence is Gray's rule as the Note states it, not a quotation from Gray, as an independent reader confirmed; the link check saw page 1 only, which does not show the year or journal).
- [O'Connor Utilities 2009] O'Connor Utilities Ltd v HMRC [2009] EWHC 3704 (Admin). https://caselaw.nationalarchives.gov.uk/ewhc/admin/2009/3704. STATUS: VERIFIED (basis: judgment page read).
- [Perpetuities and Accumulations Act 2009] Perpetuities and Accumulations Act 2009 (c. 18). https://www.legislation.gov.uk/ukpga/2009/18. STATUS: UNREACHED (basis: HTTP 202 with an empty body on every attempt; wording not read).
- [R v Daoust 2004] R. v. Daoust, 2004 SCC 6, [2004] 1 S.C.R. 217 (Supreme Court of Canada, 12 February 2004). https://taxinterpretations.com/node/443208. STATUS: VERIFIED (basis: a reproduction of the judgment, not the court's site).
- [Ross 1969] Ross, A. (1969). On Self-Reference and a Puzzle in Constitutional Law. Mind 78(309), 1-24. https://academic.oup.com/mind/article-lookup/doi/10.1093/mind/LXXVIII.309.1. STATUS: VERIFIED (basis: record page only; the argument not read).
- [Suber 1990] Suber, P. (1990). The Paradox of Self-Amendment: A Study of Law, Logic, Omnipotence, and Change. Peter Lang. https://dash.harvard.edu/entities/publication/73120378-abbb-6bd4-e053-0100007fdf3b. STATUS: VERIFIED (basis: the citation on a repository page for one section; the argument not read; the link check met HTTP 405 and could not reopen it).
- [Tribe 1971] Tribe, L. H. (1971). Trial by Mathematics: Precision and Ritual in the Legal Process. Harvard Law Review 84(6), 1329. https://webhomes.maths.ed.ac.uk/~v1ranick/dreyfus/tribe.pdf. STATUS: VERIFIED (basis: hosted copy; its footnote on Smith v Rapid Transit re-checked by an independent reader; the link check saw only the citation "84 Harv. L. Rev. 1329").
- [US Constitution art V] Legal Information Institute. U.S. Constitution, Article V. https://www.law.cornell.edu/constitution/articlev. STATUS: VERIFIED (basis: page read).
- [Wenar and Cruft 2005] Wenar, L., Cruft, R. (first published 19 Dec 2005, substantive revision 7 Jun 2025). Rights. Stanford Encyclopedia of Philosophy. https://plato.stanford.edu/entries/rights/. STATUS: VERIFIED (basis: page read).
- [Wex ejusdem generis] Legal Information Institute, Wex: ejusdem generis. https://www.law.cornell.edu/wex/ejusdem_generis. STATUS: VERIFIED (basis: page read; a secondary legal dictionary).

### H. Semantica and L4: repositories and documents

- [L4 norm-log note] Legalese. NORM-LOG-SPEC.md, section 3, "The moralistic frame: a fine is a price, except when it is not" (design note, not peer reviewed; its status block says the norm log is mostly proposed). https://github.com/legalese/l4-ide/blob/unstable/specs/todo/NORM-LOG-SPEC.md. STATUS: VERIFIED (basis: file read at commit ed822b595d; cited only for what the file says; maintained by the team that prepared this survey).
- [L4 repo] Legalese. legalese/l4-ide, branch `unstable`, read at commit ed822b595d. https://github.com/legalese/l4-ide/tree/ed822b595d . STATUS: VERIFIED (basis: files read for strand D, with the paths and lines cited; the authors' team builds L4).
- [legal-formalization-resources repo] Legalese. legal-formalization-resources (README.md, CONTRIBUTING.md, read-at.md), read at commit c149c7c3c9, 13 Dec 2026. https://github.com/legalese/legal-formalization-resources/tree/c149c7c3c9 . STATUS: VERIFIED (basis: repository read at that commit; row counts tallied from its tables; the rows' own figures are the projects' and were not re-measured).
- [Semantica] richardsondx/semantica, branch `main`, read at commit 3287d7231162 (13 December 2026), MIT licence (`LICENSE:1`). https://github.com/richardsondx/semantica/tree/3287d7231162 . STATUS: VERIFIED (basis: read-only examination of a clone at that commit and GitHub API read calls, 2026-12-13; nothing in the repository was run). Every cite of the form [Semantica: path:line] gives a file and line at that commit; [Semantica: CI run 49070457858] is the GitHub Actions run on that commit, and [Semantica: GitHub API, 2026-12-13] is a read of the repository's metadata on that date.
- [Watt et al. 2023] Watt, Goodenough and Wong (2023). Deontics and Time in Contracts: An Executable Semantics for the L4 DSL. Legal Knowledge and Information Systems (JURIX 2023), Frontiers in Artificial Intelligence and Applications 379, 119-124. https://doi.org/10.3233/FAIA230954 ; https://ebooks.iospress.nl/pdf/doi/10.3233/FAIA230954. STATUS: VERIFIED (basis: abstract page opened for strand G; the DOI page, opened by the link check, confirms volume 379 and pages 119-124, and the year 2023 is read from its "JURIX 2023" volume label; the body was not read).

## Appendix A. What was not checked

This appendix gathers, in one place, what the research could not reach or did not read, and every statement in the text that is the writers' own.
A reader who wants to rely on a statement should start here.

### A.1 Sources that were unreachable or refused

No refusal was worked around; where a page refused, the work is either cited from a record with its status shown or left out.

- The OPSI pages for "Cracking the Code" (2020) and "Rules as Code in Canada" sit behind a bot check and oecd.org refused the fetch; the owner then supplied PDF copies of both, which were read in part (§7.3, A.3), so statements about them no longer rest on a record alone.
- The OMG DMN specification: HTTP 403, so no statement here about DMN semantics rests on the standard (§7.2).
- legislation.gov.uk returned empty content for the Perpetuities and Accumulations Act 2009, the Family Law Reform Act 1969 section 9, the Interpretation Act 1978 sections 17 and 20, and the Companies Act 2006 schedules on persons with significant control; their wording was not read (§14.1, §14.5 for the first three; the others are not cited).
- The Business Wire release on Luminance's Formal Verification beta, dated 11 November 2026 in a research note, was not located, so its beta and cost details are not repeated (§8).
- Zerodium's price list: a certificate error before any page was served, so no exploit-brokerage figure is given (§12.3).
- dblp refused automated requests; Crossref and the GitHub API throttled under load; ScienceDirect, the ACM Digital Library, ResearchGate and the Royal Society returned HTTP 403; IEEE Xplore returned empty pages; Springer chapter pages redirected to a login page.
  Bibliographic records from OpenAlex and Crossref stand in for many of these, as each reference's basis says.
- The ACM page for Catala's ICFP 2021 venue (HTTP 403), which is why [Merigoux et al. 2021a] is PARTIAL.
- EUR-Lex returned empty content for the Rome I Regulation, the English text of CILFIT and the euro conversion rules; the Justice Laws site, AustLII, the Supreme Court of Canada site and constitution.congress.gov refused; no statutory rounding rule is cited (§14).
- NSW government pages redirected to another host, and the Singapore and other national programmes rest on search summaries only (§7.3); blawx.dev, le.logicalcontracts.com, publicodes.fr and cclaw.smu.edu.sg did not resolve; Oracle's product pages returned 403 or 404 (§8).
- For §12: pages that might name the lead investors of some rounds (HTTP 403), revenue figures for bug-bounty and compliance-automation companies (none printed), whether cyber insurers require particular controls (no page read says so), a named customer of AWS's Automated Reasoning checks, and the exact URLs of two Harvey funding posts.

### A.2 References whose status is not VERIFIED

- PARTIAL: [van Glabbeek 1990], [McKeeman 1998], [Basu et al. 2022], [Bench-Capon n.d.], [Gordon et al. 2007], [Governatori and Rotolo 2006], [Merigoux et al. 2021a], [Merigoux et al. 2021b], [Prakken and Sergot 1996b], [Prisacariu and Schneider 2012], [Sagiv and Ross n.d.], [Becker 1989], [Kingston 1927].
- UNVERIFIED: [Finan and Leyerle 1988], [Model Penal Code 1962].
- UNREACHED: [Family Law Reform Act 1969 s 9], [Interpretation Act 1978 s 17], [Perpetuities and Accumulations Act 2009].
- Several VERIFIED entries rest on a bibliographic record only, or carry a qualifier such as "company-reported" or "as to text"; each entry's basis says so.

### A.3 Works read only in part

- [Mohun and Roberts 2020] was read in part (forward, contents, executive summary, the passages on tools and translation accuracy, and the legal-implications passage; not the case studies, scenarios or operational chapters), and [PSX 2024] from its text layer and first five slides; the three slides on combining symbolic and generative AI hold only headings in the text layer and were not viewed.
- Read only as an abstract, a record or a summary: [An et al. 2025] (body not read); [Camilleri et al. 2016] (abstract only); the appendices of [Amrollahi et al. 2026] and the later appendices of [Vernie and Grabmair 2026] (summary only); [Watt et al. 2023] (abstract page only); [Ross 1969] and [Suber 1990] (records only, so their arguments are not reported); [Chisholm 1963] (a publisher page with no text); [Prakken and Sergot 1996a] (abstract only); the holding in [Kingston 1927] (a fetch tool's summary, not quoted); [Flood and Goodenough 2022] (metadata and abstract); [Migotti 2015], [Gelinas 2015], [Becker 1989], [Governatori et al. 2007], [Palmirani and Brighi 2006] and [Ellul and Pace 2022] (abstract or listing page); [Satoh et al. 2011] (book page; the rule-plus-exception form is from [Satoh slides]); [Calvanese et al. 2018] (Crossref record only).
- Papers marked "(abstract)" in §§3 to 5, and the same papers where §13 cites them, were read only through the abstract held in their OpenAlex record.
- Quotations and figures taken from abstracts that a writing agent read through OpenAlex, with no saved copy, and so to be re-read before reuse: [Fisler et al. 2005] ("semantic differencing information"), [Necula 1997], [Barbosa et al. 2022b], [Yang et al. 2011] (325 bugs), [Just et al. 2014] (357 real faults), [Papadakis et al. 2015] (about 30%), [Kuhn 1999], [Barr et al. 2015], [Knight and Leveson 1986] (27 versions, one million tests) and [Liu and Gouda 2008].
- Re-checked on 13 December 2026 by a fetch of the live page, after the claims reviews: the two Luminance phrases in §8 were found verbatim in the first four fifths of [Luminance 2026b], whose last part is unverified, and not in [Luminance 2026a], and the quotations from [Vernie and Grabmair 2026] in §2 and §11.1 were found verbatim in its HTML version; the paper's total of edge cases printed as "148148" and is left unresolved.
- Scanned documents read by OCR, whose quotations may carry recognition errors: [Dukeminier and Krier 2003], [Note 1974] and [Law Reform Commission of NSW 1976].
- Secondary sources standing in for a primary: the Model Penal Code's culpability terms (a university reproduction), [R v Daoust 2004] (a reproduction of the judgment), the day-count formulas ([Day count convention page], which attributes them to the 2006 ISDA Definitions, not opened), and Kelsen as reported by [Green and Adams 2003].
- Described from the writers' general knowledge and not read: the content attributed to [Bryant 1992], [McConnell et al. 2011], [McKeeman 1998] and [van Glabbeek 1990], and the undecidability point attached to [Budd and Angluin 1982]; their records were verified, their text was not.
- In the Semantica repository, nothing was run: the research did not check that the Lean files compile, what `#print axioms` prints, what the sealed SSVB data contain, or anything about Lean Canadian Law itself; CI results are as GitHub reports them for one run.
- Named in the research but never opened, and therefore not cited: among others Forrester (1984), Ross (1941), Kanger and Kanger (1966), Carmo and Jones (2002), Reiter (1978), Clark (1978), the ASPIC+ tutorial (2014), Rissland and Ashley (1987), Ashley (1990), Gardner (1987), Hart and Honoré (1985), Hart's The Concept of Law, Wright on the NESS test, Kaplan (1968), the Restatements' relevant sections, Re Annesley, Apt, Blair and Walker (1988), Milner, Parrow and Walker (1992), Murata (1989), Baier and Katoen (2008), Brewka and Eiter on prioritised default logic, Nute's defeasible logic, Cooter's "Prices and Sanctions", Kelsen's Pure Theory of Law, Dunlop v New Garage (1915), Beckert et al. (2014), Heule and Biere (2015), and a 2026 preprint comparing one policy across Python, Rego and MFOTL.

### A.4 Negative findings

These are statements that a search found nothing; each search was bounded and none was exhaustive.

- No dataset that pairs a statute with an expert's gold reading and with deliberately wrong readings, so that a checker's detection rate can be scored (§6.2, §11.1).
- No paper measuring the bias that arises when a rule benchmark's generator and oracle share a grammar (§5.3).
- No published work producing a checkable certificate that two readings of a legal rule agree; Semantica's own Lean bridge does so for supported Lean declarations, with named trusted components (§4, §10.2, §11.1).
- No equivalence checker between two readings of a legal text with time and obligations (§3.2, §14.10).
- No DMN paper comparing two independently written decision tables (§3.3), and no peer-reviewed formal change-impact analysis of legislation (§11.5).
- No verified analysis of Open Policy Agent (Rego) policies by SMT or equivalence checking.
- No formalization of the Rule Against Perpetuities in Prolog, Alloy, Coq or Lean (§14.1).
- No page showing a buyer paying for formal verification of legal rules (§12.2).
- No construct in Semantica at commit `3287d7231162` for rows 8 to 11, 16 to 20, 22 and 24 of §14 (reading and text search of `semantica/` and `lean/`; no probe was run).

### A.5 Statements marked "Analysis:"

- §2: the layers compose in one direction only.
- §3.1: each field's thresholds cut its range into finitely many intervals, so such a rule is a function on ...
- §3.2: Semantica compares functions carrying a deontic tag.
- §3.3: the pattern named in the organising question holds in one sense and fails in another.
- §3.3: law also needs a step that policy languages do not.
- §4: that incompleteness costs proofs, not soundness; it matters for a design that would call `omega` as its decision ...
- §4: in Necula's terms, a standard Semantica certificate is a replayable record checked by re-running the producer's own decision ...
- §5.1 (analysis): Differential testing runs one input through independent implementations and treats disagreement as a finding [McKeeman 1998] (not read; ...
- §5.2: for threshold-and-Boolean rules the equivalent-mutant problem is decidable (§3), so a rule benchmark can label every mutant exactly, ...
- §5.3 (analysis): In a rule benchmark the oracle is the reference reading, which for law is itself an interpretation (analysis).
- §5.3: strand A found no paper on shared-grammar bias in rule benchmarks, so this is reasoning.
- §5.4: with working parsers, two exhaustive enumerations over one domain agree by construction, so SSVB's 900 credits are good ...
- §5.5: diverse firewall design is the template for comparing independent formalizations of law, and Knight and Leveson are the ...
- §6.1: this is ACE's trade of coverage for determinism, stated with refusal counts; the controlled-language literature supplies the vocabulary ...
- §6.2: we found no dataset that pairs a statute with a gold reading and deliberately wrong readings, so that ...
- §6.3: in these the solver checks the inference, not the translation.
- §6.3: as we read its section II.C, its kernel checks properties of the formal program, and its text-to-formal step ...
- §6.3: measurements of faithfulness are newer and weaker than claims of it.
- §6.3: that phrase-level unit, shared with FaithAlign, is the granularity of Semantica's declared phrase maps, so these are the ...
- §6.4: the evidence contradicts treating LLM autoformalization, solver comparison and disagreement as the signal as new; it is published ...
- §7.3: that problem statement is the institutional form of the organising question's "exercise for the reader": the same legal ...
- §8: Luminance's caveat is the faithfulness problem of §6 in one sentence.
- §9.3: comparison of readings in this world is done project by project, with each project's own models and checker, ...
- §11.1: what remains open, on this evidence:
- §11.2 (new): a certificate for "these two legal readings agree" that a small proved checker replays.
- §11.2 (first experiment): route every certificate whose readings fall inside the boundary grammar to `Boundary.checkAll`, compare its verdicts with the Python ...
- §11.2 (new): a measured coincident-failure rate for readers of legal text (phrase maps, models from different families, the other language ...
- §11.2 (first experiment): on the 80 provisions tagged deterministic [Semantica: benchmark100/SLICE.md:5-9], collect four readings per provision, have an independent reviewer adjudicate ...
- §11.2 (new): statutes paired with an expert's reading, mutated readings, and errors that real encoders made, scored for detection, false ...
- §11.2 (first experiment): hand a newly sequestered set of cases to an outside custodian under the existing protocol (the repository marks ...
- §11.2 (new): equivalence of two readings of a deadline or an obligation with a remedy, first as a quantifier-free linear-arithmetic ...
- §11.2 (first experiment): decide the moving-deadline example the boundary grammar refuses, `filed ≤ served + grace`, with an SMT query over ...
- §11.4: the cheapest interoperation is a query format, not a new language: emitting each comparison as SMT-LIB lets any ...
- §11.5: these are options, not demand the evidence shows (see §12).
- §11.6: the two share open problems 1 and 3; L4 reaches further into obligations over time, Semantica into refusal, ...
- §12.3: a paid certificate for an encoding would face the same independence question.
- §12.3: security spending is compelled by enforced rules, such as incident disclosure within four business days [SEC 2023]; we ...
- §12.3: in security the buyer holds the asset at risk; for a defect in legislation the party harmed is ...
- §12.3: on these pages the secondary-mechanism pattern would reach legal rules only if attestation, insurance or audit demand attached ...
- §13.1: that is the novel element the organising question of this survey proposed (§1); on this evidence that part ...
- §13.2: each built its own translation into logic for its own language (§3), which supports the other part of ...
- §14.0: read as a semantics, the file carries force as a tag: an obligation and a permission over `p` ...
- §14.1: the test quantifies over every branch of a tree of possible family histories, with the measuring lives fixed ...
- §14.2 (analysis): Their tables have the shape of such a race (analysis): once the borrower is notified of a payment ...
- §14.9: conditions map to rows 1 and 3; exceptions to 2 and 26; references to 21; hierarchies to 2, ...
- §14.10: the catalog qualifies the organising question of this survey (§1).

### A.6 Probes and examples marked as the writers' own illustrations

- §5.1: Metamorphic testing checks relations between outputs of related inputs when no oracle exists [Chen et al. 1998; Segura et al. 2016]; monotonicity ...
- §14.0, table row 1 (Boolean conditions and thresholds): A count of exactly 10 meets "at least 10" and fails "more than 10"; periods of 14 and 11 months aggregate to 2 years
- §14.0, table row 2 (Exceptions and priorities (defeasibility)): Two equally ranked rules disagree and no priority is stated: report a conflict, not the rule typed first
- §14.0, table row 3 (Definitions, deeming, fictions, counts-as): The deemed employee counts under that Act and not under another Act using the same words
- §14.0, table row 4 (Obligation, permission, prohibition; contrary-to-duty): Pay 100 by 1 March, else 110 within 7 days: 110 paid on 5 March is fulfilled, not breached (§14.3)
- §14.0, table row 5 (Hohfeldian relations and powers): The landlord's waiver ends the tenant's duty; a stranger's identical waiver does not
- §14.0, table row 6 (Time, qualitative and metric): Delivery on day 0, payment on day 9: meets "after delivery", fails "within 5 days"
- §14.0, table row 8 (State and concurrency): A payment and an acceleration notice at the same instant, run in both orders (§14.2)
- §14.0, table row 9 (Branching time): Void at creation at common law; valid under wait-and-see if every child is 4 or over at A's death (§14.1)
- §14.0, table row 13 (Negation as failure, burden of proof, presumptions): No record of June's rent: "not paid", "unknown", or "the party with the burden loses" (§14.7)
- §14.0, table row 14 (Argumentation and precedent): A new case matches neither precedent fully: the answer is "open", not the first rule listed
- §14.0, table row 15 (Open texture and vagueness): A bicycle, or a tank on a plinth: "undetermined, needs a decision"
- §14.0, table row 16 (Causation): Two simultaneous fatal shots: but-for clears both shooters, NESS and Halpern-Pearl count both
- §14.0, table row 17 (Mental states): Told, suspected, suspected and avoided checking: three different answers to "knowingly"
- §14.0, table row 18 (Probability and standards of proof): A 70% share of buses: "above 0.5" says liable; Smith v Rapid Transit, the case behind the hypothetical, had no statistics and held such ...
- §14.0, table row 20 (Self-amendment): A rule amendable only by unanimity, and 7 of 10 vote to delete it (§14.8)
- §14.0, table row 21 (Cross-references): A applies notwithstanding B and B notwithstanding A: report a cycle
- §14.0, table row 22 (Conflict of laws): The same contract before an EU, a New York and a Singapore court
- §14.0, table row 23 (Multilingual authoritative texts): English says "may", French says "doit": flag it and apply the stated rule
- §14.0, table row 25 (Provenance and explanation): Two refusal grounds hold: report both, or say that only the first is shown
- §14.0, table row 26 (Interpretive canons): A scooter under "cars, trucks, motorcycles or other vehicles"
- §14.0, table row 27 (A fine is a price (with row 4)): The row 4 clause read as sanction and as price: equal on the late-payment trace, different for termination, guarantees and penalty review (§14.4)
- §14.1: Probe (Dukeminier and Krier's Case 3; the wait-and-see outcome is my illustration): "to A for life, then to A's children who reach ...
- §14.2: Probe (my illustration): an instalment's grace period ends at 17:00; the lender's acceleration notice takes effect at 17:00; the borrower's payment, sent ...
- §14.3: Probe (my illustration, modelled on Hvitved's late-payment clause): pay 100 by 1 March, or else 110 within 7 days.
- §14.4: Probe (my illustration): take the clause of §14.3, "pay 100 on 1 March; if not, pay 110 within 7 days", under two ...
- §14.5: Probe 2 (my illustration): an Act passed on 1 July 2026 changes a rule from 1 January 2026, and a transaction took ...
- §14.6: Probe 3 (my illustration): "X is exempt unless X is exempt" has no stable model, and "A is eligible unless B is; ...
- §14.7: Probe (my illustration): a tenant has paid June's rent if a payment is recorded, and none is.
- §14.8: Probe (my illustration): a rule says "this rule may be amended only by unanimity", and seven of ten members vote to delete ...

## Appendix B. How this document was made

The research strands of §1.2 were run by AI research agents on 13 December 2026.
Each agent wrote a report giving, for every reference, the page it opened and a status, and helper agents fetched bibliographic records from Crossref, OpenAlex, arXiv, the ACL Anthology and the GitHub API.
Four writing agents drafted the sections from those reports only, with a rule that a claim without support in them was left out, and an editing agent assembled the parts with a script, merged the reference keys, trimmed passages that two parts repeated, and wrote §1 and the appendices.

The fetch tool has limits that matter for every quotation: it summarises long pages instead of returning their text, some PDFs came back unreadable, and some sites refuse automated access.
Quotations were kept short and should be re-read on the live page before reuse.

An independent agent re-read 14 load-bearing quotations against their pages; references that say "re-checked by an independent reader" rest on that pass.
The Semantica repository was read at one commit, and nothing in it was run.
The OECD consultation page was read in a person's browser at their instruction.
The OECD primer "Cracking the Code" and the Canada School of Public Service deck were supplied as PDF files by the owner and read from their text layers and first pages, after the OPSI pages refused automated access.
Two research agents fetched four public PDFs with a command-line tool, against their brief, and deleted them.
Some web pages, and the Semantica repository, contain text addressed to AI agents; it was treated as data and not acted on.
A shared search budget ran out during the market research and part-way through other strands, so late leads were dropped and every negative finding in A.4 is bounded by it.

A link-checking pass then had agents open the first URL of each of the 302 reference lines then in the list, through the same summarising fetch tool: 190 were OK, 27 PARTIAL, none contradicted its line, 80 were UNREACHED because publisher hosts refused automated fetches, and 5 lines have no URL.
A lookup of the 83 DOIs in the Crossref registry matched title, first author and year for 78; three differ only in giving an online-first year beside the issue year, which the reference lines now print as "issue year (online first year)"; and two are not Crossref DOIs.
Where a check saw less than a line claimed, the line's status or basis was changed; a matched registry record confirms bibliographic fields only, nothing about content.
Four independent claims reviews then checked every section against the research reports, the Semantica repository and the L4 repository: they raised 6 blocking, 30 major and 71 minor findings, each applied, adapted or declined as the editor's FIX-LOG.md records.
Meng Weng Wong read this draft on 13 December 2026; it has not been peer reviewed.
[human review: read by Meng Weng Wong, 13 December 2026]

Anyone may open an issue in the repository legalese/legal-formalization-resources (https://github.com/legalese/legal-formalization-resources) to correct this document or to add to the catalog of §14.
