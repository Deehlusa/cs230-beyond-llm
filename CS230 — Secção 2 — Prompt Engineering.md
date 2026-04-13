---
tags:
  - ia/aprendizado
  - ia/prompt-engineering
  - ia/llm
  - cs230
date_created: 2026-04-14
date_updated: 2026-04-14
sources:
  - "[[raw/youtube — CS230 Deep Learning — Kian Katanforoosh — Beyond LLM]]"
type: wiki
links:
  - "[[CS230 — Beyond LLM (Kian Katanforoosh)]]"
  - "[[CS230 — Secção 1 — Por que Augmentar LLMs]]"
  - "[[CS230 — Secção 3 — Fine-tuning]]"
  - "[[Prompt Engineering — Princípios e Recursos]]"
---

# CS230 — Secção 2 — Prompt Engineering

> *"A engenharia de prompts não é uma cura — é uma competência que todos os engenheiros de IA devem ter."*
> — Kian Katanforoosh

Prompt Engineering é a **primeira e mais importante** técnica de augmentação de LLMs. Antes de considerar RAG, fine-tuning ou agentes, esgota todas as possibilidades de PE. É de baixo custo, imediato e portátil entre modelos.

> [!note] Recurso Complementar
> Este documento cobre a perspectiva CS230 (o que a aula ensina). Para arquitectura XML avançada, repositórios de referência e padrões de produção, ver [[Prompt Engineering — Princípios e Recursos]].

---

## Por que PE Importa — O Estudo HBS/BCG

Este é um dos argumentos mais fortes da aula para investir em Prompt Engineering.

Um estudo conjunto da Harvard Business School, Wharton e Penn com consultores da BCG dividiu-os em três grupos:

| Grupo | Condição | Desempenho |
| --- | --- | --- |
| **A** | Sem acesso a IA | Baseline |
| **B** | Acesso a GPT-4 | Melhor que A em tarefas dentro da fronteira JAG |
| **C** | GPT-4 + treino em PE | **Melhor que todos os grupos** |

**A descoberta crítica — "Falling asleep at the wheel":**

O grupo B (IA sem treino) em tarefas **fora** da "fronteira JAG" confiou demais na IA e produziu resultados **piores do que sem IA**. O grupo C, com treino em PE, sabia quando usar e quando não usar — e evitou essa armadilha.

> [!important] A Fronteira JAG
> Certas tarefas estão **dentro** da fronteira onde a IA melhora qualidade e velocidade. Outras estão **fora** — a IA não é suficientemente boa e, usada de forma descuidada, piora os resultados.
>
> **Saber onde está a fronteira é uma competência de engenheiro sénior.**

---

## Centauros vs. Ciborgues — Dois Modos de Trabalhar com IA

Kian introduz dois modelos mentais para como os humanos trabalham com LLMs:

### Centauro (meio humano, meio cavalo)

```
Humano define a tarefa
      ↓
Delega totalmente à IA
      ↓
Revê o output
      ↓
Aceita, rejeita ou itera
```

**Ideal para:** Automação de workflows, geração de relatórios, processamento em batch. O humano mantém supervisão mas não co-cria em tempo real.

### Ciborgue (humano aumentado com partes robóticas)

```
Humano e IA trabalham em tempo real
Cada um contribui no que faz melhor
Back-and-forth contínuo
```

**Ideal para:** Desenvolvimento de software, debugging, análise — tarefas onde o contexto evolui e o humano precisa de reagir ao output da IA imediatamente.

> [!tip] Para QA Automation
> Em testes de regressão e relatórios automáticos → **Centauro** (delega e revê)
> Em análise de falhas e debugging → **Ciborgue** (itera em tempo real com o agente)

---

## A Hierarquia das Técnicas de Prompting

Da mais simples à mais poderosa. Começa pelo nível 1 e só sobe quando o nível anterior não chega.

### Nível 1 — Zero-shot

Instrução directa sem exemplos.

```text
"Classifica o sentimento deste texto como positivo, negativo ou neutro."
```

**Quando chega:** Tarefas gerais onde o modelo tem contexto suficiente.
**Quando falha:** Tarefas com calibração específica de domínio, onde o que é "negativo" não é universal.

---

### Nível 2 — Few-shot

Forneces exemplos no prompt para alinhar o modelo ao teu contexto específico.

```text
Classifica o sentimento como positivo, negativo ou neutro.

Exemplos do nosso contexto:
→ "Funciona bem" → Positivo
→ "O produto falhou na segunda semana" → Negativo
→ "Funciona conforme descrito" → Neutro

Classifica: "O produto está ok, mas estava à espera de mais."
```

**Descoberta do estudo Workera:** Few-shot dinâmico — um prompt actualizado com exemplos rotulados por humanos sempre que surgem novos casos — é a alternativa mais eficiente ao fine-tuning para a maioria das empresas.

> [!abstract] Few-shot como "Pseudo Fine-tuning"
> Algumas startups de IA sofisticadas mantêm um prompt actualizado dinamicamente com exemplos aprovados por humanos. Sempre que um novo exemplo é rotulado, é inserido no few-shot. Nenhuma modificação de pesos, actualização instantânea, troca de modelo a qualquer momento.
>
> É basicamente fine-tuning sem o custo e risco do fine-tuning real.

---

### Nível 3 — Chain of Thought (CoT)

Forças o modelo a **externalizar o raciocínio** passo a passo antes de dar a resposta final.

