---
tags:
  - ia/aprendizado
  - ia/llm
  - ia/agentes
  - ia/rag
  - ia/prompt-engineering
  - qa-automation
  - carreira
date_created: 2026-04-13
date_updated: 2026-04-13
sources:
  - "[[raw/youtube — CS230 Deep Learning — Kian Katanforoosh — Beyond LLM]]"
type: wiki
links:
  - "[[RAG vs Long Context]]"
  - "[[Prompt Engineering — Princípios e Recursos]]"
  - "[[Guia — RAG, Long Context e Memória para Iniciantes em IA]]"
---

# CS230 — Beyond LLM (Kian Katanforoosh)

Aula prática de Stanford CS230 Deep Learning sobre como maximizar o desempenho de LLMs além do modelo base. Kian Katanforoosh, cofundador da Workera e professor de Stanford, apresenta o estado da arte em Prompt Engineering, Fine-tuning, RAG e Agentic Workflows — com exemplos reais de produção.

> [!abstract] Ideia Central
> Há duas formas de melhorar um sistema com LLMs: **melhorar o modelo base** (GPT 3.5 → 4 → 4o) ou **maximizar o que o modelo atual consegue fazer**. Esta aula foca no segundo eixo — e é o mais acessível para engenheiros que não treinam modelos.

---

## Estrutura da Aula — 6 Secções

| #   | Secção                  | Palavras-chave                                   |
| --- | ----------------------- | ------------------------------------------------ |
| 1   | Por que augmentar LLMs? | limitações, janela de contexto, controlo         |
| 2   | Prompt Engineering      | CoT, few-shot, templates, centauros vs ciborgues |
| 3   | Fine-tuning             | quando usar, quando evitar, custo                |
| 4   | RAG                     | embeddings, vector DB, chunking, HyDE            |
| 5   | Agentic AI Workflows    | memória, ferramentas, autonomia                  |
| 6   | Evals + Multi-agent     | determinístico vs fuzzy, LLM como juiz           |

---

## Secção 1 — Por que precisamos de augmentar LLMs?

### As três limitações dos modelos base

**1. LLMs são difíceis de controlar**

Em 2016, a Microsoft lançou um bot no Twitter que aprendeu com usuários e em 16 horas tornou-se um bot racista. O debate Elon Musk vs. Sam Altman sobre se o LLM é "máquina de propaganda de esquerda ou direita" demonstra que mesmo as melhores equipas do mundo — Grok e OpenAI — têm dificuldade em controlar LLMs.

> [!warning] Implicação para QA
> Sistemas LLM em produção precisam de guardrails explícitos. Um LLM sem restrições é um risco de reputação e conformidade. Para QA Automation: **testa o comportamento nos limites, não apenas o caminho feliz.**

**Aplicação:** Ao construir um pipeline de QA com LLMs, adiciona sempre um prompt de sistema com restrições claras (`nunca inventes erros`, `apenas reporta o que está nos logs`).

---

**2. LLMs podem ter desempenho abaixo do esperado na tua tarefa**

Limitações específicas citadas na aula:
- **Lacunas de conhecimento de domínio** — um modelo base falha em diagnóstico médico especializado
- **Sem fontes** — LLMs simples alucinam referências; listam papers falsos
- **Inconsistência de estilo** — direito, medicina, contratos exigem precisão de cada palavra
- **Compreensão de tarefa específica** — classificar sentimento negativo numa indústria onde o NPS médio é baixo exige calibração específica

> [!example] Exemplo da aula
> Uma empresa de biotecnologia precisa classificar reviews como positivo/neutro/negativo. O que é "negativo" para essa empresa pode ser "neutro" numa indústria com NPS mais alto. O modelo base não sabe isso — tens de o alinhar.

**Aplicação:** Para QA Automation, um LLM que classifica bugs como crítico/médio/baixo precisa de exemplos específicos do que cada nível significa no teu contexto. Sem isso, produz classificações inconsistentes.

---

**3. Janelas de contexto limitadas**

- 200.000 tokens ≈ 2 livros de texto
- O mecanismo de atenção degrada em contextos muito grandes
- **Problema "agulha no palheiro"**: inserir um facto específico no meio da Bíblia e pedir ao LLM para o recordar — mesmo que pareça simples, é um problema difícil

