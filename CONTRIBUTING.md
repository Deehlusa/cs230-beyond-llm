# Contributing to CS230: Beyond LLM

Thank you for your interest in contributing to this educational resource!

## 📖 Purpose

This repository preserves and organizes **Stanford CS230 Deep Learning** course materials, specifically the **LLM Augmentation** curriculum taught by Kian Katanforoosh. It's designed as an **educational reference** for practitioners learning production AI engineering.

## ✏️ Types of Contributions

### 📝 Documentation & Clarifications
- Fixing typos or grammatical errors
- Clarifying explanations with better examples
- Adding cross-references between sections
- Improving code block formatting

### 🔗 External References
- Adding links to original research papers cited in lectures
- Including timestamps to relevant lecture segments
- Pointing to open-source implementations of techniques
- Case studies demonstrating techniques in production

### 🐛 Corrections
- Factual errors in summaries
- Outdated information (with date context)
- Broken links or references

### 💡 Practical Examples
- Mini code examples showing prompt chaining
- RAG implementation walkthroughs
- Evaluation frameworks for production scenarios
- Real-world problem decompositions

## ❌ What NOT to Contribute

- **New course content** — This repository captures Stanford CS230 specifically, not general AI knowledge
- **Commercial tutorials** — Avoid linking to paid courses or paywalled content
- **Opinions on model rankings** — Keep focus on concepts, not "which model is best"
- **Unverified claims** — All claims should reference lecture content or published research
- **Course recordings or copyrighted material** — Respect Stanford's IP

## 🔄 Contribution Workflow

### 1. Fork & Branch
```bash
git clone https://github.com/yourusername/cs230-beyond-llm.git
cd cs230-beyond-llm
git checkout -b improve/section-2-clarity
```

### 2. Make Changes
- Edit files in place
- Preserve Markdown formatting
- Keep section structure intact
- Update timestamps/dates if referencing current information

### 3. Test Readability
- Preview in your Markdown viewer
- Check links work correctly
- Verify code blocks render properly

### 4. Commit with Context
```bash
git commit -m "docs: clarify prompt chaining example in Secção 2

- Added step-by-step walkthrough of decomposing complex tasks
- Included production latency considerations
- References Workera case study from lecture"
```

### 5. Create Pull Request
- Link to any external references you're adding
- Explain why the change improves clarity/accuracy
- Reference the relevant section

## 📋 Contribution Guidelines

### Writing Style
- Keep explanations **clear and direct**
- Use **Portuguese (PT-BR)** for primary content
- Translate key concepts **English ↔ Portuguese**
- Preserve academic tone while being accessible

### Citations & Attribution
When adding references:
```markdown
> [!cite]
> **Source:** Aula CS230, Secção 2, timestamp 23:45
> **Research:** [Author Name](URL) — "Paper Title" (Year)
```

### Formatting
- Use `## Heading ##` for section breaks
- Use `> [!note]` for callouts
- Use `**bold**` for emphasis
- Use `[[wikilinks]]` for internal references (becomes `[text](url)` on GitHub)

### Code Examples
Always include language tags:
```python
# ✅ Good
def translate_text(text: str) -> str:
    pass

# ❌ Not marked
def translate_text(text: str) -> str:
    pass
```

## 🎯 Prioritized Improvements

Looking for ideas? These areas would most benefit from contributions:

### High Impact
- [ ] Add timestamps to lecture references
- [ ] Link to original research papers for each section
- [ ] Create a "Quick Reference" card for the PE hierarchy
- [ ] Develop a decision tree for when to use each technique

### Medium Impact
- [ ] Expand case study walkthroughs
- [ ] Add Python code examples for each major concept
- [ ] Create a glossary of key terms
- [ ] Develop comparison charts (RAG vs. Long Context, etc.)

### Nice-to-Have
- [ ] Add related podcast episodes or talks
- [ ] Create visual diagrams for workflows
- [ ] Develop study questions for each section
- [ ] Build an index of concepts by technique

## ❓ Questions?

If you have questions about appropriate contributions:
1. Open an **Issue** describing your idea
2. Reference the relevant section
3. Explain how it supports the educational goal

## 📜 License & Attribution

When you contribute, you agree that:
- Your contributions are licensed under **CC-BY-4.0**
- You grant credit to **Kian Katanforoosh** and **Stanford University**
- The repository maintains **educational, non-commercial focus**

---

## 🙏 Thank You!

Contributors who help clarify these materials make them more valuable for the next engineer discovering production AI engineering.

**Let's build better documentation together.**

---

Last Updated: April 2026