```xml
<instructions>
Aborde esta tarefa passo a passo e não pule nenhuma etapa:

Passo 1: Identifica as três descobertas mais importantes do artigo.
Passo 2: Explica como cada descoberta impacta a política de energia.
Passo 3: Escreve o resumo de 5 tópicos, um por descoberta + implicação.
</instructions>
```

**Por que CoT funciona:**
- O modelo não pode "saltar para a resposta" — é forçado a processar em camadas
- Cada passo é verificável individualmente
- Erros ficam visíveis no processo, não escondidos na conclusão
- Reduz drasticamente alucinações em tarefas que exigem precisão

> [!tip] Self-critique — a extensão mais poderosa do CoT
> Após o modelo gerar um output, pedes-lhe que critique o seu próprio trabalho:
> *"Revê a tua resposta anterior. O que estaria errado ou incompleto? Melhora-a."*
>
> Produz resultados consistentemente melhores em tarefas analíticas, especialmente em resumos e análise de código.

---

### Nível 4 — Prompt Templates com Injecção Dinâmica

Sistemas em produção raramente usam prompts estáticos. Usam **templates** que injectam contexto do utilizador dinamicamente em cada chamada.

```text
[TEMPLATE DE PRODUÇÃO — Workera]

Sistema: Actua como mentor de IA que ajuda [NOME] 
         ([CARGO], nível [NÍVEL] de expertise)
Língua preferida: [IDIOMA]
Objectivo actual do utilizador: [OBJECTIVO]

Contexto de sessão: [HISTÓRICO_RELEVANTE]

Pergunta: [INPUT_DO_UTILIZADOR]
```

> [!example] Exemplo Workera (da aula)
> A plataforma Workera personaliza avaliações por utilizador. O mesmo template base serve para:
> - Jane (Product Manager, EUA, inglês, nível intermédio)
> - Joe (Engenheiro de Software, Brasil, português, nível avançado)
>
> O modelo recebe contexto suficiente para calibrar tom, vocabulário e profundidade da resposta automaticamente.

---

## Prompt Chaining — Separar Tarefas Complexas

Kian dedica tempo especial a esta técnica porque é onde a maioria dos autodidatas erra.

### O Problema do Prompt Único Complexo

```text
[Prompt único]
"Lê esta avaliação do cliente, reconhece a preocupação,
 explica o problema, oferece uma resolução, mantém tom profissional."
```

Parece razoável. Quando falha, não sabes em qual das quatro instruções está o problema. É impossível de depurar isoladamente.

### A Solução: Cadeia de Prompts Independentes

```text
Prompt 1: "Identifica as principais preocupações nesta avaliação."
          → Output: ["entrega atrasada", "embalagem danificada"]

Prompt 2: "Com base nestas preocupações, esboça uma resposta profissional
           que reconheça, explique e resolva cada ponto."
          → Output: [esboço estruturado]

Prompt 3: "Converte este esboço num email voltado ao cliente,
           mantendo o vocabulário da nossa empresa."
          → Output: [email final]
```

**Por que é melhor:**
- Testável: cada prompt pode ser avaliado independentemente
- Depurável: sabes exactamente onde está o problema quando falha
- Optimizável: podes melhorar um passo sem afeitar os outros
- Mensurável: qualidade de outputs intermédios é visível

> [!example] Insight Workera (da aula)
> *"Talvez o esboço seja exactamente o que quero que o LLM faça, mas a tradução para email não é boa. Então sei que o terceiro prompt é onde obtenho mais ganhos."*

**Custo de latência:** Prompt Chaining adiciona latência — cada prompt é uma chamada ao modelo. Para sistemas em tempo real, equilibrar qualidade vs. velocidade.

---

## Regra de Kian: Esgota PE Antes de Tudo

> [!important] A Hierarquia de Decisão
> Antes de considerar RAG, fine-tuning ou agentes, percorre esta lista:
>
> 1. ✅ Zero-shot com bom prompt — chega?
> 2. ✅ Few-shot com exemplos do domínio — chega?
> 3. ✅ CoT com decomposição de passos — chega?
> 4. ✅ Template com contexto dinâmico — chega?
> 5. ✅ Prompt Chaining para tarefas complexas — chega?
>
> Só depois de esgotar estas 5 opções consideras RAG ou fine-tuning.

**Descoberta → Implicação → Aplicação:**
- **Descoberta:** Treino em PE melhora desempenho acima de simplesmente ter acesso à IA (estudo BCG)
- **Implicação:** PE é a competência de maior ROI para um engenheiro de IA — antes de qualquer infra
- **Aplicação:** Para QA Automation, um prompt bem estruturado com CoT reduz alucinações em relatórios de Playwright. Ver [[Prompt Engineering — Princípios e Recursos]] para arquitectura XML e repositórios de referência.

---

## Connections

- [[CS230 — Beyond LLM (Kian Katanforoosh)]] — documento principal da aula
- [[CS230 — Secção 1 — Por que Augmentar LLMs]] — as limitações que PE resolve
- [[CS230 — Secção 3 — Fine-tuning]] — o que vem depois de esgotar PE
- [[Prompt Engineering — Princípios e Recursos]] — arquitectura XML, CoT avançado, 3 repositórios da indústria

---

## Source References

- Aula CS230 Deep Learning — Kian Katanforoosh, Stanford University (2024)
- Estudo BCG/HBS/Wharton/Penn — impacto de PE no desempenho de consultores (2023)
- Wei et al. (2023) — "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