> [!tip] Implicação prática
> Para gestão de conhecimento corporativo (perguntar ao LLM sobre todos os documentos da empresa), **um LLM standalone não chega**. Precisas de RAG. Vê [[RAG vs Long Context]] para o debate aprofundado.

**Descoberta → Implicação → Aplicação:**

- **Descoberta:** Atenção degrada em contextos longos, e os modelos "esquecem" factos específicos em corpora grandes
- **Implicação:** Não podes simplesmente carregar 10.000 documentos para o contexto e esperar respostas precisas
- **Aplicação:** Usa RAG para selecionar os documentos relevantes antes de passar ao LLM

---

## Secção 2 — Prompt Engineering

### Por que importa: o estudo HBS/BCG

Um estudo da Harvard Business School, Wharton e Penn com consultores da BCG dividiu-os em três grupos:
1. Sem acesso a IA
2. Com acesso a GPT-4
3. Com acesso a GPT-4 **+ treino em Prompt Engineering**

**Resultados:**
- O grupo treinado em PE foi o **melhor performers** — acima do grupo com acesso sem treino
- Descoberta crítica: **"falling asleep at the wheel"** — o grupo 2 (IA sem treino) em tarefas fora da "fronteira JAG" confiou demais na IA e piorou o desempenho

> [!important] Fronteira JAG
> Certas tarefas estão **dentro** da fronteira onde a IA melhora significativamente a qualidade e velocidade. Outras estão **fora** — a IA não é suficientemente boa e, se usada de forma descuidada, piora os resultados. **Saber onde está a fronteira é uma competência de engenheiro sénior.**

**Centauros vs. Ciborgues:**
- **Centauro** (meio humano, meio cavalo): delega tarefas inteiras à IA, revê o output. Ideal para automação e workflows empresariais.
- **Ciborgue** (humano aumentado com partes robóticas): trabalha em tempo real com o modelo, back-and-forth rápido. Mais comum em desenvolvimento de software.

---

### Hierarquia de técnicas de prompting

**Nível 1 — Zero-shot**
Pedes diretamente sem exemplos. Rápido, mas inconsistente para tarefas com classificações subjetivas.

**Nível 2 — Few-shot**
Forneces exemplos no prompt para alinhar o modelo ao que queres. Para o exemplo de classificação de sentimento:

```xml
Classifica o tom como positivo, negativo ou neutro.

Exemplos:
"O produto é bom" → positivo
"O produto falhou na segunda semana" → negativo
"Funciona conforme descrito" → neutro

Agora classifica: "O produto está ok, mas estava à espera de mais."
```

**Nível 3 — Chain of Thought (CoT)**
Forças o modelo a pensar passo a passo, externalizando o raciocínio. Baseado no paper de 2023 que popularizou a técnica.

```xml
<instructions>
Aborde esta tarefa passo a passo e não pule nenhuma etapa:
Passo 1: Identifique as três descobertas mais importantes.
Passo 2: Explique como cada uma impacta a política de energia renovável.
Passo 3: Escreva o resumo de 5 bullets, um por descoberta + implicação.
</instructions>
```

> [!tip] Reflexão (Self-critique)
> Uma das técnicas mais poderosas: pedir ao modelo para **criticar o seu próprio output** e iterar. Produz resultados consistentemente melhores em tarefas analíticas.

**Nível 4 — Prompt Templates**

Sistemas em produção usam templates que injetam metadados do utilizador dinamicamente:

```text
Sistema: Actua como mentor de IA que ajuda [NOME] ([CARGO], nível [NÍVEL])
Língua preferida: [IDIOMA]
Objectivo atual: [OBJECTIVO]
Pergunta: [INPUT_UTILIZADOR]
```

> [!example] Exemplo Workera
> A plataforma Workera personaliza avaliações por utilizador: injecta nome, cargo, nível e língua preferida no template. O mesmo prompt serve para Jane (Product Manager, EUA, inglês) e Joe (Engenheiro, Brasil, português).

**Descoberta → Implicação → Aplicação:**

