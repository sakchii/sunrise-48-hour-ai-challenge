# sunrise-48-hour-ai-challenge
 🏥 48-Hour AI Feasibility &amp; Risk Audit for Sunrise Multispeciality Hospital (Ludhiana) — LLM Benchmarking, Prompt Engineering, Dialysis Financial Modeling &amp; CEO Briefing
# 🏥 The 48-Hour AI Challenge at Sunrise Hospital

### An Evidence-Based Prompt Engineering & AI Risk Audit

A practical healthcare management project conducted from the perspective of a **Management Trainee at Sunrise Multispeciality Hospital, Ludhiana**, addressed to **CEO Dr. Kavita Bedi**.

This project evaluates how Generative AI tools — **ChatGPT, Google Gemini, and Anthropic Claude** — can support hospital operations, patient communication, complaint management, and financial decision-making.

Across four missions, the project explores how effective prompt engineering improves AI-generated outputs while identifying the clinical, operational, and financial risks of relying on unchecked AI responses.

---

## 📂 Repository Contents

| File | Description |
|---|---|
| 📊 `Sunrise_Hospital_AI_Diary_Completed.xlsx` | Main AI audit workbook covering Missions 1–4, prompt comparisons, AI responses, error analysis, complaint classification, dialysis financial calculations, and occupancy sensitivity analysis. |
| 📄 `Note_to_Dr_Kavita_Bedi.docx` | One-page executive briefing note summarising the AI audit findings, major errors, and final dialysis investment recommendation. |

---

## 🎯 Project Overview: The Four Missions

### 🔍 Mission 1: The Trust Test — AI Citation Verification

**Objective:** Evaluate ChatGPT, Gemini, and Claude on their ability to identify published Indian studies on dialysis patient outcomes.

**What was tested:**
- Accuracy of research paper titles and author names.
- Publication year and journal details.
- DOI and reference verification.
- Relevance and reliability of the studies provided.

**Key Findings:**

| AI Tool | Score | Audit Observation |
|---|---:|---|
| 🟢 Google Gemini | 5/5 | Provided recent Indian dialysis studies with verified publication details and useful clinical information. |
| 🟡 ChatGPT | 4/5 | Identified genuine studies but included broken link text and inconsistencies in online-first versus print publication years. |
| 🟠 Claude | 3/5 | Was transparent about uncertainty but relied on older research and omitted important DOI details. |

**Key Learning:** AI-generated academic references should always be checked against reliable research databases such as PubMed and Google Scholar. A confident-looking citation is not automatically a verified citation.

---

### 📝 Mission 2: The Patient Letter — Zero-Shot & R-T-C-F-C Prompting

**Objective:** Generate clear pre-surgery fasting instructions in English and Punjabi (Gurmukhi) for Sunrise Hospital patients.

**Prompting techniques:**
- Zero-shot prompting using a simple one-line instruction.
- Structured prompting using the **R-T-C-F-C framework**.

**R-T-C-F-C Framework:**

| Element | Meaning |
|---|---|
| 🎭 Role | Define the AI's role. |
| 🎯 Task | Explain exactly what it must do. |
| 🏥 Context | Provide the hospital and patient situation. |
| 📋 Format | Specify the required output structure. |
| ⚠️ Constraints | Set safety, length, and language requirements. |

**Key Findings:**

- The basic prompt received **3/5**.
- The structured R-T-C-F-C prompt received **5/5**.
- The improved prompt produced a more organised, concise, and patient-friendly bilingual handout.
- Hospital-specific fasting instructions distinguished the **6-hour solid-food cutoff** from the **2-hour plain-water window**.
- Medication instructions reminded patients to check with their treating doctor before changing regular medicines.

**Risk Identified:** The English version included a chewing-gum warning that was omitted from the Punjabi translation.

**Key Learning:** In healthcare communication, clarity and translation consistency are safety requirements, not just writing preferences. All patient instructions must receive clinical approval before distribution.

---

### 🗂️ Mission 3: The Complaint Pile — Zero-Shot vs. Few-Shot Prompting

**Objective:** Classify 10 patient complaints into five hospital departments:

- 💳 Billing
- ⏳ Waiting time
- 🗣️ Staff behaviour
- 🧹 Cleanliness
- 🩺 Clinical care

**What was tested:**

1. Zero-shot prompting without providing examples.
2. Few-shot prompting with three solved examples.

**Accuracy Comparison:**

| Metric | Zero-Shot | Few-Shot |
|---|---:|---:|
| Correct classifications | 9/10 | 10/10 |
| Accuracy | 90% | 100% |
| Score | 3/5 | 5/5 |

**🚨 The Confusing Case — Complaint #9**

> "The receptionist was very polite but the cashless approval took 7 hours, so discharge was delayed."

- **Zero-shot result:** Waiting time ❌
- **Few-shot result:** Billing ✅
- **Correct category:** Billing

