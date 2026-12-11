# Legal formalization resources

<p><a href="https://x.com/hillelogram/status/2130727767297884278"><img src="images/hillelogram-lean-us-law.png" width="600" alt="Post by Hillel (@hillelogram): I do not think that 100 files with computable definitions and 60,000 files with uncomputable definitions counts as having &quot;formalised US federal law&quot;. It quotes a post by Lexifina of 7 December that begins: We formalised US federal law in Lean."></a></p>

Source: [Hillel (@hillelogram) on X](https://x.com/hillelogram/status/2130727767297884278).
Posted on 9 December 2026 (date worked out from the post's id).
lean-us-law added the decision models in its [`Logic/`](https://github.com/lexifina/lean-us-law/tree/main/Logic) directory on 10 December, after this post.

Who is putting law into formal form, what they use, and where to get the text.

**Want to encode your country's law?** [Here is how to do it, in Lean and in L4](CONTRIBUTING.md#encoding-a-body-of-law).

**Adding your own work:** see [CONTRIBUTING.md](CONTRIBUTING.md) and send a pull request.

Checked on 9 December 2026.
Descriptions come from each project's own pages.
The **Level** column in the first section is our own reading of the files, at: lean-us-law `07d1dc154`, lean-tax-models `29d07f17`, global-law `f2c98dd20ed`, lean-canadian-law `a6b550d`, lean-qc-law `5ae47a69`, lean-montreal-law `286f199`, commons `c70407275`.
Levels for lean-us-law, lean-canadian-law and lean-montreal-law were re-read on 10 December 2026.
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
| [lean-brazil-law](https://github.com/lexifina/lean-brazil-law) | Brazilian federal law | Lean | not examined | CC0 |
| [lean-romania-law](https://github.com/lexifina/lean-romania-law) | Romanian law | Lean | not examined | CC0 |
| [tax-code-search](https://github.com/lexifina/tax-code-search) | Drafting faults in tax law | Findings | not examined | CC0 |
| [tax-calculator-search](https://github.com/lexifina/tax-calculator-search) | Official tax calculators checked against the models | Findings | not examined | CC0 |
| [tax-calculator-benchmarks](https://github.com/lexifina/tax-calculator-benchmarks) | Test cases for tax calculators | Data | not examined | CC0 |
| [global-law](https://github.com/lexifina/global-law) | Many countries' law as git histories, with earlier Lean proofs and tax models | Text, Lean | Structure, decisions | Repository CC0; law text under each source's terms |

### Canada

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [richardsondx/lean-canadian-law](https://github.com/richardsondx/lean-canadian-law) ([site](https://law.nshipyard.com), [announcement](https://x.com/RichardsonDx/status/2130785268227858897)) | Federal Acts and regulations in English and French, and the Constitution Acts | Lean | Structure; a 63-rule pilot held as labelled text; benefit formulas that compute amounts, with worked cases proved, for example the Canada Workers Benefit | Code MIT |

### Quebec

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [andrewkoumoudjian/lean-qc-law](https://github.com/andrewkoumoudjian/lean-qc-law) | Quebec statutes and regulations, French with the English compared | Lean, Catala | Structure; a small executable pilot and a Catala tax model | None stated |

### Montreal

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [hristovassilev/lean-montreal-law](https://github.com/hristovassilev/lean-montreal-law) | Montreal's catalogue of 29,962 by-laws, orders and resolutions; its housing by-law, its traffic by-law and its Charter in both languages, article by article | Lean | Structure; small decision models with proofs for nine subjects, among them traffic fines, tree permits, idling, heating, water use and council votes | Code MIT; source texts under their publishers' terms |

### Singapore

| Repository | What it covers | Form | Level | Terms |
|---|---|---|---|---|
| [legalese/commons](https://github.com/legalese/commons) | Encodings of existing legal text, many of them Singapore Acts; drafts | L4 | Decisions, with some obligations | Apache-2.0; source texts under their own terms |
| Singapore's Acts, 2020 Revised Edition (Legalese) | 512 Acts, as consolidated at 31 December 2021 | Lean | Structure | Not yet published |

## Other formalizations

Found by search or sent in by their authors; not examined.

### Lean: United States

| Project | What it covers | Terms |
|---|---|---|
| [us-tax-lean](https://github.com/nlaanait/us-tax-lean) | Internal Revenue Code §351 | CC0 |
| [CraneQ engine](https://github.com/craneq-io/engine) | 26 USC §7703(a) | None stated |
| [retirement-tax-proofs](https://github.com/peyton-thalman/retirement-tax-proofs) | Federal tax 2026, marginal rates for retirees | Apache-2.0 |
| [lean-us-ca-tax](https://github.com/Trinkle23897/lean-us-ca-tax) | Federal and California tax, 2025 | CC0 |
| [food-law-lean](https://github.com/bryanquocle/food-law-lean) | 21 CFR parts 113, 114 and 117 | MIT |
| [Legalean](https://github.com/mehdievaltimes/legalean) | Immigration law against Arizona and Texas statutes | MIT |
| [law-dsl](https://github.com/Coeternal-LLC/law-dsl) | A 2026 Delaware proposal on AI companies | None stated |

### Lean: Canada and Latin America

| Project | What it covers | Terms |
|---|---|---|
| [lean-on-law](https://github.com/jaxson/lean-on-law) ([report](https://claude.ai/artifact/4r8QxNoZKu71s5VTpVHqUx), [announcement](https://x.com/jaxson/status/2130662134329536571)) | Ontario statutes and regulations: a check of their citations, with each lookup re-checked in Lean; reports 386 citations of provisions that are repealed, missing or cited at the wrong level, reviewed only by AI (as its README describes them); we have not checked them | MIT |
| [richardsondx/lean-ontario-law](https://github.com/richardsondx/lean-ontario-law) | Ontario statutes and regulations in English and French: structure and cross-references; lists 12,178 internal references that do not resolve, of which it estimates only about 60 are real faults (as its README describes them); we have not checked them | Code MIT |
| [lean-halifax-law](https://github.com/meetr1912/lean-halifax-law) | Halifax by-laws and Charter | MIT |
| [lean-mexican-law](https://github.com/CoyStan/lean-mexican-law) ([announcement](https://x.com/QuetzalRG/status/2131104680331849977)) | 758 Mexican federal and state statutes: structure and cross-references, plus proofs about some tax, payroll, pension and court-procedure rules; reports 224 citation defects it calls confirmed (as its README describes them); we have not checked them | Code MIT, data CC0 |
| [ar-law-proofs](https://github.com/augusto-rehfeldt/ar-law-proofs) | Argentine national tax law | None stated |
| [ley-chilena-lean](https://github.com/elcomparemaquito/ley-chilena-lean) | Chilean legislation (also Catala) | MIT |
| [lean-br-law](https://github.com/bruno-lambreht/lean-br-law) | Brazilian federal, state and municipal law | CC0 |
| [leis-formais](https://github.com/brenorb/leis-formais) | Brazilian Constitution and federal law | MIT |
| [LeanDRO](https://github.com/franklinbaldo/leandro) | Brazilian law | MIT |

### Lean: Europe

| Project | What it covers | Terms |
|---|---|---|
| [uk-law-as-lean](https://github.com/alecgard/uk-law-as-lean) | UK social security Acts and Universal Credit Regulations | None stated |
| [uk-tax-lean](https://github.com/devitltduk/uk-tax-lean) | UK tax and benefits, 2026-27 | None stated |
| [austrian-law-lean](https://github.com/haraldschilly/austrian-law-lean) | Austrian law | Apache-2.0 |
| [Offenes Recht](https://offenesrecht.at) ([announcement](https://x.com/CPramhofer/status/2130943983644020969)) | Austrian federal law: a pilot site that invites people to send their AI agents to encode it in Lean 4 and report faults; on 11 December 2026 it counted 367 paragraphs coded and passed by its checker, from five laws including the Civil Code and the Criminal Code, and 10 ambiguities, 9 of them marked as formally proved (the site's own figures); we have not checked them | None stated |
| [lean-ch-law](https://github.com/swissspidy/lean-ch-law) | Swiss federal acts and ordinances | Apache-2.0 |
| [lean-swedish-law](https://github.com/GustavFredrikson/lean-swedish-law) | Swedish statutes | CC0 |
| [lean-norway-law](https://github.com/olebird/lean-norway-law) | Norwegian laws and central regulations | CC0 |
| [lean-dutch-law](https://github.com/degrootruben/lean-dutch-law) ([announcement](https://x.com/rubenpdegroot/status/2130926185865674785)) | Dutch national regulations and treaties in force on 9 December 2026: their structure and cross-references; reports 1,079 references that point at nothing (as its README describes them); we have not checked them | Code MIT; source data CC0 |
| [dvns-law](https://github.com/dg996/dvns-law) ([report](https://dovevannoinostrisoldi.com/studi/dvns-law), [announcement](https://x.com/dom_gag_96/status/2130686408608162082)) | Italian national and regional law from 1861: structure and cross-references; reports 1,658 errors, mostly references to repealed provisions, each with a Lean theorem, of which it marks 1,054 certain and 604 probable (as its README describes them); we have not checked them | Code MIT; data CC BY 4.0 |
| [pllex](https://github.com/ok-co/pllex) | Polish statutes | None stated |
| [nomystria](https://github.com/michalasobczak/nomystria-polskie-prawo-lean) | Polish Constitution and statutes | None stated |
| [polish-law-lean](https://github.com/marekkowalczyk/polish-law-lean) | Polish statutes and case law | MIT |
| [impots-lean](https://github.com/benfavre/impots-lean) | French tax law ([site](https://impots.dev/)) | MIT |
| [cotisations sociales](https://github.com/s5gw2wc849-lang/cotisations-sociales-et-patronales) | French payroll contributions, 2026 | None stated |
| [legi-milei-V3](https://github.com/anonyme2704/legi-milei-V3) | French codes: a [list of faults](https://anonyme2704.github.io/legi-milei-V3/linter.html) found by script in 69 codes, such as broken cross-references and repealed bodies still cited, and 16 theorems proved with SymPy and Lean 4 about 11 codes (as its README describes them); its main work is an LLM-ranked proposal to shorten French law; we have not checked the faults | Code MIT; analyses CC-BY-4.0 |
| [boe2lean](https://github.com/alektebel/boe2lean) | Spanish statutes, from the Workers' Statute | None stated |
| [lean-ley-espanola](https://github.com/PabloPC05/lean-ley-espanola) | Spanish Constitution | Apache-2.0 |
| [lean-ge-law](https://github.com/arazorda/lean-ge-law) | Legislation of Georgia | None stated |
| [konflikt-lesarten](https://github.com/MaCeeeee/konflikt-lesarten) | EU AI Act art 26(6) and GDPR art 17(1) | MIT |
| [RFLaw](https://github.com/MicaelZaretsky/rflaw) | Russian law and tax | MIT |

### Lean: Asia

| Project | What it covers | Terms |
|---|---|---|
| [lean-indian-law](https://github.com/saientropy/lean-indian-law) | Indian Constitution, central and state law | Apache-2.0 |
| [leanvidhan](https://github.com/Kuberwastaken/leanvidhan) ([site](https://leanvidhan.kuber.studio/), [announcement](https://x.com/kuberwastaken/status/2130939600399106551)) | Indian Constitution: the 1949 text replayed through all 106 amendments, rules about who must or may do what read from it by a language model, tests for amendment bills, and a cross-reference check of central Acts; reports mistakes in the printed Constitution and out-of-date references (as its README describes them); we have not checked them | Apache-2.0 |
| [BNS-Lean-Check](https://github.com/pragyaangaur/BNS-Lean-Check) | India, Bharatiya Nyaya Sanhita 2023 | MIT |
| [Dhaal](https://github.com/sayyadirfanali/dhaal) | India, Income Tax Act 2025 rebate and cess | MIT |
| [jp-law-lean](https://github.com/eightman999/jp-law-lean) ([announcement](https://x.com/eightman999/status/2130693243033768305)) | 9,582 Japanese national laws and regulations in force: structure and cross-references; reports 63,524 broken references, of which two AI readings confirmed 231 as errors in the law (as its README describes them); we have not checked them | Apache-2.0 |
| [jp-law-verification](https://github.com/takanotaiga/jp-law-verification-) | Japanese law, structure and citations | None stated |
| [japan-tax-law-lean](https://github.com/Unjuno/japan-tax-law-lean) | Japanese tax law | MIT |
| [lawean](https://github.com/bokuweb/lawean) | Japanese amending laws | PolyForm Noncommercial 1.0.0 |
| [FormalizeLaw-KR](https://github.com/hermesheekon-ctrl/FormalizeLaw-KR) | Korean tax statutes | MIT |
| [korea-constitution-lean](https://github.com/kuil09/korea-constitution-lean) | Constitution of the Republic of Korea | None stated |
| [lean-law-ext](https://github.com/seungmiyoon/lean-law-ext) | Korean regulations | None stated |
| [lean-cn-law](https://github.com/YinkaiYu/lean-cn-law) | PRC statutes | Apache-2.0 |
| [china-law-lean-atlas](https://github.com/ai-yang/china-law-lean-atlas) | PRC Civil Code and three tax laws | None stated |
| [china-tax-lean](https://github.com/hrf666666/china-tax-lean) | Mainland China tax | MIT |
| [china-criminal-law-formalization](https://github.com/liyiliuxingyu/china-criminal-law-formalization) | PRC Criminal Law | None stated |
| [LexProof](https://github.com/muahahaha55/LexProof) | Vietnam, Law 44/2019 on alcohol harm | None stated |
| [hukum-id-lean](https://github.com/thoriqakbar0/hukum-id-lean) | Indonesian legislation index, citation checks, and executable models for selected historical income tax, VAT and tax filing rules | Code MIT |

### Other languages and methods

| Project | What it covers | Form | Terms |
|---|---|---|---|
| [catala-examples](https://github.com/CatalaLang/catala-examples) | French benefits, income tax and succession, and others | Catala | Apache-2.0 |
| [catala-tax](https://github.com/vvaldo1/catala-tax) | US federal income tax, 2025 | Catala | AGPL-3.0 |
| [Mlang](https://github.com/MLanguage/mlang) | French income tax | M language | GPL-3.0 |
| [OpenFisca-France](https://github.com/openfisca/openfisca-france) | French tax and benefits | OpenFisca | AGPL-3.0 |
| [OpenFisca Aotearoa](https://github.com/BetterRules/openfisca-aotearoa) | New Zealand legislation | OpenFisca | AGPL-3.0 |
| PolicyEngine [US](https://github.com/PolicyEngine/policyengine-us), [UK](https://github.com/PolicyEngine/policyengine-uk), [Canada](https://github.com/PolicyEngine/policyengine-canada) | Tax and benefit law | Python | AGPL-3.0 |
| [GETTSIM](https://github.com/ttsim-dev/gettsim) | German taxes and transfers | Python | AGPL-3.0 |
| [Tax-Calculator](https://github.com/PSLmodels/Tax-Calculator) | US federal income and payroll tax | Python | CC0 |
| IRS [Direct File](https://github.com/IRS-Public/direct-file) and [Fact Graph](https://github.com/IRS-Public/fact-graph) | US tax law | Fact Graph | Direct File CC0 |
| [Axiom rulespec-us](https://github.com/TheAxiomFoundation/rulespec-us) | US federal and state rules | RuleSpec | CC-BY-4.0 |
| [mon-entreprise](https://github.com/betagouv/mon-entreprise) | French social contributions and taxes | Publicodes | MIT |
| [regelrecht](https://github.com/NederlandseDigitaleDienst/regelrecht), [corpus](https://github.com/MinBZK/regelrecht-corpus) | Dutch law | YAML | Engine EUPL-1.2 |
| [nl-law-rocq](https://github.com/grootstebozewolf/nl-law-rocq) | Dutch income tax and parts of the Civil Code | Rocq | EUPL-1.2 |
| [SARA](https://nlp.jhu.edu/law/sara/) | US federal tax provisions | Prolog | See site |
| [DAPRECO knowledge base](https://github.com/dapreco/daprecokb) | GDPR | LegalRuleML | None stated |
| [GDPR in Akoma Ntoso and LegalRuleML](https://github.com/grantcv1/eu-gdpr-2016-679) | GDPR | Akoma Ntoso, LegalRuleML | MIT |
| [uk-proved-rules](https://github.com/James-AdaptIntel/uk-proved-rules) ([site](https://provedrules.com/)) | Eight UK rules, among them copyright duration, the Carer's Allowance earnings limit, card and loan purchase claims, payment scam reimbursement and motor finance redress; claims proved by machine, with no specialist review of the readings yet (as its README says) | Bend 2, rechecked in Lean | MIT |
| [Axeyum rules as code](https://axeyum.com/rules-as-code) | 18 USC §1030 | Rules and SMT | Apache-2.0 |
| [Accord template library](https://github.com/accordproject/cicero-template-library) | Contract clauses | Accord | Apache-2.0 |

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