- **Descoberta:** A engenharia de prompts não é uma cura ("prompt engineer") — é uma competência que todos os engenheiros de IA devem ter
- **Implicação:** Investir tempo a aprender PE dá retorno imediato em qualidade de output, sem mudar o modelo
- **Aplicação:** Para QA Automation, um prompt bem estruturado com CoT reduz alucinações em relatórios de Playwright. Ver [[Prompt Engineering — Princípios e Recursos]] para arquitectura XML.

---

## Secção 3 — Fine-tuning

### O que é

Fine-tuning é pegar num modelo pré-treinado e re-treiná-lo numa tarefa específica com os teus dados. Modifica os pesos do modelo.

### A posição de Kian: **evita ao máximo**

> *"No Workera, afastamo-nos do fine-tuning o máximo possível. No momento em que estás a afinar o teu modelo, o próximo modelo já saiu e está a bater a tua versão fine-tunada do modelo anterior."*

**Problema central:**
- Fine-tuning demora semanas
- O modelo resultante está preso à versão base que foi afinada
- Um novo GPT, Claude ou Gemini supera o teu modelo fine-tunado em semanas
- Com Prompt Engineering, podes **trocar o modelo base imediatamente** — o código continua a funcionar

**O exemplo do Slack (Ross Lazarovitz, 2023):**
Fine-tuning com mensagens Slack da empresa para o modelo "falar como nós". Resultado: o modelo começou a **agir como as pessoas** (dizer "vou fazer isso de manhã") em vez de seguir instruções. Fine-tuning capturou os padrões sociais das mensagens, não o comportamento de assistente.

### Quando fine-tuning ainda faz sentido

| Cenário                                                    | Justificação                                                           |
| ---------------------------------------------------------- | ---------------------------------------------------------------------- |
| Saídas repetidas de alta precisão                          | Relatórios jurídicos, documentação científica com linguagem específica |
| Linguagem específica de domínio que o LLM geral não domina | Terminologia médica muito especializada, linguagem de contratos        |
| Latência crítica em produção                               | Modelo menor fine-tunado pode ser mais rápido que modelo grande com PE |

**Descoberta → Implicação → Aplicação:**

- **Descoberta:** Fine-tuning tem custo de tempo alto e deprecia rapidamente com novos modelos
- **Implicação:** Para a maioria dos casos de uso empresarial, PE + RAG resolve o problema sem as desvantagens do fine-tuning
- **Aplicação:** Na tua transição de carreira, **domina PE e RAG primeiro**. Fine-tuning é uma competência avançada para casos específicos.

---

## Secção 4 — RAG (Retrieval-Augmented Generation)

> *"É uma pergunta muito comum nas entrevistas de emprego — pede-se que expliques em poucas palavras, como a uma criança de 5 anos, o que é um RAG."*

### O que resolve

| Problema do LLM standalone | Como RAG resolve |
| --- | --- |
| Janela de contexto pequena | Só injeta documentos relevantes, não tudo |
| Lacunas de conhecimento / datas de corte | A tua base de dados está sempre actualizada |
| Alucinações | Fundamenta a resposta em documentos reais |
| Falta de fontes | Podes pedir a página, capítulo e linha exacta |

### Como funciona: o fluxo completo

```text
[Base de Conhecimento: PDFs, docs, APIs]
           ↓
    [Embedding Model]
    (comprime documento em vector)
           ↓
    [Vector Database]
    (Pinecone, Weaviate, pgvector...)
           ↓
         QUERY
    [Utilizador pergunta]
           ↓
    [Embedding da pergunta]
    (mesmo modelo de embedding)
           ↓
    [Busca por distância]
    (cosine similarity, etc.)
           ↓
    [Top-K documentos relevantes]
           ↓
    [Prompt Template]
    "Responde com base nos documentos.
     Se não souberes, diz que não sabes."
           ↓
         [LLM]
           ↓
    Resposta fundamentada + fontes
```

> [!tip] O tradeoff do tamanho do embedding
> Se a representação for muito pequena → perde informação. Se for muito grande → adiciona latência. É um equilíbrio que depende do caso de uso.

### Técnicas avançadas de RAG

**Chunking (Enrolamento)**

Problema: um medicamento tem um papel branco enorme. Um RAG simples não o corta bem.

Solução: Armazena **dois níveis** de embedding:
1. Embedding do documento completo (nível alto)
2. Embedding por capítulo/secção (nível granular)

