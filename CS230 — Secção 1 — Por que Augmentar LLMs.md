---
tags:
  - ia/aprendizado
  - ia/llm
  - cs230
date_created: 2026-04-14
date_updated: 2026-04-14
sources:
  - "[[raw/youtube — CS230 Deep Learning — Kian Katanforoosh — Beyond LLM]]"
type: wiki
links:
  - "[[CS230 — Beyond LLM (Kian Katanforoosh)]]"
  - "[[CS230 — Secção 2 — Prompt Engineering]]"
  - "[[RAG vs Long Context]]"
---

# CS230 — Secção 1 — Por que Augmentar LLMs?

> *"Há duas formas de melhorar um sistema com LLMs: melhorar o modelo base — ou maximizar o que o modelo atual consegue fazer. Esta aula foca no segundo eixo."*
> — Kian Katanforoosh

Esta secção estabelece o **porquê** antes do **como**. Antes de aprender Prompt Engineering, RAG ou Agentes, precisas de entender as limitações fundamentais que tornam estas técnicas necessárias.

---

## A Premissa da Aula

Kian abre com uma pergunta simples: por que razão um LLM de última geração ainda precisa de ser aumentado?

A resposta tem três dimensões. Não são bugs — são limitações estruturais do paradigma actual de treino de modelos.

---

## Limitação 1 — LLMs São Difíceis de Controlar

### O que aconteceu na Microsoft (2016)

A Microsoft lançou um chatbot no Twitter chamado Tay. Em menos de 16 horas, os utilizadores manipularam o modelo através das suas respostas e o bot tornou-se racista e ofensivo. A Microsoft teve de o desligar.

Este não é um problema resolvido. Em 2023, o debate entre Elon Musk (Grok) e Sam Altman (OpenAI) sobre se os modelos são "máquinas de propaganda de esquerda ou direita" demonstra que mesmo as melhores equipas do mundo têm dificuldade em controlar o comportamento dos LLMs.

> [!warning] Implicação para QA Automation
> Sistemas LLM em produção precisam de guardrails explícitos. Um LLM sem restrições é um risco de reputação e conformidade.
>
> **Aplicação directa:** Ao construir um pipeline de QA com LLMs, adiciona sempre um prompt de sistema com restrições claras: `nunca inventes erros`, `apenas reporta o que está nos logs`, `se não tiveres dados suficientes, diz que não sabes`.

### Por que é difícil de controlar?

Os modelos são treinados em enormes corpora de texto da internet — que contêm todos os vieses, erros e padrões problemáticos da escrita humana. O modelo aprende esses padrões juntamente com o conhecimento útil.

**Descoberta → Implicação → Aplicação:**
- **Descoberta:** LLMs absorvem padrões de comportamento dos dados de treino, incluindo os indesejáveis
- **Implicação:** Não podes confiar cegamente no output de um LLM sem restrições — mesmo em tarefas simples
- **Aplicação:** Toda a aula é sobre técnicas que adicionam controlo: PE define o comportamento, RAG limita o conhecimento a fontes verificáveis, Evals medem o desvio

---

## Limitação 2 — Desempenho Abaixo do Esperado em Tarefas Específicas

### O problema da calibração de domínio

Um LLM geral aprende padrões gerais. Mas tarefas do mundo real têm contextos muito específicos que o modelo não conhece.

Exemplos da aula:

| Tarefa | Por que o modelo base falha |
| --- | --- |
| Classificar reviews como positivo/negativo numa empresa de biotecnologia | O que é "negativo" nesta indústria pode ser "neutro" noutra com NPS mais alto |
| Diagnóstico médico especializado | Terminologia ultra-específica ausente nos dados de treino |
| Documentação jurídica | Requer precisão de cada palavra; o estilo geral não chega |
| Relatórios de segurança | Padrões de linguagem que não existem nos dados de treino |

> [!example] O Problema da Calibração (da aula)
> Uma empresa de biotecnologia pede ao LLM para classificar reviews de utilizadores. Uma review que diz "funciona, mas poderia ser melhor" pode ser classificada como neutra pelo modelo base. Mas no contexto dessa empresa — onde o benchmark da indústria é baixo — essa review é positiva. O modelo não sabe isso.

