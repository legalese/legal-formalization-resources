# Legal formalization resources

<p><a href="https://x.com/hillelogram/status/2130727767297884278"><img src="images/hillelogram-lean-us-law.png" width="600" alt="Post by Hillel (@hillelogram): I do not think that 100 files with computable definitions and 60,000 files with uncomputable definitions counts as having &quot;formalised US federal law&quot;. It quotes a post by Lexifina of 7 December that begins: We formalised US federal law in Lean."></a></p>

Source: [Hillel (@hillelogram) on X](https://x.com/hillelogram/status/2130727767297884278).
Posted on 9 December 2026 (date worked out from the post's id).
lean-us-law added the decision models in its [`Logic/`](https://github.com/lexifina/lean-us-law/tree/main/Logic) directory on 10 December, after this post.

Who is putting law into formal form, what they use, and where to get the text.

**Want to encode your country's law?** [Here is how to do it, in Lean and in L4](CONTRIBUTING.md#encoding-a-body-of-law).

**Adding your own work:** see [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request.

Checked on 9 December 2026.
Descriptions come from each project's own pages and, where we have read them, its files.
The **Level** column is our own reading of the files; the commits read for [Other formalizations](#other-formalizations) are in [read-at.md](read-at.md). For the first section we read: lean-us-law `07d1dc154`, lean-tax-models `29d07f17`, global-law `f2c98dd20ed`, lean-canadian-law `a6b550d`, lean-qc-law `5ae47a69`, lean-montreal-law `286f199`, austrian-law-lean `18916d8`, commons `c70407275`.
Levels for lean-us-law, lean-canadian-law and lean-montreal-law were re-read, and austrian-law-lean first read, on 10 December 2026.
Of the work listed under other people's names, we have built only parts of lean-us-law; its `Logic/` directory builds without errors at `07d1dc154`.
Many of the Lean repositories are only days old, so expect change.
A listing is not an endorsement.
Legalese maintains this list and appears in it.

- [Formalizations we have looked through](#formalizations-we-have-looked-through)
- [Other formalizations](#other-formalizations)
- [Formalizers](#formalizers)
- [Corpora of legislation, regulation and other legal text](#corpora-of-legislation-regulation-and-other-legal-text)
- [Citation graphs](#citation-graphs)
- [Responsible disclosure for legal bug hunts](#responsible-disclosure-for-legal-bug-hunts)
- [Coming soon](#coming-soon)

## Formalizations we have looked through

Levels: **structure** (sections, numbering, cross-references), **decisions** (rules that compute an answer or amount), **obligations** (duties, deadlines and breach over time).

### Lexifina

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [lean-us-law](https://github.com/lexifina/lean-us-law) | US federal and state law | Lean | Structure; rules held as labelled text; small decision models with proofs for 1,143 logic faults it reports in federal law | CC0 |
| [lean-tax-models](https://github.com/lexifina/lean-tax-models) | Tax systems of 202 countries and territories | Lean | Decisions | CC0 |
| [lean-brazil-law](https://github.com/lexifina/lean-brazil-law) | Brazil's Constitution and federal statutes in force. Reports 10,185 faults, mostly outdated text: it says Lean proves 1,775 and a second reading confirmed 8,021. We saw no checker named. We have not checked them | Lean | Structure; rules held as labelled text | CC0 |
| [lean-romania-law](https://github.com/lexifina/lean-romania-law) | Romania's Constitution, laws and ordinances in force. Reports 7,144 faults, mostly outdated wording: it says Lean proves 1,394, second readings confirmed 5,439, and 23 logic faults were also hand-checked; we saw no checker named. We have not checked them | Lean | Structure; rules held as labelled text | CC0 |
| [tax-code-search](https://github.com/lexifina/tax-code-search) | Drafting faults in tax laws of 449 jurisdictions. Lists 18,644 issues: it marks 8,650 confirmed by a second review with quotes matched, 7,527 second-checked only, 2,217 withdrawn. Reviewers are identified only by code. We have not checked them | Findings | Not an encoding: findings | CC0 |
| [tax-calculator-search](https://github.com/lexifina/tax-calculator-search) | Official tax calculators compared with Lexifina's Lean tax models. Reports 345 calculator mistakes in 84 countries, 296 confirmed by a second reviewer; it says reviewers were automated. We have not checked them | Findings | Not an encoding: findings | CC0 |
| [tax-calculator-benchmarks](https://github.com/lexifina/tax-calculator-benchmarks) | Test data for tax calculators, from Lexifina's Lean tax models: generators and results for 5.15 million US, UK and French household comparisons and 121.5 million property checks across 191 tax systems, plus worked US test cases | Data | Not an encoding: test data | CC0 |
| [global-law](https://github.com/lexifina/global-law) | Many countries' law as git histories, with earlier Lean proofs and tax models | Text, Lean | Structure, decisions | Repository CC0; law text under each source's terms |

### Canada

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [richardsondx/lean-canadian-law](https://github.com/richardsondx/lean-canadian-law) ([site](https://law.nshipyard.com), [announcement](https://x.com/RichardsonDx/status/2130785268227858897), [previews of uses, such as a bill linter](https://x.com/RichardsonDx/status/2131181959510425915)) | Federal Acts and regulations in English and French, and the Constitution Acts | Lean | Structure; a 63-rule pilot held as labelled text; benefit formulas that compute amounts, with worked cases proved, for example the Canada Workers Benefit | Code MIT |

### Quebec

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [andrewkoumoudjian/lean-qc-law](https://github.com/andrewkoumoudjian/lean-qc-law) | Quebec statutes and regulations, French with the English compared | Lean, Catala | Structure; a small executable pilot and a Catala tax model | None stated |

### Montreal

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [hristovassilev/lean-montreal-law](https://github.com/hristovassilev/lean-montreal-law) | Montreal's catalogue of 29,962 by-laws, orders and resolutions; its housing by-law, its traffic by-law and its Charter in both languages, article by article | Lean | Structure; small decision models with proofs for nine subjects, among them traffic fines, tree permits, idling, heating, water use and council votes | Code MIT; source texts under their publishers' terms |

### Austria

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [haraldschilly/austrian-law-lean](https://github.com/haraldschilly/austrian-law-lean) | Selected provisions of over 500 Austrian federal and state laws and regulations, in German. It lists 177 findings about the law, not all of them faults, and has a register that sorts 11 findings by type of problem, six of them ambiguities. Its paper says language models write its reviews, and we saw no count of findings checked by a person; we have not checked them | Lean | Decisions, with theorems about them, for example income tax, shares of an estate and whether a deadline was met | Code Apache-2.0; quoted law text CC BY 4.0 |

### Singapore

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [legalese/commons](https://github.com/legalese/commons) | Encodings of existing legal text, many of them Singapore Acts; drafts | L4 | Decisions, with some obligations | Apache-2.0; source texts under their own terms |
| Singapore's Acts, 2020 Revised Edition (Legalese) | 512 Acts, as consolidated at 31 December 2021 | Lean | Structure | Not yet published |

## Other formalizations

Found by search or sent in by their authors.
On 10 December 2026 we read each of these that we could reach, by search and sample, to give it a Level.
We read lean-mexican-law and lean-turkish-law the same way on 11 December 2026, lean-colombian-law, finnishlawlean, swiss-law-audit, swisslaw-lean, lean-tr-law, lean-echr and portugalean on 12 December 2026, and lean-ch-law and lean-tr-law again on 12 December 2026.
We built none of them and checked none of the faults any of them reports.
The commit read for each is in [read-at.md](read-at.md).

### Lean: United States

| Project | What it covers | Level | Terms |
|---|---|---|---|
| [us-tax-lean](https://github.com/nlaanait/us-tax-lean) | Federal tax on moving property into a corporation you control (Internal Revenue Code §351 and related rules, 2025). Also carries individual income tax, estate, trust and other models taken from lexifina/global-law | Decisions, with theorems about them, for example gain recognised when forming a corporation | CC0 |
| [CraneQ engine](https://github.com/craneq-io/engine) | A pilot of US federal tax rules for 2024: marital status (26 USC §7703(a)), the standard deduction, property basis, gain or loss on a sale, and one Form 8949 column. The project records independent tax review as pending | Decisions; a few small rules with worked examples | None stated |
| [retirement-tax-proofs](https://github.com/peyton-thalman/retirement-tax-proofs) | 2026 US federal tax on retirees, including Social Security taxation, the senior deduction and Medicare surcharges. Reports income ranges where tax on one more retirement-account dollar reaches 55.944 cents (its README's figure; we have not checked it) | Decisions, with theorems about them, for example marginal tax rates on retirees | Apache-2.0 |
| [lean-us-ca-tax](https://github.com/Trinkle23897/lean-us-ca-tax) | US federal and California tax law, mainly for 2025, documented in Chinese. Records apparent conflicts among statutes and tax instructions, with no total; says no outside human has approved its reading of any provision. We have not checked them | Decisions, such as income tax, with theorems about them; also statute text by section | CC0 |
| [food-law-lean](https://github.com/bryanquocle/food-law-lean) | Part of US food-processing rules (21 CFR 113, 114, 117): which apply to a product and facility, with exemptions. Reports two problems in the definitions, such as some tomato products being neither acid nor low-acid; we have not checked them | Decisions, with theorems about them, for example which rules apply to a food | MIT |
| [Legalean](https://github.com/mehdievaltimes/legalean) | 24 excerpts on immigration from US federal law, the Constitution and five states. Reports 13 federal–state conflicts, verified in Lean by its account, all involving state provisions it says courts had already blocked. We have not checked them | Decisions, very small: provisions reduced to allowed, prohibited or required, checked for conflicts | MIT |
| [law-dsl](https://github.com/Coeternal-LLC/law-dsl) | A June 2026 Delaware draft bill on AI companies: all 70 proposed sections, some only in part. Flags defects such as an undefined term; we saw no outside review, and have not checked them | Decisions, including which duties arise, some with deadlines; we saw none followed to breach | None stated |
| [texas-law-lean](https://github.com/neopunisher/texas-law-lean) | The Texas Constitution and the codes the state publishes, as fetched on 10 December 2026, plus the Harris County Code and Houston's City Charter and Code of Ordinances. Kernel-checks 125,739 tagged cross-references in the state codes and reports 19 that name nothing; by its own reading, five are stale citations, one is a mis-tagged link, one is a source note and eleven are limits of the tagging. Its rules blocks were written and checked by AI agents, not a lawyer, and report gaps and conflicts, such as two grades for one theft under Penal Code § 31.03(e) | Structure; rules held as labelled text (Harris County); decisions, with theorems about them, for example theft grades and fee and penalty amounts | MIT |

### Lean: Canada and Latin America

| Project | What it covers | Level | Terms |
|---|---|---|---|
| [lean-on-law](https://github.com/jaxson/lean-on-law) ([report](https://claude.ai/artifact/4r8QxNoZKu71s5VTpVHqUx), [announcement](https://x.com/jaxson/status/2130662134329536571)) | A citation check of 857 Ontario statutes and 2,227 regulations. Reports 386 citations of provisions that are repealed, missing or cited at the wrong level; it says AI reviewed them but no person has. We have not checked them | Structure; sections and citations as Lean data, with citation checks; no rules modelled | Code MIT; law text under Crown copyright |
| [richardsondx/lean-ontario-law](https://github.com/richardsondx/lean-ontario-law) | Ontario's statutes and regulations in English and French: sections, definitions and cross-references. Lists 8,756 internal references it could not match to a section; its own sampling suggests only about 175 are real faults. We have not checked them | Structure; Lean theorems list each law's unresolved cross-references; no legal rules encoded | Code MIT |
| [lean-halifax-law](https://github.com/meetr1912/lean-halifax-law) | Halifax's by-laws and Charter: a catalogue of 334 by-law and order entries, section and cross-reference checks, and rules from selected provisions on noise hours, council voting, heating, animals and winter parking. Also summaries of traffic and transit data | Structure; small decision models with theorems, such as noise hours, council votes and winter parking | MIT |
| [lean-mexican-law](https://github.com/CoyStan/lean-mexican-law) ([announcement](https://x.com/QuetzalRG/status/2131104680331849977)) | 758 Mexican federal and state statutes: structure and cross-references, plus proofs about some tax, payroll, pension and court-procedure rules; reports 224 citation defects it calls confirmed (as its README describes them); we have not checked them | Structure; sections and cross-references as Lean data, without the article text; decision models with theorems for selected rules, such as income tax, severance pay and pension contributions | Code MIT, data CC0 |
| [lean-colombian-law](https://github.com/cgarciae/lean-colombian-law) ([site](https://cgarciae.github.io/lean-colombian-law/), [announcement](https://x.com/cgarciae88/status/2131271243672559678)) | 426 Colombian national statutes: structure and cross-references, plus proofs about some tax, payroll, pension and court-procedure rules, including pay thresholds where earning slightly more lowers take-home pay or severance. Flags 336 citations of repealed or struck-down articles, among other things; it says a legal review is needed to tell drafting errors from mistakes on the Colombian Senate website it was built from. We have not checked them | Structure; sections and cross-references as Lean data, without the article text; decision models with theorems for selected rules, such as income tax, severance pay and pension contributions | Code MIT, data CC0 |
| [ar-law-proofs](https://github.com/augusto-rehfeldt/ar-law-proofs) | Computes Argentine income, company, small-taxpayer and wealth taxes and fines. Reports 7 references to repealed provisions in tax statutes and 19 in other laws, which it says Lean certifies; we saw no human checker named. We have not checked them | Decisions, with theorems about them, for example income tax, company tax and tax fines | None stated |
| [ley-chilena-lean](https://github.com/elcomparemaquito/ley-chilena-lean) | Chile's codes and 90 laws as article excerpts, plus rules for severance pay, income tax, deadlines and limitation periods. Lists 11 use cases, asymmetries and traps. We have not checked them | Structure; decision rules for selected articles, such as severance pay, income tax and deadlines | MIT |
| [lean-br-law](https://github.com/bruno-lambreht/lean-br-law) | 208 Brazilian federal, state and municipal laws, constitutions and decrees. Reports 4,462 faults, such as duplicate numbering and broken cross-references, 3,394 with Lean proofs; we saw no report of a person checking them. We have not checked them | Structure; rules held as labelled text; one small decision model, on constitutional amendments, with theorems | CC0 |
| [leis-formais](https://github.com/brenorb/leis-formais) | Brazil's 1988 Constitution: all 424 articles stored as text, and partial rules for 52 of them, by the project's own count; it claims none is complete. Other federal law is planned | Decisions, with theorems, for example whether a bill or constitutional amendment passes | MIT |
| [LeanDRO](https://github.com/franklinbaldo/leandro) | Two provisions of Brazilian law, as an early prototype: the votes needed to pass a constitutional amendment, and whether a repealed law revives when the repealing law lapses. Includes tools listing the assumptions behind each conclusion | Decisions, on two provisions only: theorems from premises stated as axioms, little computed | MIT |

### Lean: Europe

| Project | What it covers | Level | Terms |
|---|---|---|---|
| [uk-law-as-lean](https://github.com/alecgard/uk-law-as-lean) | Three UK social security Acts and the Universal Credit Regulations 2013, as text with repeal status and 81 cross-references. A language model has labelled rules in 20 trial provisions. The planned search for contradictions is not yet built | Structure; theorems about cross-references, such as whether a cited provision is repealed | None stated |
| [uk-tax-lean](https://github.com/devitltduk/uk-tax-lean) | UK tax and benefits for one household in 2026-27: income tax, National Insurance, Universal Credit and other benefits, council tax, property taxes, student loans and more. The project compares its answers with PolicyEngine UK, another model | Decisions, with theorems about them, for example that income tax never falls as income rises | None stated |
| [Offenes Recht](https://offenesrecht.at) ([announcement](https://x.com/CPramhofer/status/2130943983644020969)) | Austrian federal law: a pilot site that invites people to send their AI agents to encode it in Lean 4 and report faults; on 11 December 2026 it counted 367 paragraphs coded and passed by its checker, from five laws including the Civil Code and the Criminal Code, and 10 ambiguities, 9 of them marked as formally proved (the site's own figures); we have not checked them | Not examined: we have not read its Lean files | None stated |
| [lean-ch-law](https://github.com/swissspidy/lean-ch-law) ([site](https://swissspidy.github.io/lean-ch-law/), [announcement](https://x.com/swissspidy/status/2131421525505143080)) | 2,129 of the 2,130 active Swiss federal acts and ordinances, compared across German, French and Italian. Reports 945 findings in current law, of which it says 383 are confirmed defects and 56 of those substantive. It says an AI assistant did the reviews, not a lawyer, and that 97 of 100 random blind re-checks held. We have not checked them | Structure; articles and cross-references as data, fault checks, an amendment linter and a check of pension amounts against their formulas | Apache-2.0 |
| [swiss-law-audit](https://github.com/mancap314/swiss-law-audit) ([site](https://mancap314.github.io/swiss-law-audit/)) | Swiss federal law and the law of all 26 cantons: 846,244 articles, in German, French and Italian. Reports 666 errors, 237 federal and 429 cantonal; 490 of them cite a repealed or non-existent provision, and 80 are disagreements between the language versions. An AI model (grok-3-mini) re-read 160 of them and judged 144 real, and we saw no human reviewer named. We have not checked them | Structure; each finding stored as a Lean fact and checked by `decide`, no rules modelled | Code MIT; Swiss law text not copyrighted, per the project |
| [swisslaw-lean](https://github.com/jyrkialakuijala/swisslaw-lean) ([site](https://jyrkialakuijala.github.io/swisslaw-lean/)) | 37 Swiss federal acts, the Federal Constitution and financial-market law: 3,208 articles and 13,087 subdivisions, from the German text on Fedlex. Reports 110 findings, 54 of them proved in Lean, 48 found by detectors and 8 resting on a reading. A second reading corrected 26 of the first 47 and withdrew 2; the project says it was by the same kind of reader as the first and not by a lawyer, and we saw no reviewer named. We have not checked them | Structure; every article and subdivision as Lean data with kernel-checked citations. Decisions; hand-written models with proved consequences for selected provisions, such as the double majority of Art. 142 BV, client segments under FIDLEG, capital status under ERV and the liquidity ratio under LiqV | Apache-2.0 |
| [lean-swedish-law](https://github.com/GustavFredrikson/lean-swedish-law) | Swedish statutes and cross-references, plus annual-leave and income-tax rules. Reports 919 references to ended law, 300 in live provisions; an AI read a random 50 of those and judged 25 defects. It says no lawyer has reviewed them. We have not checked them | Structure; small decision models with theorems for annual leave and income tax | CC0 |
| [lean-norway-law](https://github.com/olebird/lean-norway-law) | Norwegian laws and central regulations in force. Reports 13,239 issues, mostly low-confidence and unchecked; AI sampling put the 504 high-confidence ones at about 81% real. It says no person has checked those figures. We have not checked them | Structure; Lean committed only for small samples; scripts generate the full corpus | CC0 |
| [lean-dutch-law](https://github.com/degrootruben/lean-dutch-law) ([announcement](https://x.com/rubenpdegroot/status/2130926185865674785)) | 22,377 Dutch national laws, regulations and treaties in force on 9 December 2026. Reports 1,079 references that point at nothing; it says six were checked by hand and the rest were not. We have not checked them | Structure; sections and cross-references as Lean data, without the article text | Code MIT; source data CC0 |
| [finnishlawlean](https://github.com/docceri/finnishlawlean) ([site](https://docceri.github.io/finnishlawlean/), [announcement](https://x.com/macdogg0/status/2131052855565930512)) | Cross-references in Finland's consolidated legislation on 9 December 2026: 56,569 acts, decrees and other documents, only 9,006 of them with their text. Reports 355 references that find no target, 117 of them from laws still in force. Its review of those 117 finds 13 with a wrong act number or link and 23 citing an outdated section; the rest are historical references or gaps in the source data, which it says need not be errors in the law. We saw no reviewer named, and have not checked them | Structure; identifiers and cross-references as Lean data, without the article text; no rules modelled | Code: none stated; source data CC BY 4.0 |
| [dvns-law](https://github.com/dg996/dvns-law) ([report](https://dovevannoinostrisoldi.com/studi/dvns-law), [announcement](https://x.com/dom_gag_96/status/2130686408608162082)) | Italian national and regional law from 1861. Reports 1,658 faults, mostly references to repealed provisions, 1,054 marked certain. It says each was rechecked against official text; we saw no report of a person checking them. We have not checked them | Structure; only a few acts included in Lean, plus one theorem per reported fault | Code MIT; data CC BY 4.0 |
| [pllex](https://github.com/ok-co/pllex) | 102 Labour Code articles, mainly on employment contracts and working time, turned by a language model into 350 rules in Lean. Also a tool that traces cross-references in Polish law | Structure; rules held as labelled text | None stated |
| [nomystria](https://github.com/michalasobczak/nomystria-polskie-prawo-lean) | Polish Constitution and 1,176 statutes: structure and cross-references. Reports 585 references to repealed or missing provisions (17 of 20 sampled correct), and 105 problems AI found in 34 statutes, unchecked by a lawyer. We have not checked them | Structure; provisions and cross-references in Lean; AI defect reports in prose | Code MIT; data CC0; analyses CC BY 4.0 |
| [polish-law-lean](https://github.com/marekkowalczyk/polish-law-lean) | One procedure, enforcing court-ordered contact with a child (Code of Civil Procedure, art. 598¹⁵ onwards): checks formal conditions and totals the sum owed for missed contacts. Catalogues 12 court rulings | Decisions, with theorems about them; judges' findings are left open | MIT |
| [impots-lean](https://github.com/benfavre/impots-lean) | French tax law: calculations for 23 tax areas, an article index with cross-references, and foreign-tax models. Its README reports 240 references to repealed articles and four typos; a later report in the repository says 227 and 11. We saw no human check reported; we have not checked them | Decisions, with theorems about them; also an article index and cross-reference graph | MIT |
| [cotisations sociales](https://github.com/s5gw2wc849-lang/cotisations-sociales-et-patronales) | Social contributions on a French private-sector payslip, 2026: employee and employer shares, supplementary pension, payroll taxes, the general contribution reduction, and the SYNTEC collective agreement | Decisions; computes payslip contributions, with worked examples and theorems about totals | None stated |
| [legi-milei-V3](https://github.com/anonyme2704/legi-milei-V3) | AI proposals to simplify or repeal parts of 8 French codes; also 16 theorems. Lists 7,024 faults, mostly broken references; it says AI rechecked 27. We saw no report of a person checking them. We have not checked them | Decisions; only six small Lean functions; mostly fault lists and AI repeal proposals | Code MIT; analyses CC-BY-4.0 |
| [boe2lean](https://github.com/alektebel/boe2lean) | Spain's Workers' Statute, formalised almost entirely by a language model; the project says a lawyer's review is still to come. Reports one conflict in the law, between two sentences of article 52(a). We have not checked it | Decisions, such as whether a trial period is too long | None stated |
| [lean-ley-espanola](https://github.com/PabloPC05/lean-ley-espanola) | Spain's Constitution, personal income tax law and other tax and finance laws. Reports eight cross-references to repealed or missing provisions, and lists further gaps in the text. We saw no person named as checking these. We have not checked them | Decisions, with theorems about them, for example income tax and whether a no-confidence motion passes | Apache-2.0 |
| [lean-ge-law](https://github.com/arazorda/lean-ge-law) | Legislation of Georgia | Not examined: we could not reach it | None stated |
| [konflikt-lesarten](https://github.com/MaCeeeee/konflikt-lesarten) | Whether the AI Act's log-keeping duty (art 26(6)) clashes with the GDPR right to erasure (art 17(1)), as four yes-or-no questions of interpretation. It concludes they do not, if both texts' exception clauses are given effect | Decisions; a single small model, computing the outcome under each of 16 readings | MIT |
| [RFLaw](https://github.com/MicaelZaretsky/rflaw) | Russian tax, child-benefit and housing-subsidy calculations, commencement dates and rule-conflict checks | Decisions; tax, benefit and subsidy calculations, with theorems about them | MIT |
| [lean-turkish-law](https://github.com/mfurkanakinci/lean-turkish-law) ([site](https://derleme.mfurkan.dev/en/), [announcement](https://x.com/mfurkan_akinci/status/2131076074482057365)) | Turkish law: cross-references across 949 laws and decrees and 9,451 regulations and other instruments, and calculators for court deadlines, criminal sentences, severance pay, income tax, pensions and inheritance. Reports 904 mentions of repealed laws, and some impossible dates, such as one in month 16. It says 40 cases were checked by hand, and that in a sample of 15 raw scan flags only 4 were real faults. We have not checked them | Decisions, with theorems about them; also a cross-reference graph | MIT |
| [lean-tr-law](https://github.com/pCwOrM/lean-tr-law) ([site](https://pcworm.github.io/lean-tr-law/), [announcement](https://x.com/pCwOrM/status/2131591728792576017), [update](https://x.com/pCwOrM/status/2131711459079901243)) | Hand-written models of selected Turkish provisions: the Constitution and data protection, criminal, labour, obligations, inheritance, commercial and tax rules, plus UN Human Rights Committee and European Convention on Human Rights material. Reports 424 theorems, 75 of them adapted from lean-us-law, and 27 deliberately false claims that the Lean kernel rejects. It also parses Official Gazette laws of 2022 to 2026 (250 laws), checks 14 citations inside them, all resolved, and lists 13 possible clashes with Constitutional Court annulments, which it calls candidates that need legal review; and it checks 205 cross-references in the UN and Council of Europe texts it pins, all resolved. Its update says it removed its own ratings after the author of lean-law-map pointed them out. We have not checked them | Decisions, with theorems about them; also a cross-reference graph of the modelled provisions | Apache-2.0 per its README, though GitHub does not recognise the LICENSE text as Apache-2.0; the README also mentions an enterprise runtime under BSL 1.1, which is not in the repository |
| [lean-echr](https://github.com/mfurkanakinci/lean-echr) ([site](https://echr.mfurkan.dev/), [announcement](https://x.com/mfurkan_akinci/status/2131717691664937065)) | The European Convention on Human Rights, seven of its protocols and the European Court of Human Rights' Rules of Court (edition in force from 15 September 2025), with the official texts and their hashes recorded. Reports 723 theorems, 24 deliberately false claims that the Lean kernel rejects, and nine modules that each hold their rules under 16 readings of the Court's case law (for example Bankovic against Al-Skeini), with a verdict that keeps missing facts apart from open texture. Also checks of the Article 35 time limit. We saw no reviewer named, and have not checked them | Decisions, with theorems about them; each rule read in several ways | MIT |
| [portugalean](https://github.com/microchipgnu/portugalean) ([site](https://microchipgnu.github.io/portugalean/), [announcement](https://x.com/microchipgnu/status/2131407748134785261)) | Cross-references in Portuguese law, from the consolidated text on the official gazette's site, which has no legal value. Nine codes (the Constitution and the civil, penal, labour, civil procedure, criminal procedure, personal income tax, corporate tax and VAT codes): 28,467 provisions and 12,812 references, with 33 defect candidates, of which it calls 23 verified structural defects and leaves 10 for legal review. A second run over all 6,068 consolidated acts (404,730 references) lists 2,654 candidates, 402 of them read by an AI agent. Its README says an AI agent made the cross-check and no lawyer has reviewed it, and it invites readers to contest findings. We have not checked them | Structure; cross-references as Lean data, checked by the kernel | Code: MIT; the committed text is the gazette's consolidated text, which the project says its owner has permission to redistribute |

### Lean: Asia

| Project | What it covers | Level | Terms |
|---|---|---|---|
| [lean-indian-law](https://github.com/saientropy/lean-indian-law) | Constitution; central, state and territory Acts; regulators' instruments. Reports 21,766 faults, mostly references to repealed or missing provisions. We saw no report of a person checking them. We have not checked them | Structure; rules held as labelled text; a few small decision models with theorems, for example whether a constitutional amendment or emergency proclamation is lawful | Apache-2.0 (code); CC BY 4.0 (datasets) |
| [leanvidhan](https://github.com/Kuberwastaken/leanvidhan) ([site](https://leanvidhan.kuber.studio/), [announcement](https://x.com/kuberwastaken/status/2130939600399106551)) | India's Constitution replayed through 106 amendments; rules read by a language model. Reports 2,321 outdated or broken places, mostly central Acts citing repealed laws, found by scripts, readings and proofs. We saw no outside checker, and have not checked them | Structure; rules held as labelled text; small hand-written decision models, such as income tax | Apache-2.0 |
| [BNS-Lean-Check](https://github.com/pragyaangaur/BNS-Lean-Check) | All 358 sections of India's 2023 criminal code, with cross-references and punishment clauses. Reports nine drafting defects (six from machine checks, three from reading), which the author says were confirmed against the official Gazette. We have not checked them | Structure; punishment clauses also recorded as prison terms and fines, with theorems that check the drafting for consistency | MIT (code) |
| [Dhaal](https://github.com/sayyadirfanali/dhaal) | India's new income-tax regime: slabs, rebate and cess, tax year 2026-27. Reports one problem: just above ₹12 lakh, earning more leaves you with less. The author says they checked definitions and theorem statements against the statute; we have not checked | Decisions: computes income tax, with theorems about a tax cliff | MIT |
| [jp-law-lean](https://github.com/eightman999/jp-law-lean) ([announcement](https://x.com/eightman999/status/2130693243033768305)) | 9,582 Japanese national laws and regulations in force: structure and cross-references; reports 63,524 broken references, of which two AI readings confirmed 231 as errors in the law (as its README describes them); we have not checked them | Structure; articles and cross-references as Lean data, generated by script for most laws | Apache-2.0 |
| [jp-law-verification](https://github.com/takanotaiga/jp-law-verification-) | Structure and citation checks over 9,585 Japanese laws, reconstructions of older wording, and small rule models, such as ship measurement fees and bond duties. Lists possible citation faults as candidates for review; we have not checked them | Structure; small decision models with theorems, such as filing fees and mortgage priority | None stated |
| [japan-tax-law-lean](https://github.com/Unjuno/japan-tax-law-lean) | Selected rules from Japan's tax and customs laws, such as inheritance and gift tax, residence, penalty caps and commencement dates. A script flags 3,438 possible faults; the project calls none confirmed, and we have not checked them | Decisions, mostly very small, with theorems; also a script check of cross-references | MIT |
| [lawean](https://github.com/bokuweb/lawean) | Japanese amending laws: software applies their instructions to the old text and checks cross-references and dates. Its README reports matching the official result for 68.1% of 3,620 amendments. Also a few lease-law articles written as rules | Structure, including applying amending laws; a small decision model of lease rules | PolyForm Noncommercial 1.0.0 |
| [FormalizeLaw-KR](https://github.com/hermesheekon-ctrl/FormalizeLaw-KR) | Korean tax calculations and a few securities rules. Reports 3 citations of repealed provisions in 35 tax Acts, other faults in tax decrees and 20 in financial law, checked (it says) against official text; we have not checked them | Decisions, with theorems about them, for example income tax and late-filing penalties | MIT |
| [korea-constitution-lean](https://github.com/kuil09/korea-constitution-lean) | Korea's 1987 Constitution (preamble, 130 articles, 6 addenda): the text, plus rules with theorems on votes, time limits, appointments and warrants. Open phrases such as human dignity are left uninterpreted | Decisions, with theorems, for example on votes and deadlines; text held as structure | None stated |
| [lean-law-ext](https://github.com/seungmiyoon/lean-law-ext) | A one-file experiment on Korean law: parts of the redundancy dismissal rule, which version of a penalty applies, and whether treaty or statute prevails. Its case-law tests are illustrative, not real citations | Decisions, in a small experiment with theorems about them | None stated |
| [lean-cn-law](https://github.com/YinkaiYu/lean-cn-law) | 41 PRC statutes, regulations and judicial interpretations (some in part): article structure, cross-references, and rules on labour, tax, inheritance, bankruptcy and companies. Reports 22 findings, not all faults; its audit log records reviews of later additions by AI sub-agents, and we saw no person named as checking a finding. We have not checked them | Structure; decision models with theorems for selected rules, such as severance pay and inheritance shares | Apache-2.0 |
| [china-law-lean-atlas](https://github.com/ai-yang/china-law-lean-atlas) | China's Civil Code and three tax laws (1,380 articles), with cross-references. A report under six headings discusses tax cliffs and other oddities; we have not checked them. The project says its rules still need professional legal review | Decisions: yes/no rules for every article, nearly half turning on one fact; tax calculators | None stated |
| [china-tax-lean](https://github.com/hrf666666/china-tax-lean) | Mainland China taxes: personal income tax brackets, withholding and settlement, and enterprise income tax and VAT calculations. Other taxes are mostly one-line formulas using a supplied rate. Small state machines follow invoices, tax filing and disputes | Decisions; mostly short tax formulas | MIT |
| [china-criminal-law-formalization](https://github.com/liyiliuxingyu/china-criminal-law-formalization) | China's Criminal Law, article by article, as logic formulas with Chinese explanations, which the project calls first drafts. A short Lean file, not yet compiled according to the project, models some criminal-procedure evidence rules | Decisions; rules written as formulas in documents, plus a small uncompiled Lean prototype | None stated |
| [LexProof](https://github.com/muahahaha55/LexProof) | Vietnam's 2019 law on alcohol harm (Law 44/2019): 15 of its 36 articles, as 77 bans, duties and permissions. The project says AI turned each article into rules and one person reviewed them | Decisions: whether an act is banned, required or allowed, with conflict theorems | None stated |
| [hukum-id-lean](https://github.com/thoriqakbar0/hukum-id-lean) | Selected historical tax rules (2022 personal income tax and year-end balance, filing deadlines, VAT for April 2010), plus indexes of Indonesian legislation and a small citation-check pilot. The project says no lawyer has reviewed the rules | Decisions for a few historical tax rules, with theorems; structure as indexes | Code MIT |

### Other languages and methods

| Project | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [catala-examples](https://github.com/CatalaLang/catala-examples) | French family and housing benefits, parts of income tax, inheritance reserved for heirs, and grant rules; parts of two US Tax Code sections; New South Wales lottery and bingo rules; part of a Polish tax on transactions | Catala | Decisions, written alongside the legal text they implement | Apache-2.0; the French income tax folder is CeCILL 2.1 |
| [catala-tax](https://github.com/vvaldo1/catala-tax) | US federal income tax, 2025 | Catala | Not examined: we could not reach it | AGPL-3.0 |
| [Mlang](https://github.com/MLanguage/mlang) | French income tax: a compiler for M, the tax authority's own language, plus M files for recalculations and surcharges. Its README says it passed all the authority's private tests for 2018 to 2021 incomes, as of September 2022 | M language | Decisions, mainly surcharges and recalculations; a compiler, with the main tax rules kept elsewhere | GPL-3.0 |
| [OpenFisca-France](https://github.com/openfisca/openfisca-france) | French taxes and benefits, including income tax, wealth tax, residence tax, social contributions, and family, housing and low-income benefits, with rates and thresholds recorded by date | OpenFisca | Decisions: eligibility and amounts for a given household and period | AGPL-3.0 |
| [OpenFisca Aotearoa](https://github.com/BetterRules/openfisca-aotearoa) | New Zealand law, mostly social security benefits and family tax credits, with parts of accident compensation, citizenship, immigration, parental leave, student allowance and rates rebates | OpenFisca | Decisions: who qualifies and for how much; some formulas are unfinished | AGPL-3.0 |
| PolicyEngine [US](https://github.com/PolicyEngine/policyengine-us), [UK](https://github.com/PolicyEngine/policyengine-uk), [Canada](https://github.com/PolicyEngine/policyengine-canada) | Taxes and benefits in the US (federal and state), the UK and Canada (federal and provincial; much smaller), plus some proposed reforms. The US model records where statutes, forms and agency practice disagree; we have not checked those records | Python | Decisions: from facts about a household, computes taxes, benefit amounts and who qualifies | AGPL-3.0 |
| [GETTSIM](https://github.com/ttsim-dev/gettsim) | German income tax, wage tax and solidarity surcharge, social insurance contributions, pensions, and benefits including child benefit, parental allowance, housing benefit and basic income support, with rules that differ by date | Python | Decisions: amounts of tax, contributions and benefits, and who qualifies | AGPL-3.0 |
| [Tax-Calculator](https://github.com/PSLmodels/Tax-Calculator) | US federal income and payroll tax, computed for each tax filing unit for 2013 to 2026 and projected to 2036; users can change rates and thresholds to model reforms | Python | Decisions: computes tax, credits and deductions from a filer's income and circumstances | CC0 |
| IRS [Direct File](https://github.com/IRS-Public/direct-file) and [Fact Graph](https://github.com/IRS-Public/fact-graph) | US federal income tax returns for 2024, in the situations the IRS's Direct File service handled: eligibility, credits and tax owed. Fact Graph is the engine that runs the rules. The Direct File repository is archived | Fact Graph | Decisions: eligibility and tax amounts computed from a taxpayer's answers | CC0 |
| [Axiom rulespec-us](https://github.com/TheAxiomFoundation/rulespec-us) | Parts of US federal law and rules from all 50 states and DC, mostly tax, public benefits and import tariffs, for example the earned income tax credit and food assistance; rules cite their sources, most with test cases | RuleSpec | Decisions: eligibility tests, rates and amounts; about one file in six holds no rules | CC0; tooling Apache-2.0 |
| [mon-entreprise](https://github.com/betagouv/mon-entreprise) | French social contributions, income tax and company tax for employees, company directors, the self-employed and artist-authors, with exemptions and some benefit rights; the rules behind the simulators on an Urssaf website | Publicodes | Decisions: contributions, taxes, take-home pay and who gets exemptions | MIT |
| [regelrecht](https://github.com/NederlandseDigitaleDienst/regelrecht), [corpus](https://github.com/MinBZK/regelrecht-corpus) | Executable rules for parts of 24 Dutch laws and regulations, such as the healthcare allowance and social assistance, with an engine that runs them; a separate corpus holds the text of over 3,800 laws and regulations | YAML | Decisions for parts of 24 laws; Structure for the large separate corpus | EUPL-1.2; separate corpus: none stated |
| [nl-law-rocq](https://github.com/grootstebozewolf/nl-law-rocq) | Parts of Dutch income tax (2026, wage earners) and Civil Code rules on possession and ownership. Reports four tax findings and one Civil Code defect, whose write-up says case law was not checked; we have not checked them | Rocq | Decisions, with theorems about them: tax amounts, possession and ownership | EUPL-1.2 |
| [SARA](https://nlp.jhu.edu/law/sara/) | Nine sections of the US federal tax code, including income tax, deductions, dependents, marital status and unemployment tax, with 376 worked cases; a research dataset for testing statutory reasoning | Prolog | Decisions; rules that say whether a provision applies and compute the tax owed | MIT-style (licence file in the download) |
| [DAPRECO knowledge base](https://github.com/dapreco/daprecokb) | GDPR: logic rules for 50 of its articles, including 271 obligations and 76 permissions; also a small file on the ISO/IEC 27018 cloud privacy standard and a mapping between the two | LegalRuleML | Decisions; logic rules stating duties and permissions, some with deadlines; no engine seen | None stated |
| [GDPR in Akoma Ntoso and LegalRuleML](https://github.com/grantcv1/eu-gdpr-2016-679) | The whole GDPR as first published, marked up with its structure and cross-references, plus 33 rules on data subjects' rights (Chapter III) written by the AI Claude; the project says no lawyer has reviewed them | Akoma Ntoso, LegalRuleML | Structure; if-then decision rules for data subjects' rights only, in illustrative terms | MIT |
| [uk-proved-rules](https://github.com/James-AdaptIntel/uk-proved-rules) ([site](https://provedrules.com/)) | Eight UK rules, among them copyright duration, the Carer's Allowance earnings limit, card and loan purchase claims, payment scam reimbursement and motor finance redress; claims proved by machine, with no specialist review of the readings yet (as its README says); we have not checked them | Bend 2, rechecked in Lean | Decisions, with theorems about them: expiry year, eligibility, amounts and deadlines | MIT |
| [Axeyum rules as code](https://axeyum.com/rules-as-code) | 18 USC §1030 (Computer Fraud and Abuse Act), punishment clauses and civil action; reports three findings, for example one harm factor left out of the civil action, checked by its solver; we have not checked them | Rules and SMT | Decisions, with solver checks; which penalty clauses apply and whether a victim can sue | MIT or Apache-2.0 |
| [Accord template library](https://github.com/accordproject/cicero-template-library) | 57 contract and clause templates, such as late-delivery penalties, instalment sales, supply agreements and rental deposits; 51 include TypeScript logic, some of it only placeholders or demonstrations | Accord | Decisions; a few templates also step a payment or delivery through events to completion, but none to breach | Apache-2.0 |

## Formalizers

| Name | What it is |
|---|---|
| [Axeyum](https://axeyum.com/rules-as-code) ([code](https://github.com/mjbommar/axeyum)) | Open source. A solver and proof stack in Rust, used to check consequences of statute encodings |
| [Lexifina](https://lexifina.com/) ([code](https://github.com/lexifina)) | Commercial legal drafting software; also publishes law-as-git and Lean repositories |

### Open-source and public languages, engines and research tools

| Name | What it is |
|---|---|
| [Accord Project](https://accordproject.org/) | Tools for executable contract templates |
| [Axiom Foundation](https://axiom.org/) ([engine](https://github.com/TheAxiomFoundation/axiom-rules-engine)) | Cited, time-aware encodings of tax and benefit rules |
| [Blawx](https://github.com/Lexpedite/blawx) | Block-based editor for rules as code, on s(CASP) |
| [Catala](https://catala-lang.org/) ([code](https://github.com/CatalaLang/catala)) | A language for writing code alongside the legal text it implements |
| [DataLex / yScript](https://publications.cohubicol.com/typology/datalex/) | Rule-based legal inference from a quasi-natural-language rule language (AustLII) |
| [docassemble](https://docassemble.org/) | Guided interviews and document assembly |
| [eFLINT](https://gitlab.com/eflint) | A language for executable norm specifications |
| [L4](https://legalese.com/) ([code](https://github.com/legalese/l4-ide)) | A typed language for legal rules and contracts (Legalese) |
| [Legalis-RS](https://github.com/cool-japan/legalis) | A Rust framework for parsing, analysing and simulating statutes |
| [LegalLean](https://github.com/edu-ap/legal-lean) | A Lean framework that types the boundary of what can be formalised |
| [Lex](https://github.com/francois-hublet/lex) | Turns legal requirements into enforceable security policies (ETH Zurich; no licence file) |
| [Logical English](https://github.com/LogicalContractsOrg/LogicalEnglish2) | Controlled English for executable rules, translated to Prolog |
| [OpenFisca](https://openfisca.org/en/) | An engine for tax and benefit law as code |
| [PolicyEngine](https://www.policyengine.org/us) | Tax and benefit rules and microsimulation |
| [PROLEG](https://kaken.nii.ac.jp/en/report/KAKENHI-PROJECT-23300062/23300062seika)† | Logic programming for reasoning in Japanese civil litigation (Ken Satoh) |
| [Publicodes](https://publi.codes/) | A rule language for public-interest calculations |
| [RegelSpraak](https://publications.cohubicol.com/typology/regelspraak/) | Controlled natural language for executable tax rules (Dutch Tax Administration) |
| [s(CASP)](https://github.com/SWI-Prolog/sCASP) | Goal-directed answer set programming, used for legal rules |
| [Stipula](https://github.com/stipula-language/stipula) | A language for legal contracts |
| [Symboleo](https://github.com/Smart-Contract-Modelling-uOttawa/Symboleo-IDE) | Contracts specified as obligations and powers, with a model checker |

### Commercial products and services

| Name | What it is |
|---|---|
| [Aethis](https://aethis.ai/) | Compiles legislation, policy and contracts into constraint logic |
| [Amazon Bedrock Automated Reasoning checks](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html) | Builds formal policies from documents and checks model output against them |
| [Benefit Kitchen](https://benefitkitchen.com/) | Estimates eligibility and amounts for US public benefits |
| [Deon Digital](https://www.deondigital.com/) | Software built around a contract specification language |
| [Neota Logic](https://www.neotalogic.com/) | A no-code platform for rule-based legal workflows |
| [Norm Ai](https://www.norm.ai/) | AI-based professional services for regulatory work |
| [Oracle Intelligent Advisor](https://docs.oracle.com/en/cloud/saas/intelligent-advisor/using-policy-modeling/Content/Guides/Get_started_with_Policy_Modeling.htm) | Natural-language rules in Word and Excel, run as interviews and services |
| [Pramaana Labs](https://pramaanalabs.ai/) | Turns tax codes and other rules into machine-checkable logic |
| [Rulemapping](https://rulemapping.com/) ([format](https://rulemapping.org/)) | Visual rule maps of legal norms that software can execute |
| [Symbium](https://symbium.com/about/our-story) | Computational-law software for permitting |

### Also relevant

| Name | What it is |
|---|---|
| [LegalRuleML](https://github.com/oasis-tcs/legalruleml) | OASIS standard XML for legal rules |
| [GoRules](https://gorules.io/) | A general business rules engine |
| [Cedar](https://cedarpolicy.com/) | A language for authorisation policies |

## Corpora of legislation, regulation and other legal text

Read each source's terms before using its text.
A † anywhere on this page marks a link we did not open by script; it comes from a search result or another project's page.

### Special mentions

| Name | What it holds | Access and terms |
|---|---|---|
| [Legal Data Hunter](https://legaldatahunter.com/) ([collectors](https://github.com/worldwidelaw/legal-sources)) | Legislation, case law and doctrine from many jurisdictions | Hosted API and MCP, free allowance then paid; collectors AGPL-3.0 |
| [Lawplain](https://lawplain.com/) | Singapore judgments, statutes, subsidiary legislation, Hansard, bills, practice directions | Free site; MCP needs an account ([terms](https://lawplain.com/terms)) |
| [Elefant](https://elefant.legal/) | Case law and statutes, Asia-Pacific, Canada, UK, US | Commercial with a free tier |
| [SOLID](https://cdl.smu.edu.sg/projects/singapore-open-legal-informatics-database-solid) | Singapore Open Legal Informatics Database: decisions, statutes, scholarship (SMU, with the Ministry of Law) | A three-year project begun November 2025 |
| [Zeeker](https://data.zeeker.sg/) | Singapore judgments, data protection material, newsrooms, commentary | CC BY 4.0 unless noted |
| [Pile of Law](https://huggingface.co/datasets/pile-of-law/pile-of-law) | English legal and administrative text, including US regulations and state codes | CC BY-NC-SA 4.0 |
| [MultiLegalPile](https://huggingface.co/datasets/joelniklaus/Multi_Legal_Pile) | Legislation, case law and contracts in 24 languages | CC BY-NC-SA 4.0, with per-source licences |
| [LOCUS v1](https://huggingface.co/datasets/LocalLaws/LOCUS-v1) ([paper](https://arxiv.org/abs/2606.19334), [code](https://github.com/transpAIrency/LOCUS)) | US municipal and county ordinances: about 2.7 million sections, covering 2,410 of 3,144 counties, with labels assigned by models | CC BY-NC 4.0 |
| [SEC EDGAR](https://www.sec.gov/developer)† | US securities filings | Free, with fair-access limits |
| [lexifina/global-law](https://github.com/lexifina/global-law) | Git histories of law, one repository per jurisdiction or court, for example [singapore-law](https://github.com/lexifina/singapore-law), [singapore-caselaw](https://github.com/lexifina/singapore-caselaw), [israel-law](https://github.com/lexifina/israel-law) | Each repository states its own terms |
| [Legalize](https://github.com/legalize-dev/legalize) | National laws as Markdown with git history | Code MIT; text terms vary |

### Official sources

| Jurisdiction | Source | Terms |
|---|---|---|
| Australia | [Federal Register of Legislation](https://www.legislation.gov.au/help-and-resources/using-the-legislation-register/data-share-and-reuse) | Mostly Creative Commons |
| Austria | [RIS](https://www.ris.bka.gv.at/RisInfo/OGD-FAQ.pdf)† | CC BY 4.0 |
| Canada | [Justice Canada XML](https://github.com/justicecanada/laws-lois-xml) | Open Government Licence |
| European Union | [EUR-Lex and CELLAR](https://eur-lex.europa.eu/content/help/data-reuse/reuse-contents-eurlex-details.html)† | Reuse subject to conditions |
| Finland | [Finlex open data](https://www.finlex.fi/en/open-data/integration-quick-guide) | No registration |
| France | [LEGI](https://www.data.gouv.fr/datasets/legi-codes-lois-et-reglements-consolides) | Licence Ouverte |
| Germany | [Gesetze im Internet](https://www.gesetze-im-internet.de/hinweise.html) | Reuse licence not found |
| Hong Kong | [e-Legislation data](https://data.gov.hk/en-data/dataset/hk-doj-hkel-legislation-current) | data.gov.hk terms |
| Italy | [Normattiva open data](https://dati.normattiva.it/)† | See site |
| Japan | [e-Gov Law API](https://laws.e-gov.go.jp/api/2/swagger-ui) | Free |
| Korea | [Korea Law Information Center](https://law.go.kr/LSW/eng/engInformation.do)† | API key |
| Netherlands | [overheid.nl open data](https://data.overheid.nl/dataset/open-data-overheid-nl) | CC0 |
| New Zealand | [Legislation API](https://api.legislation.govt.nz/docs/) | API key |
| Norway | [Lovdata API](https://lovdata.no/info/api) | NLOD 2.0 |
| Poland | [Sejm ELI API](https://api.sejm.gov.pl/eli.html) | Free |
| Singapore | [eGazette](https://www.egazette.gov.sg/terms-of-use) | Reproduction permitted with a notice; the permission can be withdrawn |
| Singapore | [Singapore Statutes Online](https://sso.agc.gov.sg/)† | See site |
| Spain | [BOE open data](https://www.boe.es/datosabiertos/api/api.php) | Reuse conditions |
| Sweden | [Riksdag open data](https://www.riksdagen.se/sv/dokument-och-lagar/riksdagens-oppna-data/) | See site |
| Switzerland | [Fedlex](https://swiss.github.io/fedlex-jolux/introduction.html) | See site |
| Taiwan | [Laws and Regulations Database](https://law.moj.gov.tw/ENG/Law/LawSearchLaw.aspx?TY=A116) | See site |
| United Kingdom | [legislation.gov.uk API](https://legislation.github.io/data-documentation/api/overview.html) | Open Government Licence |
| United States | [US Code](https://uscode.house.gov/), [govinfo bulk data](https://www.govinfo.gov/bulkdata), [eCFR API](https://www.ecfr.gov/reader-aids/ecfr-developer-resources/rest-api-interactive-documentation)† | Official, free |

### Other collections and research datasets

| Name | What it holds | Terms |
|---|---|---|
| [Laws.Africa](https://laws.africa/platform/content/) | African legislation in Akoma Ntoso | Content API is paid |
| [CourtListener bulk data](https://wiki.free.law/c/courtlistener/help/api/bulk-data/bulk-legal-data) | US case law | No known copyright restrictions |
| [Caselaw Access Project](https://static.case.law/) | Published US case law | See site |
| [Open Australian Legal Corpus](https://huggingface.co/datasets/isaacus/open-australian-legal-corpus) | Australian legislation and decisions | CC BY 4.0, with per-document licences |
| [Licitei/leis](https://github.com/Licitei/leis) | Brazilian federal, state and municipal law as Markdown (about 230,000 texts; partial coverage), with a [list of about 600 drafting errors](https://github.com/Licitei/leis/blob/main/ERROS.md) found by script and, it says, each confirmed against the official source; also experimental Lean models of a few laws (we have not checked either) | Code MIT; law texts not under copyright |
| [C-DBR](https://zenodo.org/records/18136147) | Consolidated German federal law | CC0 |
| [LexGLUE](https://huggingface.co/datasets/coastalcph/lex_glue) | English legal benchmark tasks | CC BY 4.0 |
| [lean-law-map](https://github.com/lszoszk/lean-law-map) ([site](https://lszoszk.github.io/lean-law-map/), [announcement](https://x.com/lszoszk/status/2131721850552230391)) | A map of projects that formalise law in Lean 4, with Catala and a few non-Lean approaches as reference points. On 12 December 2026 it listed 218 entries in 61 countries, each with its approach, what it proves, whether it can be replicated, its techniques, its audit figures and its attention on X and GitHub. An AI agent (Claude) runs the scan twice a day and drafts the entries; it copies each project's own figures and builds nothing. It cross-checks against this list | Data: CC BY 4.0 |

## Citation graphs

Graphs of which legal text cites, amends or repeals which, for case law and legislation.
The structural Lean encodings listed above are graphs of this kind too: they record which section cites which.

| Name | What it holds | Kind | Terms |
|---|---|---|---|
| [nibzard/nn-ingest](https://github.com/nibzard/nn-ingest) | A crawler for Croatia's official gazette, *Narodne novine*, from 1990, that records which acts amend, change, repeal or are based on which | Legislation | Code: none stated |
| [Narodne Novine Metadata Graph](https://huggingface.co/datasets/nibzard/narodne-novine-metadata-graph) | nn-ingest's published snapshot: 97,012 acts and 37,183 links, 1990 to 2026 | Legislation | "Other" on the dataset card |
| [CourtListener Citations Map](https://wiki.free.law/c/courtlistener/help/api/bulk-data/bulk-legal-data) | A table of which US court opinion cites which, and how deeply, in the bulk data | Case law | No known copyright restrictions |

## Responsible disclosure for legal bug hunts

Anyone hunting for bugs in law should consider adopting the responsible disclosure practices of software.
A flaw in a statute can be used before it is repaired, and repair can take a legislature a long time.

Practices worth borrowing:

- **Check before you report.**
  Automated checks produce many candidates that are not faults, so read each one against the official text.
- **Ask whether it matters.**
  Say who would be treated differently, and look for a reason the drafting may be deliberate.
- **Tell those who can fix it first,** such as the drafting office, the responsible ministry or regulator, or a law reform body, and give them a reasonable time before you publish.
- **Hold back what could be used to do harm** until it is fixed or the time you gave has passed.
  A harmless drafting slip can be published more freely than a working loophole.

Further reading:

- Felix Ringe and Linus Folkerts, [Legal exploits may emerge at scale](https://felixringe.com/legal-exploits) (28 October 2026).
  Its authors write that they share only vulnerabilities whose exploitation they believe would not cause serious harm.
- Greg Sadler and Nathan Sherburn, [Legal Zero-Days: A Novel Risk Vector for Advanced AI Systems](https://arxiv.org/abs/2508.10050).
- From software: the [CERT Guide to Coordinated Vulnerability Disclosure](https://certcc.github.io/CERT-Guide-to-CVD/).

## Coming soon

You can already do both encodings by following [the contributor guide](CONTRIBUTING.md#encoding-a-body-of-law): the L4 half has a skill, and the Lean half points at other people's public pipelines.

**Not yet written.**
We will publish one skill, instructions that an AI agent can follow, for the whole pipeline into Lean and into L4:

1. **Get the text:** optionally scrape an official source, within its terms, or download one of Lexifina's per-country repositories.
2. **Read it** into plain structured data that is tied to no particular tool.
3. **Encode it at the level you choose** (structure, decisions, obligations), into Lean and into L4.
4. **Check it,** and measure how often what it reports is right.