Ao recuperar, obtens o documento E o capítulo — muito mais preciso.

**HyDE — Hypothetical Document Embeddings**

Problema: A consulta do utilizador ("quais são os efeitos secundários da droga X?") não se parece com os documentos médicos longos na base de dados.

Solução:
1. Gera um documento falso/hipotético que responderia à pergunta
2. Embeds esse documento falso
3. Compara com a vector DB — está muito mais próximo dos documentos reais

> [!example] Exemplo médico
> Utilizador: *"Quais são os efeitos secundários da droga X?"*
> HyDE gera um relatório médico falso de 5 páginas respondendo à pergunta.
> Esse embedding está muito mais próximo dos documentos médicos reais na base de dados do que a pergunta curta do utilizador.

**Descoberta → Implicação → Aplicação:**

- **Descoberta:** RAG simples (vanilla) falha em documentos longos e em perguntas muito diferentes dos documentos
- **Implicação:** Em produção, precisas de chunking adequado e possivelmente HyDE para queries complexas
- **Aplicação:** Para QA Automation, um RAG sobre documentação de produto + casos de teste históricos daria ao LLM contexto para gerar casos de teste mais relevantes. Combinado com [[RAG vs Long Context]], a arquitectura híbrida seria: RAG selecciona os ficheiros de teste relevantes, Long Context processa o ficheiro completo.

---

## Secção 5 — Agentic AI Workflows

Andrew Ng foi um dos primeiros a nomear este padrão. Um agente de IA é um sistema onde o LLM **decide acções**, não apenas gera texto.

### Componentes de um Agente

Usando o exemplo de um **agente de reserva de viagens**:

| Componente | O que faz | Exemplo |
| --- | --- | --- |
| **Prompts** | Define o comportamento e persona | "Actua como agente de viagens prestável" |
| **Working Memory** | Informação de acesso rápido na sessão | Nome do utilizador, destino atual |
| **Archive Memory** | Informação persistente mas de acesso mais lento | Aniversário, preferências de voo |
| **Tools** | APIs que o agente pode chamar | API de voos, hotéis, pagamentos, météo |
| **Resources** | Dados que o agente pode ler | CRM, base de dados de clientes |

> [!tip] Memória Hierárquica
> Não toda a memória precisa de ser rápida. Nome do utilizador → Working Memory (sempre necessário). Aniversário → Archive Memory (raramente necessário). Optimizar a hierarquia reduz latência e custo.

### Espectro de Autonomia

| Nível | Como funciona | Quando usar |
| --- | --- | --- |
| **Hardcoded** | Os passos estão codificados explicitamente | Alta precisão, baixo risco, processo estável |
| **Semi-autônomo** | As ferramentas estão definidas; o agente decide os passos | Fluxo de trabalho conhecido, mas flexível |
| **Totalmente autônomo** | O agente decide passos E pode criar ferramentas | Pesquisa aberta, exploração, prototipagem |

### Paradigma: Determinístico vs. Fuzzy

> *"Na engenharia de software tradicional, construímos código sólido e à prova de bala. Na IA, as empresas que vemos serem mais eficazes são mais confortáveis em deitar código fora — o que tem vantagens em velocidade mas desvantagens em qualidade."*

| Engenharia Tradicional | Engenharia com IA (Fuzzy) |
| --- | --- |
| Output determinístico | Output probabilístico |
| Teste unitário cobre tudo | Precisas de evals e rubricas |
| Bug tem causa raiz clara | Falha pode ser difícil de rastrear |
| Código estável por anos | O próximo modelo muda o comportamento |

**Implicação crítica para QA:** Em sistemas com LLM, não podes confiar apenas em testes unitários. Precisas de **evals** (ver Secção 6).

### Case Study: McKinsey — Memorandos de Risco de Crédito

Processo anterior: 1 a 4 semanas por memorando
1. Gestor de relacionamentos recolhe dados de 15+ fontes
2. Analista de crédito escreve memorando (20+ horas)
3. Loop de feedback → revisões

Processo com agentes Gen-AI:
1. Gestor fornece materiais ao sistema agente
2. Agente divide em sub-tarefas para agentes especializados
3. Cada agente recolhe e analisa dados de fontes específicas
4. Agente gera rascunho do memorando
5. Humanos revêm e dão feedback ao agente

