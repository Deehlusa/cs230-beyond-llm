# 🤖 CS230: Beyond LLM — Augmenting Large Language Models

> **Master AI Augmentation Techniques.** Learn from Stanford's CS230 Deep Learning course how to build production AI systems that work.

---

## 🎯 What This Is

A comprehensive educational guide to **augmenting Large Language Models** in production systems. Based on Stanford University's **CS230 Deep Learning** course (Kian Katanforoosh), this repository covers the complete spectrum of techniques needed to move from "I have access to an LLM" to "I can build reliable AI products."

This is not a tutorial on training models. This is about **maximizing what current LLMs can do**, using a structured hierarchy of techniques with clear decision frameworks.

**Perfect for:**
- 🧪 QA Engineers building AI-driven testing pipelines
- 🤖 AI Automation specialists orchestrating complex workflows
- 🔬 Engineers transitioning into AI/ML roles
- 📊 Product teams implementing LLM-powered features
- 🎓 Learners studying AI pragmatism over hype

---

## 📚 The 6 Core Sections

### 1️⃣ **[Secção 1 — Por que Augmentar LLMs](./CS230%20—%20Secção%201%20—%20Por%20que%20Augmentar%20LLMs.md)**
> Why LLMs need augmentation — the three structural limitations.

**Key Concepts:**
- LLM Control Problem: Why models are difficult to control reliably
- Domain-Specific Performance Gap: Why general models underperform in specialized contexts
- The "Needle in Haystack" Problem: Context window limitations and attention degradation

**Practical Insight:** This section establishes the "JAG frontier"—understanding where LLMs help vs. where they hurt—a core competency for senior engineers.

---

### 2️⃣ **[Secção 2 — Prompt Engineering](./CS230%20—%20Secção%202%20—%20Prompt%20Engineering.md)**
> The first and most important augmentation technique. Exhaustively master prompt engineering before considering RAG or fine-tuning.

**Techniques Covered:**
- **Zero-shot vs. Few-shot:** When examples matter
- **Chain of Thought (CoT):** Forcing models to reason step-by-step
- **Prompt Templates:** Dynamic context injection for production systems
- **Prompt Chaining:** Decomposing complex tasks into testable stages

**Industry Study:** The HBS/BCG/Wharton research showing that prompt engineering training outperforms raw LLM access by 10x+ in professional contexts.

**For QA Automation:** A well-structured prompt with CoT dramatically reduces hallucinations in test reports and assertions.

---

### 3️⃣ **[Secção 3 — Fine-tuning](./CS230%20—%20Secção%203%20—%20Fine-tuning.md)**
> When to fine-tune, when to avoid it, and the Slack case study that proves most teams don't need it.

**Decision Framework:**
- ✅ When fine-tuning makes sense (domain-specific patterns)
- ❌ When it fails (social reasoning, ethical guardrails)
- 🎯 Alternatives: Few-shot pseudo fine-tuning, dynamic prompt injection

**Case Study:** Ross Lazarovitz's analysis of Slack's fine-tuning attempt—how a model learned the *wrong* patterns despite careful preparation.

---

### 4️⃣ **[Secção 4 — RAG (Retrieval-Augmented Generation)](./CS230%20—%20Secção%204%20—%20RAG.md)**
> Grounding LLM responses in verified external knowledge.

**Core Concepts:**
- Vanilla RAG architecture and when it's appropriate
- Chunking strategies: document vs. chapter vs. paragraph levels
- Vector embeddings: dimensionality trade-offs (information loss vs. latency)
- Advanced techniques: HyDE (Hypothetical Document Embeddings)

**Production Insight:** RAG isn't just about accuracy—it's about **auditability**. Every answer can be traced to a source document.

---

### 5️⃣ **[Secção 5 — Agentic AI Workflows](./CS230%20—%20Secção%205%20—%20Agentic%20AI%20Workflows.md)**
> Building autonomous systems where LLMs take actions, not just generate text.

**Components:**
- Prompts and behavioral specifications
- Context management (working vs. archive memory)
- Tool systems and MCP (Model Context Protocol)
- Autonomy spectrum: hardcoded → semi-autonomous → fully autonomous

**McKinsey Case Study:** Credit memo automation reducing analyst time from 4 hours to 1 hour (20-60% efficiency gains).

---

### 6️⃣ **[Secção 6 — Evals + Multi-agent Systems](./CS230%20—%20Secção%206%20—%20Evals%20+%20Multi-agent.md)**
> Measuring what matters and orchestrating multiple specialized agents.

**Key Topics:**
- Evaluation dimensions: component vs. end-to-end, objective vs. subjective
- LLM-as-Judge for subjective metrics
- Multi-agent architectures for complex workflows
- Determinism vs. fuzzy paradigm shift

---

## 🚀 How to Use This Repository

### For Learning
1. Start with **Secção 1** to understand the problem space
2. Progress linearly through Sections 2–6
3. Each section links to complementary resources for deeper dives

### For Implementation
- Use the decision frameworks in **Secção 1** to scope your problem
- Apply the **Secção 2** techniques immediately (highest ROI)
- Consider **Secção 3–4** for domain-specific challenges
- Implement **Secção 5** for multi-step automation
- Deploy **Secção 6** evaluation strategies for production monitoring

### For Reference
- Every section has "Connections" links to related concepts
- "Source References" cite original research and case studies
- Code patterns and practical examples throughout

---

## 📖 Key Insights

### **The PE Hierarchy** (from Kian Katanforoosh)
Before considering RAG, fine-tuning, or agents—**exhaust these 5 levels**:

1. ✅ **Zero-shot** with a clear prompt → Works?
2. ✅ **Few-shot** with domain examples → Works?
3. ✅ **Chain of Thought** with step-by-step reasoning → Works?
4. ✅ **Templates** with dynamic context injection → Works?
5. ✅ **Prompt Chaining** for complex multi-step tasks → Works?

Only then consider RAG, fine-tuning, or agentic systems.

### **The JAG Frontier**
> *"Know where the frontier is. Some tasks are inside (AI helps). Some are outside (AI hurts). Saber onde está a fronteira é uma competência de engenheiro sénior."*

Senior engineers develop an intuition for when to apply AI and when to apply human judgment.

---

## 🎓 About This Content

**Source:** Stanford University CS230 — Deep Learning course  
**Instructor:** Kian Katanforoosh  
**Academic Year:** 2024  

This repository compiles course lecture transcripts, case studies, and research findings into structured educational modules. Content is organized for **practitioners**, not academics—every section connects to production scenarios and decision-making frameworks.

**Curriculum Path:** Why Augmentation → Prompt Engineering → Fine-tuning → RAG → Agentic Workflows → Evaluation

---

## 🛠️ For QA Automation & AI Orchestration

If you're building **QA automation pipelines** or **AI orchestration systems**:

### Quick Start Path
- Read **Secção 1** (30 min) — understand what LLMs can and can't do
- Read **Secção 2** (60 min) — master prompt engineering for test report generation
- Implement **Prompt Chaining** for: parse logs → identify bugs → generate recommendations
- Apply **Secção 6** evaluation techniques to validate test quality

### Example: LLM-Based Test Failure Analysis
```
Prompt Chaining pipeline:
  Step 1: Parse test failure logs (extract key facts)
  Step 2: Chain of Thought (analyze root causes)
  Step 3: Generate actionable insights (recommendations)
  Step 4: Format as test report
  
→ Evaluate with LLM-as-Judge against human QA assessments
```

---

## 📚 Complementary Resources

For deeper exploration beyond CS230:

- **Prompt Engineering Principles** — Advanced XML architecture, industry repositories (fabric, anthropic-cookbook)
- **RAG vs. Long Context** — The 2024 debate on information retrieval strategies
- **LLM Wiki v2** — Knowledge management patterns for enterprise AI systems
- **Agentic Automation** — MCP protocol, tool orchestration, hierarchical memory

---

## 💡 Philosophy

> *"Augmenting LLMs is not about distrusting the model—it's about recognizing structural limitations and designing systems that compensate. A senior AI engineer knows exactly where the model baseline reaches and where it needs help."*

This repository embodies that philosophy: **pragmatic, tested, production-focused**.

---

## 📋 Structure

```
├── CS230 — Secção 1 — Por que Augmentar LLMs.md       (3 limitations, JAG frontier)
├── CS230 — Secção 2 — Prompt Engineering.md           (hierarchy, CoT, chaining)
├── CS230 — Secção 3 — Fine-tuning.md                  (when/when-not, case study)
├── CS230 — Secção 4 — RAG.md                          (vanilla RAG, chunking, HyDE)
├── CS230 — Secção 5 — Agentic AI Workflows.md         (autonomy, MCP, memory)
├── CS230 — Secção 6 — Evals + Multi-agent.md          (evaluation, multi-agent arch)
├── README.md                                           (this file)
└── LICENSE                                             (CC-BY-4.0)
```

---

## 🤝 Attribution & Licensing

This content synthesizes lecture material from **Stanford CS230** taught by **Kian Katanforoosh**. Original course available at [cs.stanford.edu](https://cs.stanford.edu).

**License:** [Creative Commons Attribution 4.0 (CC-BY-4.0)](./LICENSE)

You are free to:
- ✅ Share, adapt, and build upon this content
- ✅ Use in commercial and educational settings

With the condition:
- 📋 Attribution: Credit Kian Katanforoosh (Stanford CS230) and this repository

---

## 🚀 Next Steps

1. **Clone this repository** and explore the 6 sections
2. **Apply the PE hierarchy** to your next LLM integration
3. **Use the decision frameworks** to scope augmentation techniques
4. **Implement a Prompt Chaining pipeline** for your domain
5. **Evaluate with LLM-as-Judge** for quality assurance

---

## 📞 Questions & Contributions

This is an educational repository focused on **clarity, precision, and pragmatism**.

**Questions?** Review the "Source References" in each section—they link to original research and industry examples.

**Feedback?** This content is living documentation. As you apply these techniques, consider documenting what worked in your context.

---

## 🎯 For Career Transition

If you're transitioning into **QA Automation** and **AI Orchestration** roles:

- This curriculum provides the **conceptual foundation** for production AI systems
- Each section pairs theory with **practical decision frameworks**
- Case studies show how senior engineers apply these principles
- The "JAG frontier" thinking helps you develop the intuition of experienced practitioners

Start with Sections 1–2, then apply them immediately to real projects. The learning compounds when theory meets practice.

---

**Last Updated:** April 2026  
**Course Reference:** Stanford CS230 Deep Learning (Kian Katanforoosh, 2024)  
**Repository Focus:** Production AI Augmentation Techniques

---

### 🌟 Key Takeaway

> You don't need to train models. You need to know **how to augment them intelligently**.

Master this curriculum and you'll understand what every AI engineering team struggles with on day one: when to use what technique, and why generic LLM access isn't enough for production.

*Welcome to the frontier.*
