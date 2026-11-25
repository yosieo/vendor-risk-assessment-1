<div align="center">

<img src="banner.svg" alt="Third-Party Risk Assessment: a guided vendor risk assessment that anyone finds easy to complete with the right information, and auditors can trust" width="100%"/>

![Third-party risk](https://img.shields.io/badge/THIRD--PARTY-RISK-7c3aed?style=for-the-badge&labelColor=555)
![Regulatory compliance](https://img.shields.io/badge/REGULATORY-COMPLIANCE-3b82f6?style=for-the-badge&labelColor=555)
![AI-assisted development](https://img.shields.io/badge/AI--ASSISTED-DEVELOPMENT-16a34a?style=for-the-badge&labelColor=555)
![Fintech Nordics](https://img.shields.io/badge/FINTECH-NORDICS-f59e0b?style=for-the-badge&labelColor=555)

</div>

---

## 📌 Summary

I turned a Nordic fintech's third-party risk app into a **guided assessment that someone with no IT or legal background can complete from start to finish**. Each finished assessment also serves as evidence for **DORA**, the **EBA outsourcing guidelines**, **GDPR** and the company's **New Product Approval Process (NPAP)**.

| | Before | After |
| --- | --- | --- |
| 📝&nbsp;Form | One long form, every question shown | 5 quick starter questions, then only the questions that apply |
| 🗣️&nbsp;Language | Legal and technical | Plain language, with "Where can I find this information?" |
| 🚦&nbsp;Gaps | Hard to spot | Red, amber or green, each with an owner |
| 📎&nbsp;Evidence | Scattered | Linked to each answer and its legal reference |

---

## 🎯 The challenge

As a credit market company (*kreditmarknadsbolag*) supervised by **Finansinspektionen**, the company must show that every vendor has been checked against several rulebooks at once, and each asks for something different.

<p align="center"><img src="diagram-rulebooks.svg" alt="The four rulebooks a new vendor is checked against: DORA, EBA, GDPR and NPAP" width="80%"/></p>

Legal and InfoSec had different forms for EBA, GDPR, DORA and NPAP, and most of them held all their checks in one long form. In practice:

- 😕 Requesters are rarely IT or legal experts, so they struggled, and filling in the assessment risked being delayed.
- 📚 Everyone saw every question, even ones that did not apply, and thought they still had to answer all of them.
- ❓ There was no simple way to see the gaps, who should fix them, or whether the assessment was ready for sign-off.

---

## 🏁 Goals

| # | Goal | What it means |
| --- | --- | --- |
| 1 | 🙋 **Anyone can finish it** | One topic per screen, in plain language, no help needed |
| 2 | ✂️ **Only relevant questions** | A few starter questions decide which rulebooks apply |
| 3 | 📂 **Audit-ready evidence** | Every answer links to its legal reference and can carry proof |
| 4 | 🚦 **Clear next steps** | Gaps in red, amber or green, each with an owner and a path to sign-off |
| 5 | 🗺️ **Provable coverage** | A view shows which requirements the questions cover, and which they miss |
| 6 | 🧱 **Nothing breaks** | Existing data, flags, roles, sign-off rules and AI tools keep working |

---

## 🧭 How it works

### The requester's journey

<p align="center"><img src="diagram-journey.svg" alt="The requester's journey from starter questions to sign-off" width="100%"/></p>

### Starter questions: only ask what matters

Five quick questions switch each rulebook on or off. A low-risk vendor skips most of the work.

<p align="center"><img src="diagram-starter-questions.svg" alt="Five starter questions decide which rulebooks apply" width="100%"/></p>

> 💡 A **"Not sure"** answer keeps the rulebook switched on. It is safer to include a check than to skip it on a guess.

### Every question, the same simple shape

Each question has **"Where can I find this information?"**, a folded **"Why we ask"** with the legal reference, an **evidence upload** and **notes**. The answer decides the colour:

<p align="center"><img src="diagram-answers.svg" alt="Yes means met, No means a gap, Not sure means a flag" width="72%"/></p>

### Result page and hand-offs

The result page shows **red, amber or green per area and overall**, groups gaps by **who acts** (Legal, InfoSec or the DPO), and gives each a next step. The requester can **hand a question to a named person**, who gets a notification and sees what is waiting for them. TPRA admins get a **sign-off checklist** and a **downloadable report** to save as PDF.

### Coverage view

Maps every DORA, EBA, GDPR and NPAP requirement to the questions that satisfy it, and highlights anything not covered.

---

### 📝 The question review

Alongside step 1, I **rewrote all 94 questions in plain language** and put them in a review sheet. Each shows its rulebook, legal reference and reason. The sheet flagged **16 groups of possible overlap**. Merging them cut the list from **94 to 38 questions**, and all **89 requirements** are still answered, because one question can now cover several rulebooks at once.

<p align="center"><img src="one-question-many-requirements.png" alt="One question, many requirements: 94 questions cut to 38, still covering all 89 requirements across DORA (37), EBA (22), GDPR (20) and NPAP (10), with room for future rulebooks such as the EU AI Act, EU Data Act, Consumer Credit Directive and anti-money laundering" width="85%"/></p>

<p align="center"><i>Each arm is a rulebook, and each dot is a question that answers one of its requirements. The grey arms are rulebooks that could be added later.</i></p>

<div align="center">

| 94 → 38 | 89 | 16 | 5 | 4 |
| :---: | :---: | :---: | :---: | :---: |
| questions before → now | requirements covered | overlap groups merged | starter questions | rulebooks covered |

</div>

---

## ⚖️ Decisions made along the way

| Topic | Choice | Why |
| --- | --- | --- |
| 🟠&nbsp;"Not&nbsp;sure"&nbsp;answers | Amber, and the rulebook stays on | Safer to include a check than to skip it on a guess |
| 🤝&nbsp;Hand&#8209;offs | The requester picks a named person | Clear ownership and someone to chase |
| 🧑‍⚖️&nbsp;Who&nbsp;are&nbsp;admins | An in-app list to start; a formal company access role at launch | Fast to start; the formal role gives an audit trail |
| 🗂️&nbsp;Existing&nbsp;data | Kept as is; old assessments open in the new wizard | No migration risk, no lost evidence |
| 📄&nbsp;Detailed&nbsp;view | Kept beside the wizard, with folding sections | Experts still get the full form on one page |
| 🔴&nbsp;Gaps&nbsp;and&nbsp;sign&#8209;off | Red gaps don't block sign-off; the admin sets conditions or recommends against | Matches how risk is accepted in practice |

---

## 💡 What I learned

> **Rewriting into plain language is challenging.**
> Turning a DORA article into one clear question means first understanding what it really asks. Each rewrite was a small compliance exercise.

> **The rulebooks overlap more than they seem.**
> DORA, EBA and GDPR often ask the same thing in different words: where data is kept, subcontractors, audit rights. Side by side, 94 questions revealed 16 overlap groups, and merging them left just 38.

> **A few starter questions save the most time.**
> Five well-chosen questions remove most of the irrelevant work for a low-risk vendor.

> **"Not sure" is a real answer.**
> Letting people say it, and routing it to the right expert, gives better data than forcing a guess.

> **Build small, test early.**
> Previewing each step caught problems early, such as an old preview showing instead of the new one.

> **Keep what already works.**
> Protecting existing assessments and sign-off rules mattered more than a clean rebuild.

---

## 🧰 Skills demonstrated

<p align="center"><img src="diagram-skills.svg" alt="Skills demonstrated, grouped into Compliance, Design and Delivery" width="100%"/></p>

| Skill | Where it shows |
| --- | --- |
| 📜 Regulatory knowledge | Mapping DORA and its RTS, EBA/GL/2019/02, GDPR and NPAP to concrete questions |
| 🎚️ Risk-based thinking | Starter questions scaled to the vendor's criticality; red, amber and green gaps |
| 🏛️ Governance design | Admin roles, hand-off ownership and sign-off rules |
| ✍️ Plain-language writing | 94 questions rewritten for non-experts |
| 🧩 Process and service design | One topic per screen, save and continue, hand-offs, path to sign-off |
| 📋 Product ownership | Goals, four testable steps, decisions, reviewing each preview |
| 🤖 Working with AI tools | Building a production app with Claude Code without being a developer |

---

## ✅ Next steps

- [ ] **Versioning:** keep track of changes to an assessment over time.
- [ ] **Yearly review:** a way to re-assess each vendor every year.