**Resultado:** Redução de 20 a 60% no tempo.

> [!warning] A parte difícil não é a tecnologia
> *"O que sabemos é que isto é óptimo em teoria. Mas agora tentar encaixar isso para 10.000 analistas de crédito... vai levar 10 a 20 anos. A mudança é tão difícil."* — Kian
>
> **Implicação:** Ao construir automação com agentes para a tua empresa, o desafio técnico é 20% do trabalho. Os outros 80% são gestão de mudança, treino e adaptação de processos.

**Descoberta → Implicação → Aplicação:**

- **Descoberta:** Agentes com ferramentas, memória hierárquica e graus de autonomia calibrados reduzem drasticamente tempo em tarefas de knowledge work
- **Implicação:** Para QA Automation, um agente semi-autônomo (ferramentas definidas + passos decididos pelo LLM) pode executar análise de resultados de teste, classificar falhas e gerar relatórios sem intervenção humana
- **Aplicação:** Pensa no teu pipeline Playwright: as ferramentas seriam a CLI do Playwright, a base de dados de resultados históricos e o relatório HTML. O agente decide que passos executar para cada tipo de falha.

---

## Secção 6 — Evals (Avaliações) + Multi-agent

### Por que Evals são críticos

Com sistemas fuzzy (LLM-based), não basta testar se o código corre. Precisas de medir se o **comportamento está correcto**.

### Framework de Evals

**Passo 1 — Análise de erro manual**
Lê 20 interacções de utilizador. Identifica padrões de falha. *"O LLM parece ser muito rude"* — notas isso à mão antes de automatizar.

**Passo 2 — Distingue determinístico de fuzzy**

| Tipo | Exemplo | Como medir |
| --- | --- | --- |
| **Determinístico** | Escolheu o voo mais barato? | Comparação objectiva automática |
| **Fuzzy** | O tom foi adequado? | LLM como juiz com rubrica |

**Passo 3 — LLM como Juiz (para métricas fuzzy)**

1. Cria um conjunto de juízes LLM (GPT-4, Grok, Llama)
2. Define uma rubrica: *"De 1 a 5, quão educado é este agente?"*
3. Corre os três LLMs lado a lado nas mesmas interacções
4. Agrega as pontuações — o modelo X foi mais educado em média

> [!example] Exemplo prático
> Queres comparar dois prompts: "Actua como agente de viagens" vs. "Actua como agente de viagens **prestável**". Corres os dois contra o mesmo conjunto de interacções, dás aos juízes LLM a rubrica de tom/educação, e medes o delta. Uma palavra ("prestável") pode ter impacto mensurável.

**Passo 4 — End-to-end + Human in the loop**
Utilizadores reais avaliam a experiência (1-5). Quando um utilizador dá 1, desce a árvore: o que correu mal? Preços? Tom? Velocidade? Corriges a ferramenta ou o prompt específico.

### Case Study — Agente de Customer Support

**Pedido do PM:** "Constrói um agente para tratar mudanças de morada em encomendas."

**Abordagem correcta (Kian):**
1. **Decomposição de tarefas**: passa um dia com um agente humano de suporte. Mapeia as tarefas reais.
2. **Classifica:** o que é determinístico (verificar se há stock), o que é fuzzy (redigir email de resposta)
3. **Desenha o fluxo:** extrair informação → lookup no DB → verificar política → redigir email → enviar
4. **Define evals** antes de lançar: métricas para cada passo

**Descoberta → Implicação → Aplicação:**

- **Descoberta:** Evals bem desenhadas são o que separa sistemas LLM em produção de sistemas que "parecem funcionar mas falham silenciosamente"
- **Implicação:** Para QA Automation, a ironia é que precisas de QA dos próprios sistemas de QA com LLM. Um agente que classifica bugs pode estar sistematicamente errado numa categoria — sem evals não sabes
- **Aplicação:** Ao construir o teu portfólio de QA Automation com LLM, inclui sempre uma secção de evals. Usa `promptfoo` ou `Weave` (ver [[Prompt Engineering — Princípios e Recursos]]) para automatizar.

---

## Mapa da Aula: Como os 6 Tópicos se Conectam