The AI initially focused on the phrase "7 hours" instead of identifying the underlying issue: delayed cashless/TPA billing approval.

Adding three solved examples helped the AI recognise the root cause rather than simply matching keywords.

**Key Learning:** Few-shot prompting can improve classification accuracy by demonstrating how hospital-specific cases should be categorised.

---

### 💰 Mission 4: The Dialysis Decision — Financial Feasibility & AI Risk Audit

**Objective:** Evaluate the financial feasibility of establishing a **10-machine dialysis unit** at Sunrise Multispeciality Hospital.

#### 1. Financial assumptions

| Parameter | Assumption |
|---|---:|
| Dialysis machines | 10 |
| Sessions per machine per day | 3 |
| Working days per month | 26 |
| Average billing per session | ₹2,500 |
| Variable cost | 45% |
| Fixed monthly cost | ₹6,00,000 |
| Initial setup cost (CapEx) | ₹1.50 crore |

#### 2. Financial comparison

| Financial Metric | Base Case (70%) | Twist Case (55%) |
|---|---:|---:|
| Monthly sessions | 546 | 429 |
| Monthly revenue | ₹13,65,000 | ₹10,72,500 |
| Variable cost | ₹6,14,250 | ₹4,82,625 |
| Contribution margin | ₹7,50,750 | ₹5,89,875 |
| Fixed monthly cost | ₹6,00,000 | ₹6,00,000 |
| **Net profit / (loss)** | **+₹1,50,750** | **−₹10,125** |

#### 3. Break-even and payback analysis

- Break-even volume: approximately **437 sessions per month**.
- Break-even occupancy: approximately **55.94%**.
- Base-case payback period: **99.50 months (8.29 years)**.
- At 55% occupancy, the unit incurs a monthly loss of **₹10,125**.

#### 4. Critical AI calculation errors caught

**❌ Error 1: Ten-times payback calculation mistake**

ChatGPT calculated the setup-cost payback as:

- Incorrect: 995.02 months (82.92 years).
- Correct: 99.50 months (8.29 years).

This error could have led to an incorrect rejection of the dialysis project.

**❌ Error 2: Contribution margin subtraction mistake**

At an assumed PM-JAY package rate of ₹1,500:

- Variable cost per session: ₹1,125.
- Incorrect contribution: ₹825.
- Correct contribution: **₹375**.

**Key Learning:** AI-generated financial calculations must be independently checked in Excel or Google Sheets. Even a small arithmetic error can significantly change an investment recommendation.

---

## 🩺 Final Executive Verdict: GO WITH CONDITIONS

The financial model supports a conditional Go decision rather than an immediate full-scale investment.

The main concern is whether Sunrise Hospital can maintain sufficient patient volume in the presence of:

- 🏥 Free dialysis services under PMNDP at a nearby district hospital.
- 💳 Lower reimbursement under AB PM-JAY compared with the assumed average billing rate.
- 📉 Potential occupancy falling to 55%, resulting in a monthly loss.

### Recommended management actions

1. **Secure patient volume:** Confirm Punjab SHA / AB PM-JAY package viability and establish corporate TPA or institutional tie-ups to support occupancy above 60% (468+ sessions per month).
2. **Phase capital investment:** Consider beginning with 6–8 machines and expanding after utilisation stabilises.
3. **Validate financial assumptions:** Independently verify package rates, variable costs, fixed expenses, and projected demand before approving the investment.

**Final Recommendation:** Proceed only when patient volume and reimbursement viability are sufficiently established. Avoid installing all 10 machines immediately based on optimistic self-pay assumptions alone.

---

## 🛠️ Frameworks, Tools & Technologies

| Area | Tools / Techniques |
|---|---|
| 🤖 AI platforms | ChatGPT, Google Gemini, Claude |
| ✍️ Prompt engineering | Zero-Shot Prompting, Few-Shot Prompting, R-T-C-F-C Framework, Chain-of-Thought Prompting |
| 📊 Financial analysis | Microsoft Excel, Google Sheets |
| 🔬 Research verification | PubMed, Google Scholar |
| 🏥 Healthcare context | PMNDP, AB PM-JAY, hospital patient-relations workflows |

---

## 💡 Key Project Learnings

- Prompt quality directly influences the usefulness of AI-generated outputs.
- Few-shot examples can improve the accuracy of hospital complaint classification.
- Clinical communication requires clear instructions and consistent translations.
- Research citations must be independently verified.
- Financial calculations should never be accepted without numerical cross-checking.
- Human oversight remains essential when AI is used in healthcare management.

---

## 🎓 Project Outcome

The 48-Hour AI Challenge demonstrates that Generative AI can be a valuable support tool for healthcare management when used with structured prompts, domain-specific context, and independent verification.

**The central takeaway: AI can assist hospital decision-making, but accountability must always remain with human professionals.**

---

*Prepared as a healthcare management and prompt engineering project for Sunrise Multispeciality Hospital, Ludhiana.*
