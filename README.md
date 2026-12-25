# DPIA tool

A guided Data Protection Impact Assessment (DPIA) in one HTML file. It takes you through 17 steps, checks your answers for gaps and contradictions, and exports the result to Word, Excel, PDF and other formats.

It runs in the browser, with nothing to install and no server. It makes no network requests.

> This tool supports a DPIA. It is not legal advice. Have a data protection officer, privacy officer or lawyer review the result.

## What is a DPIA?

A data protection impact assessment is a structured way to work out how a project could harm the people whose personal data it uses, and to reduce that harm before the project starts. The term comes from Article 35 of the GDPR. Canadian laws call a similar process a privacy impact assessment (PIA).

**An example.** A gym plans to replace membership cards with fingerprint entry, to stop card sharing. The DPIA finds that a photo shown to staff at the door does the same job. It also finds that a leaked fingerprint cannot be changed. The gym keeps its cards, adds the photo check, and never collects fingerprints.

**Risk means risk to people**, not to the organisation: discrimination, fraud, financial loss, damage to reputation, or loss of control over their data (Recital 75). A breach is only one cause. A system that works as designed can also do harm.

**It is required** when processing is likely to result in a high risk to people (Art. 35(1)). The GDPR names three cases (Art. 35(3)):

- automated evaluation or profiling that leads to decisions with legal or similarly significant effects
- large-scale use of special category data, such as health data, or of criminal conviction data
- large-scale systematic monitoring of a public area

Regulators publish lists of other cases.

**It must contain** at least four things (Art. 35(7)):

| Element | The question behind it |
|---|---|
| Description of the processing and its purposes | What are we doing, with whose data, and why? |
| Necessity and proportionality | Do we need this data and this method? |
| Risks to people's rights and freedoms | What could happen to them, how likely is it and how serious? |
| Measures to address the risks | What will we change, and what risk is left? |

**It ends in a decision:** proceed, proceed once conditions are met, consult the supervisory authority because a high risk remains (Art. 36), or stop. It is then reviewed whenever the risk changes (Art. 35(11)).

**It is not** a security assessment, a privacy notice or a certificate. Finishing one does not make the processing lawful.

The full guide covers roles, stages, Canadian rules, common mistakes and common questions. Read it in [what-is-a-dpia.md](what-is-a-dpia.md), or choose **What is a DPIA?** in the tool.

## Quick start

1. Download `index.html` and open it in a browser. It has been tested in Chromium only, not in Firefox or Safari.
2. To see a finished assessment first, choose **Open a finished example**.
3. For your own, pick a starting point, such as a new vendor, an HR system, an AI tool or video surveillance. It adds common risks and questions for you to check. It never fills in ratings or legal conclusions.
4. In step 1, select every law that applies. Only EU GDPR is selected at the start.
5. Work through the steps. Answers save as you type. **Overview** shows progress, high risks, open actions and what to do next.
6. In step 17, clear the items under **Must fix**. Then choose **Export**, and export a backup too.

## Finding your way

| Feature | What it does |
|---|---|
| What is a DPIA? | A plain-language guide that you can print or download as Word |
| Left to do in this step | Lists missing answers. Each link jumps to the question |
| Example | Shows a sample answer under the harder questions |
| Find a question | Searches all questions and compliance items |
| Special topics | Extra questions for AI, children, employees, video surveillance, biometrics, marketing, health and research |
| Data flow | A diagram drawn from your answers |
| Reviewer notes | Comments for each step. They appear in the full report, not in the public summary |
| Glossary | 26 terms in plain language |
| Light or dark | Follows your system until you choose. Printing is always light |

## Laws covered

| Option in step 1 | What it adds |
|---|---|
| EU GDPR | Art. 35(3) cases, the nine European criteria, legal basis, transfers, prior consultation |
| UK GDPR | The ICO high-risk list, UK transfer tools, complaints process, children's design duty |
| Québec (Law 25) | Assessment triggers, the four factors for transfers outside Québec, biometrics, incidents |
| Canada, private sector (PIPEDA) | Consent, breach and cross-border items. PIPEDA has no general duty to do an assessment |
| Canada, federal institution | Treasury Board triggers, submission and publication |
| Ontario public sector | FIPPA triggers now, MFIPPA from 1 January 2027 |
| Alberta public or health sector | POPA and Health Information Act triggers |
| British Columbia public sector | FOIPPA trigger and ministerial directions |