```text
PROBLEMA: LLM base tem limitações
          │
          ├── Solução 1: Prompt Engineering ──→ controlo imediato, sem custo
          │            (zero-shot → few-shot → CoT → templates)
          │
          ├── Solução 2: Fine-tuning ──────────→ evitar ao máximo
          │            (quando: linguagem específica de domínio)
          │
          ├── Solução 3: RAG ─────────────────→ conhecimento externo + fontes
          │            (vanilla → chunking → HyDE)
          │
          └── Solução 4: Agentic Workflows ───→ automação de processos
                       (prompts + memória + ferramentas + recursos)
                                │
                                └── Evals ──→ mede se funciona de verdade
                                           (determinístico vs fuzzy + LLM juiz)
```

---

## Conclusão para a Tua Transição de Carreira

> [!success] O que levar desta aula
>
> **Para QA Automation + AI Orchestration:**
>
> 1. **Domina Prompt Engineering** antes de qualquer outra coisa. É a competência de maior ROI, imediata, transferível para qualquer stack.
>
> 2. **RAG é o padrão de produção** para qualquer sistema que precise de conhecimento actualizado ou fontes verificáveis. É uma das perguntas mais comuns em entrevistas de AI Engineering.
>
> 3. **Evita fine-tuning no início.** PE + RAG resolve 80% dos casos. Fine-tuning é para quando tens um caso de uso muito específico e estabilizado.
>
> 4. **Agentic Workflows são o futuro do QA.** Um agente semi-autônomo com as ferramentas certas (Playwright CLI, DB de resultados, APIs de reporting) pode executar, analisar e reportar testes sem intervenção humana.
>
> 5. **Evals são a diferença entre um engenheiro júnior e sénior** em AI. Qualquer um monta um agente. Poucos sabem medir se funciona correctamente em produção.
>
> 6. **O desafio não é técnico — é de processo.** Como o McKinsey mostrou, a parte difícil é integrar IA nos fluxos de trabalho das pessoas. Esta competência (comunicação, gestão de mudança) diferencia um QA Engineer que entrega valor de um que entrega código.

---

## Notas Detalhadas por Secção

Cada secção foi expandida num artigo independente:

- [[CS230 — Secção 1 — Por que Augmentar LLMs]] — 3 limitações, agulha no palheiro, fronteira JAG
- [[CS230 — Secção 2 — Prompt Engineering]] — estudo BCG, centauros vs ciborgues, zero-shot→CoT→templates
- [[CS230 — Secção 3 — Fine-tuning]] — quando usar, quando evitar, o caso Slack, Prompt Chaining
- [[CS230 — Secção 4 — RAG]] — vanilla RAG, chunking, HyDE, bases vectoriais
- [[CS230 — Secção 5 — Agentic AI Workflows]] — componentes, espectro de autonomia, McKinsey, MCP
- [[CS230 — Secção 6 — Evals + Multi-agent]] — LLM como juiz, objectivo vs subjectivo, arquitecturas multi-agente

---

## Connections

- [[RAG vs Long Context]] — debate técnico aprofundado sobre o Tópico 4
- [[Prompt Engineering — Princípios e Recursos]] — técnicas e repositórios de referência para o Tópico 2
- [[LLM Wiki v2]] — como construir memória persistente para agentes (Tópico 5)
- [[Guia — RAG, Long Context e Memória para Iniciantes em IA]] — síntese para revisão rápida
- [[KV Cache — Vector Search com TurboQuant]] — infra que viabiliza RAG + Long Context em produção

---

## Source References

*(ordenadas cronologicamente)*

- Gao et al. (2022) — "Precise Zero-Shot Dense Retrieval without Relevance Labels" — HyDE technique
- Wei et al. (2023) — "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
- Estudo BCG/HBS/Wharton/Penn (2023) — impacto de Prompt Engineering no desempenho de consultores
- Ross Lazarovitz (2023) — caso de fine-tuning com mensagens Slack (exemplo da aula)
- McKinsey (2023/2024) — estudo sobre memorandos de risco de crédito com agentes Gen-AI
- Aula CS230 Deep Learning — Kian Katanforoosh, Stanford University (2024) — transcrição `video_pt_br.srt`
