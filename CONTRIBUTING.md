# Contributing

If you are formalizing a body of law, building a tool that does, or publishing a corpus of legal text, add it here.

- [Encoding a body of law](#encoding-a-body-of-law): how to do it, if you have not yet
- [How to add or correct an entry](#how-to-add-or-correct-an-entry)

## Encoding a body of law

Want to do for your country's law what people have been doing for [the United States](https://lexifina.com/blog/logical-errors-in-us-law) and [Canada](https://github.com/richardsondx/lean-canadian-law)?
We suggest doing two encodings, because they answer different questions.

| | Structure, in Lean | Meaning, in L4 |
|---|---|---|
| Answers | Does every cross-reference point at something that exists? | Must I? Am I entitled to? How much, and by when? |
| Good first target | A whole statute book | One Act, or one part of one |
| The work | Mostly scripts | Reading every provision |

Either language can be used for either job: lean-us-law, for instance, explains [how to use its Lean theory of sound law on another country's rules](https://github.com/lexifina/lean-us-law/blob/main/Logic/README.md#using-the-theory-for-another-body-of-law).
The table shows the two paths where we can point you at something to copy.
(L4 is Legalese's language, and Legalese maintains this list.)

### 1. Get the text

- Start from an official source and read its terms of use.
  Several are listed under [official sources](README.md#official-sources).
- Or start from one of [Lexifina's per-country repositories](https://github.com/lexifina/global-law), and check each one's terms.
- Write down which edition you used, and its date.
- Commons keeps a copy of the source text beside each encoding.
  If the terms do not allow copying it, leave the text out and say so in your pull request.

### 2. Encode the structure, in Lean

Copy a pipeline that is already public:

| Jurisdiction | Start here |
|---|---|
| United States | [lean-us-law: how to reproduce it](https://github.com/lexifina/lean-us-law/blob/main/REPRODUCE.md) |
| Canada | [lean-canadian-law: how to reproduce it](https://github.com/richardsondx/lean-canadian-law/blob/main/REPRODUCE.md) |
| Indonesia | [hukum-id-lean](https://github.com/thoriqakbar0/hukum-id-lean), which also says level by level what it does not claim |

Read what your checks flag before you count it.
A reference that looks dead is often one your script misread.
lean-canadian-law's [corrections](https://github.com/richardsondx/lean-canadian-law/blob/main/CORRECTIONS.md) show how much this can matter: its proved dead references went from 2,854 to 132, after it found that most of the old ones pointed somewhere real.

### 3. Encode the meaning, in L4

[L4 Commons](https://github.com/legalese/commons) is where the encodings are collected, and it has a [contributor's guide](https://github.com/legalese/commons#contributors-guide-add-your-countrys-law).
In short, open [Claude Code](https://claude.com/claude-code), which needs a paid Claude account, and install the L4 plugin:

```
/plugin marketplace add legalese/l4-plugin
/plugin install l4-computational-law@legalese
```

If the second command fails with `Permission denied (publickey)`, your computer has no SSH key set up with GitHub.
Run this once in a terminal, then try again:

```
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

Then ask for the whole job, naming your law:

> Encode the Interpretation Act of Malaysia for the L4 Commons, solo, with the `encoding-a-subject` skill, from the seat of the individual the law applies to, and finish with a pull request to legalese/commons.

Have ready a GitHub account, the [GitHub command line](https://cli.github.com/) signed in with `gh auth login`, and your own fork of commons (`gh repo fork legalese/commons`).
A copy of that fork takes about 1.5 GB of disk.

The skill is meant to install the L4 compiler, gather the official text, encode it with citations, test it and open a pull request from your fork.
It also recommends having a fresh session test the encoding independently; if you skip that, say so in your pull request.
Nobody outside our team has taken that route yet, so expect rough edges and please [tell us where it breaks](https://github.com/legalese/commons/issues).
(Parts of the skill still call the repository `canon`, its old name.)

The compiler installer covers Apple-silicon Macs and x86-64 Linux.
On Windows you install the compiler by hand.
On Windows and on Intel Macs, one of the skill's final checks cannot be run, so say that in your pull request.

Two things to check before you send it:

- **Whose questions it answers.**
  Commons writes each encoding from a [seat](https://github.com/legalese/commons/blob/main/docs/ENCODING-GUIDE.md#2-whose-seat): a person such as the tenant, the employee or the applicant, and what they would ask.
  Each such question is marked `@export`, with an `@desc` saying what it asks.
- **Where the text can be read two ways.**
  Do not quietly pick one.
  Record both readings, say which you took, and add an example whose answer differs between them.

Parts of that repository's longer guide are written for our own team.
If a step needs access you do not have, skip it and say so in your pull request.

### 4. List it here

[Add a row](#how-to-add-or-correct-an-entry) for your work, in either or both languages.
Do it once your pull request to commons is merged, so that your link works.
An L4 encoding goes in the [Other languages and methods](README.md#other-languages-and-methods) table.

### If you find faults in the law

An encoding turns up oddities quickly, and most of them do not matter.
Before you report one:

- **Name who would be treated differently, and on which facts.**
  A gap that nobody can fall into is a curiosity.
- **Look for a reason the drafting is deliberate,** including the amendment that wrote the words.
- **Say how you found it:** a script, a proof, a test, or someone reading.
  A proof shows that the rules as you wrote them have the flaw, not that you wrote them correctly.
- **Date it, and name the version** of the law and of the code you used.
- **Tell those who can fix it first:** see [responsible disclosure](README.md#responsible-disclosure-for-legal-bug-hunts).

## How to add or correct an entry

1. Fork this repository.
2. Edit [README.md](README.md): add one row to the table where your work belongs.
3. Open a pull request.
   One entry per pull request keeps review quick.

If you are not sure where something fits, open an issue and describe it.

## What a row needs

The tables differ, so fill the columns of the table you are adding to.
Where a column below is missing from that table, you need not add it.

| Column | What to write |
|---|---|
| Name and link | A public page that anyone can open |
| What it covers | The jurisdiction and body of law, or what the tool does |
| Form | The language or format, for example Lean, Catala, OpenFisca, DMN, L4 |
| Level | For a formalization, one of the three below |
| Terms | The licence, or "none stated" |

## The three levels

- **Structure:** sections, numbering and cross-references.
  It can say whether a cited provision exists.
- **Decisions and arithmetic:** rules that compute an answer or an amount.
- **Obligations over time:** parties, duties, deadlines and breach.

An entry may claim more than one.
Claim a level only where the published files do that.
A duty or permission stored as a sentence of text, with a label, is structure.

## House rules

- Describe your work in plain words.
  Leave out rankings, comparisons and marketing.
- If you report faults found in legislation, say how many you checked by hand, who checked them, and how many held up.
- Say if you are connected to the entry you are adding.
- Link to legal text; do not copy it into this repository.
- Authors may ask for their entry to be corrected or removed.

## Who maintains this

Legalese, which also appears in these tables.
We hold our own entries to the same rules.