## The steps

1. Set up the assessment
2. Decide if a DPIA is needed
3. Identify who is responsible
4. Describe the processing
5. List the personal data
6. Establish the legal basis
7. Test necessity and proportionality
8. Check compliance measures and rights
9. Answer special-topic questions
10. Assess transfers to other countries
11. Consult people and experts
12. Identify and rate the risks
13. Plan the measures
14. Rate what risk remains
15. Decide and sign off
16. Publish, monitor and review
17. Check and report

The order follows the European Data Protection Board's draft DPIA template (version 1.0, March 2026). If step 2 shows that no assessment is needed, record your reasons and the tool produces a short screening record instead.

## How risk is rated

Each risk gets a likelihood and a severity from 1 to 4, before and after your measures. Severity means harm to people, not to the organisation.

| Severity | 1 Remote | 2 Possible | 3 Likely | 4 Almost certain |
|---|---|---|---|---|
| **4 Severe** | Medium | High | High | High |
| **3 Significant** | Medium | Medium | High | High |
| **2 Limited** | Low | Low | Medium | Medium |
| **1 Minimal** | Low | Low | Low | Medium |

This matrix is the tool's own default. The GDPR does not set one. If a high risk remains under EU or UK GDPR, the tool flags any approval as "Must fix" and points to consulting the supervisory authority (Art. 36). It does not lock the form.

## Your data

- Answers are stored in your browser's local storage, **unencrypted**. Do not use a shared computer.
- Clearing browser data deletes your assessments. Export a JSON backup regularly.
- Moving the file, or using another browser or computer, starts empty. Import a backup to carry on.
- Answers from the original 4-section form carry over once, if you replace the old file in the same location and use the same browser. The old saved copy is kept.

## Exports

| Export | Contents |
|---|---|
| Word (.docx) | Editable report with headings, tables and page numbers |
| PDF | Opens the print window. Choose "Save as PDF" |
| Excel (.xlsx) | Nine sheets: summary, risks, actions, data, purposes, parties, transfers, compliance, open items |
| Web page (.html) and Markdown (.md) | The report as a separate file |
| CSV | The risk register or the action plan |
| Backup (.json) | One assessment, or all of them. The only format that can be imported again |

Word, PDF, web page and Markdown come in three versions: the **full report**, a **public summary**, and a **blank questionnaire** for interviews. The public summary leaves out security detail, staff names and reviewer notes. It repeats what you typed in other answers, so read it before you publish it.

## Changing the tool

Everything is in `index.html`. There is no build step. The script is divided by numbered comments:

| Section | What to change there |
|---|---|
| 1. Reference content | Laws, screening criteria, compliance items, risk matrix, common risks and measures, law notes, sources |
| 1b. Special topics | Topic questions, starting points, example answers, glossary |
| 1c. Guide | The text of "What is a DPIA?" |
| 2. The steps | Questions, help text and which answers are needed |
| 4. Rules | Screening results and the contradiction checks |
| 6. Report | Report layout and all exports |

- Keep existing ids (such as `projectName` or `c4`) when you edit wording. Saved assessments depend on them.
- After you recheck the law, update `CHECKED` and the law notes in section 1. The tool warns users once that date is more than six months old.

## Keeping the law current

Last checked **25 December 2026**. Recheck these first:

- the final version of the EDPB template
- the EU Digital Omnibus proposal on the GDPR (the separate AI Act change is already law)
- Canada's Bill C-36
- the appeal on the EU-US Data Privacy Framework (C-703/25 P)
- the ICO's DPIA guidance, which is under review

Some references rest on secondary sources. [review-notes.md](review-notes.md) lists which.

## Files

| File | Purpose |
|---|---|
| `index.html` | The tool |
| `what-is-a-dpia.md`, `.docx` | The guide as separate files. If you edit it in the tool, download it again |
| `review-notes.md` | Problems found in the original, limits of the legal check, and testing |
| `README.md` | This file |