**Descoberta → Implicação → Aplicação:**
- **Descoberta:** O modelo base aprende padrões gerais, não os padrões específicos do teu domínio
- **Implicação:** Para tarefas de domínio (QA, medicina, direito, finanças), o modelo base sozinho produz resultados inconsistentes
- **Aplicação:** Few-shot prompting, RAG com documentos de domínio, e fine-tuning (apenas quando necessário) são as ferramentas para calibrar o modelo ao teu contexto

---

## Limitação 3 — Janelas de Contexto Limitadas

### Os números actuais (2024)

- Claude 3.5 Sonnet: 200.000 tokens ≈ 2 livros de texto
- Gemini 1.5 Pro: 1.000.000 tokens ≈ 10 livros de texto
- GPT-4o: 128.000 tokens ≈ 1 livro de texto

Parecem grandes. Mas não são suficientes para:
- A base de documentos completa de uma empresa (milhões de páginas)
- Um repositório de código grande (centenas de ficheiros)
- Histórico completo de atendimento ao cliente

### O Problema da "Agulha no Palheiro"

> [!abstract] Needle in a Haystack
> Mesmo quando o facto está no contexto, os modelos têm dificuldade em encontrá-lo se estiver rodeado de muito texto irrelevante.
>
> Experiência clássica: inserir uma frase específica algures no meio da Bíblia e pedir ao LLM para a encontrar. O modelo falha — mesmo que tecnicamente o texto esteja no contexto.

O mecanismo de atenção degrada à medida que o contexto cresce. A informação no meio de um contexto muito longo é "esquecida" de forma efectiva.

### O que isso implica

Para gestão de conhecimento corporativo — perguntar ao LLM sobre todos os documentos da empresa — **um LLM standalone não chega**. Precisas de RAG para seleccionar os documentos relevantes antes de passá-los ao modelo.

> [!tip] Para aprofundar
> O debate entre RAG e Long Context foi um dos mais importantes de 2024. Ver [[RAG vs Long Context]] — o argumento de Yao Fu e a resposta da indústria.

**Descoberta → Implicação → Aplicação:**
- **Descoberta:** Atenção degrada em contextos longos; modelos "esquecem" factos específicos
- **Implicação:** Não podes carregar 10.000 documentos para o contexto e esperar respostas precisas
- **Aplicação:** RAG selecciona os documentos relevantes antes de passar ao LLM. Long Context processa documentos individuais na íntegra. Os dois complementam-se.

---

## A Hierarquia de Soluções

Estas três limitações são o que justifica todo o resto da aula. Cada secção seguinte resolve uma ou mais delas:

```
Limitação 1 (Controlo)
    → Secção 2: Prompt Engineering — instrui com precisão
    → Secção 6: Evals — mede e corrige desvios

Limitação 2 (Domínio específico)
    → Secção 2: Few-shot — exemplos alinham o modelo
    → Secção 3: Fine-tuning — quando PE não chega
    → Secção 4: RAG — conhecimento externo verificável

Limitação 3 (Contexto)
    → Secção 4: RAG — selecciona antes de injectar
    → Secção 5: Agentic — memória hierárquica (working + archive)
```

> [!success] O Insight Central da Secção 1
> Aumentar LLMs não é sobre desconfiar do modelo — é sobre reconhecer as suas limitações estruturais e desenhar sistemas que as compensem. **Um engenheiro de IA sénior sabe exactamente onde o modelo base chega e onde precisa de ajuda.**

---

## Connections

- [[CS230 — Beyond LLM (Kian Katanforoosh)]] — documento principal da aula
- [[CS230 — Secção 2 — Prompt Engineering]] — primeira solução: instruir com precisão
- [[CS230 — Secção 4 — RAG]] — solução para limitação 2 e 3
- [[RAG vs Long Context]] — debate aprofundado sobre a limitação 3

---

## Source References

- Aula CS230 Deep Learning — Kian Katanforoosh, Stanford University (2024)
- Caso Microsoft Tay — Twitter bot incident (2016)
