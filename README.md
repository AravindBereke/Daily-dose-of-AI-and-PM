<div align="center">

# 🧠 Daily Dose of AI & PM

### Your personal AI mentor: one focused lesson a day, from fundamentals to leadership.

<p>
  <img alt="Lessons" src="https://img.shields.io/badge/lessons-10%20%7C%2015%20%7C%2030%20min-blueviolet?style=for-the-badge">
  <img alt="Tracks" src="https://img.shields.io/badge/tracks-AI%20Engineering%20%7C%20Product%20Mgmt-0a7ea4?style=for-the-badge">
  <img alt="Based on roadmap.sh" src="https://img.shields.io/badge/based%20on-roadmap.sh-ff9f1c?style=for-the-badge">
</p>
<p>
  <img alt="Works with ChatGPT" src="https://img.shields.io/badge/works%20with-ChatGPT-10a37f?logo=openai&logoColor=white">
  <img alt="Works with Claude" src="https://img.shields.io/badge/works%20with-Claude-d97757?logo=anthropic&logoColor=white">
  <img alt="Works with any chat LLM" src="https://img.shields.io/badge/works%20with-any%20chat%20LLM-24292f">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
</p>

**Copy a prompt → paste it into your AI assistant → learn something new on every study day.**

[🚀 Get started](#-getting-started) •
[📚 Tracks](#-choose-your-track) •
[⚙️ How it works](#%EF%B8%8F-how-it-works) •
[⌨️ Commands](#%EF%B8%8F-commands) •
[🛡️ Notes](#%EF%B8%8F-good-to-know)

</div>

---

## ✨ Why this exists

Most "learn X" prompts give you a wall of text and forget you by tomorrow. These master prompts turn an assistant into a **mentor that builds on what you already know**:

| | |
|---|---|
| 🎯 **Diagnostic first** | Day 0 quiz and a personalized syllabus, so it skips what you already know |
| 🔁 **Answer before you see the solution** | Each lesson runs over two turns. You answer first, then get feedback |
| 🧾 **Progress you can carry over** | A Progress Log at the end of each lesson keeps continuity across chats |
| 🏗️ **One running project** | Every concept adds to a single realistic enterprise project or case study |
| 🧪 **Weekly checkpoints** | The last study day of each week is a review, an assessment and a gap analysis |
| 🎛️ **Your schedule** | You choose the lesson time, study days and lesson length (10, 15 or 30 min) |
| 🗣️ **A mentor that pushes back** | It challenges your answers instead of agreeing with them |

---

## 📚 Choose your track

<table>
<tr>
<td width="50%" valign="top">

### 🤖 AI Engineering
**From LLM fundamentals to production AI systems.**

🛠️ **Project:** build a *ServiceNow Incident Intelligence Assistant* step by step, from a simple summarizer to a production-ready AI architecture with agents.

📍 Roadmap: [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)

👉 **[Open the prompt](prompts/ai-engineering.md)**

</td>
<td width="50%" valign="top">

### 📈 Product Management
**From PM fundamentals to Principal PM and Director judgment.**

🏢 **Case study:** run an *Enterprise ServiceNow Platform Transformation*, covering discovery, strategy, roadmaps, stakeholders and executive reviews.

📍 Roadmap: [roadmap.sh/product-manager](https://roadmap.sh/product-manager)

👉 **[Open the prompt](prompts/product-management.md)**

</td>
</tr>
</table>

<details>
<summary><b>🗺️ AI Engineering curriculum (5 phases)</b></summary>

<br>

| Phase | Focus | Highlights |
|:-:|---|---|
| 1️⃣ | **Foundations** | LLM APIs, tokens, prompting, context engineering, structured outputs, evals, prompt injection |
| 2️⃣ | **Models & Infrastructure** | Open-weight models, Hugging Face, Ollama, GPUs and VRAM, quantization, caching |
| 3️⃣ | **Embeddings & RAG** | Vector DBs (Chroma, FAISS, Qdrant, pgvector), chunking, advanced RAG, retrieval evals |
| 4️⃣ | **Agents & Orchestration** | Tool calling, ReAct, LangGraph, MCP, multi-agent systems, human-in-the-loop |
| 5️⃣ | **Advanced & Production** | Fine-tuning/LoRA, observability, LLMOps, security, cost and latency optimization |

**Project milestones:**

```mermaid
flowchart LR
    A[📝 Summarizer] --> B[🧱 Structured output] --> C[🧪 Evals] --> D[🛡️ Guardrails]
    D --> E[🔢 Embeddings] --> F[🔎 Semantic search] --> G[📚 RAG]
    G --> H[🤖 Agents + tools] --> I[✅ Human approval] --> J[📊 Observability] --> K[🚀 Production]
```

</details>

<details>
<summary><b>🗺️ Product Management curriculum (12 phases)</b></summary>

<br>

| # | Phase | # | Phase |
|:-:|---|:-:|---|
| 1 | 🧩 PM Foundations | 7 | 📊 Metrics & Data |
| 2 | 🔍 Discovery & Problem Identification | 8 | 🤝 Stakeholders & Influence |
| 3 | ♟️ Strategy & Strategic Thinking | 9 | 💰 Business & Commercial PM |
| 4 | 🗓️ Planning & Roadmapping | 10 | 📣 Go-to-Market & Growth |
| 5 | 🎨 Design & UX | 11 | 🏗️ Platform & Enterprise PM |
| 6 | ⚙️ Development & Delivery | 12 | 👑 Advanced Product Leadership |

**Career lens on every lesson:**

```mermaid
flowchart LR
    PM[Product Manager] --> SPM[Senior PM] --> PPM[Principal PM] --> DIR[Director of PM]
```

</details>

---

## ⚙️ How it works

```mermaid
flowchart TD
    S([📋 Paste prompt]) --> D0[🎯 Day 0: settings + diagnostic + syllabus]
    D0 --> T1[📖 Turn 1: lesson, scenario, exercise, questions]
    T1 --> YOU{{✍️ You answer}}
    YOU --> T2[💬 Turn 2: feedback, answers, takeaways]
    T2 --> LOG[🧾 Progress Log]
    LOG -->|next study day| T1
    LOG -->|last study day of the week| W[🧪 Weekly review + assessment]
    W --> T1
```

### 🎛️ You choose the schedule

| Setting | Options | Default |
|---|---|---|
| ⏰ **Lesson time** | Any time, in your timezone | 8:30 AM |
| 📅 **Study days** | Every day, Mon–Fri, or any days you choose | Every day |
| ⏱️ **Lesson length** | 10, 15, or 30 minutes | 15 min |

| Length | Best for | What you get |
|---|---|---|
| ⚡ **10 min** | Busy days, keeping a streak | Core ideas, short code, one quick scenario |
| ☕ **15 min** *(default)* | Most people | All core sections, focused code, full scenario |
| 🔬 **30 min** *(max)* | Weekends, hands-on deep dives | Every section, fuller code, interactive explorations |

> [!NOTE]
> Lengths are converted into word limits the mentor follows. Lessons are capped at 30 minutes; a bigger topic is split across two lessons instead. Type `deeper` to expand a single lesson.

---

## 🚀 Getting started

> [!TIP]
> Use an assistant with **projects** (such as ChatGPT Projects or Claude Projects) and upload the prompt as a project file, so it stays available in every new chat.

> [!CAUTION]
> The prompts are long: about 16,000 characters for AI Engineering and 26,000 for Product Management. That is more than many custom-instruction fields allow, including custom GPT instructions. **Paste the prompt as your first message or upload it as a file** rather than putting it in an instructions box.

1. **Pick a track** and open its prompt file.
2. **Personalize** it: fill in the `{{...}}` placeholders in **Section 0 — My Settings**, such as timezone, lesson time, study days, lesson length and experience. Blank ones are asked on Day 0; optional ones fall back to sensible defaults.
3. **Paste** the whole prompt into a new chat (or upload it) and complete the **Day 0** intake.
4. **Type `next`** on each study day. If your assistant supports scheduled tasks, ask it to schedule the lesson at your chosen time.
5. **Save the Progress Log** after each lesson.
6. **Start a fresh chat every week** by pasting the prompt and then your latest log. Long chats make the mentor drift from the format.

<details>
<summary><b>🧾 What a Progress Log looks like</b></summary>

```text
PROGRESS LOG — AI Engineering
Settings: Asia/Kolkata | 8:30 AM | Mon–Fri | 15 min | Azure OpenAI | USD 10
Current: Day 19 | Phase 2 — Models & Infrastructure
Syllabus changes: skipped AI vs ML basics; compressed Hugging Face
Completed phases: Phase 1 (Days 1–16) — avg 1.7/2 — gaps: tokenization edge cases
This phase: Day 17 Open-weight models ✔ 2/2, Day 18 Hugging Face ✘ skipped
Open knowledge gaps: tokenization edge cases (Day 3 Q2)
Project state: Milestone 5 — guardrails and prompt-injection defences
Next lesson: Day 20 — Ollama and local model execution
```

Finished phases shrink to one line each, so the log stays short even after months. The "Syllabus changes" line lets a new chat continue your personalized plan.

</details>

<details>
<summary><b>💬 Example session</b></summary>

```text
You:     <paste prompt>
Mentor:  Day 0 — a few questions about your background + 6 diagnostic questions...
You:     <answers>
Mentor:  Proposed syllabus (Days 1–30)... Approve?
You:     Approved. next
Mentor:  Day 1 — <topic> ... Knowledge check: Q1 ..., Q2 ... Reply with your answers.
You:     Q1: B, Q2: A. Assignment: <my attempt>
Mentor:  Feedback ... Key takeaways ... Next: Day 2 — <topic>
         PROGRESS LOG — ... (save this)
```

</details>

---

## ⌨️ Commands

| Command | What it does |
|---|---|
| `next` | ▶️ Start the next lesson |
| `status` | 📊 Show the current Progress Log |
| `revise <topic>` | 🔁 Short revision of a past topic |
| `deeper` | 🔬 Expand only the current lesson to 30 min |
| `set <setting> <value>` | 🎛️ Change a setting, e.g. `set length 10`, `set time 7:00 PM`, `set days Mon–Fri` |
| `skip` | ⏭️ Skip the questions and see the answers |
| `review` | 🧪 Run the weekly review now |
| `syllabus` | 🗺️ Show the remaining syllabus |
| `pause` / `resume` | ⏸️ Pause or resume the program |

---

## 🛡️ Good to know

> [!IMPORTANT]
> **Use made-up data only.** The prompts tell the mentor to use fictional, clearly labelled data. Never paste real company records, credentials or personal data.

> [!WARNING]
> **AI changes fast.** The AI Engineering prompt asks the mentor to state library versions and flag possibly outdated information, but always check against official documentation.

> [!NOTE]
> **Make it yours.** Change the enterprise domain in Section 0 (for example banking, healthcare or retail) to get examples from your own field.

---

<div align="center">

### 📁 Repository structure

</div>

```text
Daily-dose-of-AI-and-PM/
├── 📄 README.md
├── ⚖️ LICENSE
└── 📂 prompts/
    ├── 🤖 ai-engineering.md        # AI Engineering mentor prompt
    └── 📈 product-management.md    # Product Management mentor prompt
```

## 📜 License

[MIT](LICENSE): free to use, adapt and share. Please keep the copyright notice.

<div align="center">

---

**⭐ If this helps you learn, star the repo and share it with someone who's learning too.**

<sub>Built with curiosity • Inspired by <a href="https://roadmap.sh">roadmap.sh</a></sub>

</div>
