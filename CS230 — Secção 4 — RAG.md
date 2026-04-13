---
tags:
  - ia/aprendizado
  - ia/rag
  - ia/llm
  - cs230
date_created: 2026-04-13
date_updated: 2026-04-13
sources:
  - "[[raw/youtube — CS230 Deep Learning — Kian Katanforoosh — Beyond LLM]]"
type: wiki
links:
  - "[[CS230 — Beyond LLM (Kian Katanforoosh)]]"
  - "[[RAG vs Long Context]]"
  - "[[CS230 — Secção 3 — Fine-tuning]]"
---

# CS230 — Secção 4 — RAG (Retrieval-Augmented Generation)

> *"RAG é importante. É uma pergunta muito comum nas entrevistas. Se fores a uma entrevista de trabalho, podem pedir-te para explicar o que é um RAG a uma criança de cinco anos."*
> — Kian Katanforoosh

RAG é a solução estruturada para os principais problemas dos LLMs isolados. Em vez de tentar que o modelo "saiba tudo", conectas-o dinamicamente a fontes de conhecimento externas no momento da pergunta.

---

## Por que RAG Existe — Os 5 Problemas que Resolve

Kian enumera os desafios dos LLMs sem RAG que justificam a sua existência:

| Problema | Manifestação | Custo Real |
| --- | --- | --- |
| **Janela de contexto limitada** | Não consegues colocar 1000 documentos no prompt | Informação relevante fica fora do alcance |
| **Lacunas de conhecimento** | Data de corte do treino | Modelo não sabe o que aconteceu depois |
| **Alucinações** | Modelo inventa factos com confiança | Catastrófico em medicina, direito, educação |
| **Falta de fontes** | Modelo não cita origem das informações | Incompatível com campos que exigem referências |
| **Memória de detalhes** | Difícil de lembrar detalhes específicos em contexto longo | Resposta imprecisa mesmo quando o documento está no contexto |

> [!important] O Caso Médico
> *"No diagnóstico médico, alucinações são muito caras. Não podes pagar uma alucinação. Imagina implantar um modelo para a educação de jovens e ele alucina — ensina milhões de pessoas algo completamente errado."*
> — Kian

---

## O que RAG Oferece — 3 Propriedades

Da aula:

1. **Precisão actualizada** — a tua base de conhecimento é sempre actualizada. Quando perguntas "qual foi o nosso desempenho Q4?", o modelo lê o deck mais recente que colocaste na unidade.

2. **Grounding em documentos** — as respostas são fundamentadas em fontes verificáveis. Podes pedir ao modelo para citar a página, capítulo e linha exacta.

3. **Sem re-treino** — RAG não toca nos pesos do modelo. É uma camada colocada **por cima** do modelo. Quando sair um modelo melhor, actualizas a camada, não o modelo.

---

## O Fluxo Vanilla RAG — Passo a Passo

Este é o RAG básico que Kian explica com o exemplo de uma aplicação médica:

```
[Utilizador pergunta]
"Quais são os efeitos secundários do medicamento X?"
         │
         ▼
[1. Incorporação da Consulta]
Embedder transforma a pergunta em vetor numérico
         │
         ▼
[2. Busca na Base Vectorial]
Compara vetor da consulta com vectores dos documentos
Encontra os k documentos mais similares
         │
         ▼
[3. Recuperação de Documentos]
Puxa os documentos relevantes da base de conhecimento
         │
         ▼
[4. Montagem do Prompt]
Template:
"Responde à consulta do utilizador com base nos documentos.
Se não estiver nos documentos, diz: Não sei.
[CONSULTA]: {pergunta}
[DOCUMENTOS]: {documentos recuperados}"
         │
         ▼
[5. Geração]
LLM gera resposta fundamentada nos documentos
         │
         ▼
[Output com Fontes]
"O medicamento X tem os seguintes efeitos: ...
Fonte: Capítulo 3, página 47, linha 12."
```

---

## O Trade-off das Embeddings

> [!abstract] A Decisão de Dimensionalidade
> *"Se a representação é muito pequena, perderás informação. Se for muito grande, adicionas latência. É uma troca."*

Quando incorporas documentos em vectores de menor dimensão:

- **Muito pequeno** → perda de informação semântica → recuperação imprecisa
- **Muito grande** → alta latência na busca → sistema lento
- **Óptimo** → compromisso entre fidelidade e velocidade, calibrado pelo domínio

Para LLMs, as embeddings transformam documentos longos (PDFs, relatórios) em representações numéricas comparáveis. O mesmo algoritmo de embedding é usado tanto para os documentos como para as consultas — garantindo que estão no mesmo espaço vectorial.

---

## Bases de Dados Vectoriais — O Coração do RAG

> [!note] Vector Databases
> Uma base de dados vectorial armazena embeddings de forma eficiente, permitindo recuperação rápida por distância métrica (cosine similarity, L2, dot product).

Fornecedores comuns no mercado (2024):
- Pinecone, Weaviate, Qdrant, Chroma, Milvus, pgvector (extensão PostgreSQL)

A base de dados vectorial é o componente que permite ao RAG **escalar** — em vez de comparar a consulta com todos os documentos a cada vez, usa índices optimizados para encontrar os mais similares em milissegundos.

---

## RAG Avançado — Técnicas para Documentos Grandes

### Técnica 1 — Chunking Hierárquico

O vanilla RAG falha em documentos muito longos porque uma única embedding não consegue capturar toda a informação de um documento de 50 páginas.

**Solução:** Armazenar embeddings em múltiplos níveis.

```
Base de dados vectorial:
├── Embedding do documento completo (nível macro)
├── Embedding por capítulo (nível médio)
└── Embedding por parágrafo (nível micro)

Recuperação:
→ Primeiro encontra o documento relevante
→ Depois o capítulo relevante
→ Resultado: fonte mais precisa
```

Da aula: *"O chunking é uma grande técnica que é muito popular. Podes armazenar a embedding dos documentos completos e, em cima disso, também armazenares um vector a nível de capítulo. Quando recuperas, recuperas o documento e o capítulo — isso permite seres mais preciso com a fonte."*

### Técnica 2 — HyDE (Hypothetical Document Embeddings)

Esta é a técnica mais inovadora da secção, publicada em paper por um grupo de investigadores.

**O problema que resolve:** A consulta do utilizador e os documentos da base vectorial têm estilos linguísticos muito diferentes.

```
Consulta do utilizador:
"Quais são os efeitos secundários do medicamento X?"
→ Frase curta, interrogativa, informal

Documentos na base vectorial:
"O medicamento X apresenta os seguintes efeitos adversos
confirmados em estudos clínicos de fase III: náuseas (23%),
cefaleias (18%)..."
→ Texto longo, técnico, declarativo
```

As embeddings destes dois textos ficam **longe** no espaço vectorial → recuperação imprecisa.

**A solução HyDE:**

```
[Consulta do utilizador]
"Quais são os efeitos secundários do medicamento X?"
         │
         ▼
[Prompt de Geração de Documento Hipotético]
"Com base nesta consulta, gera um documento de 5 páginas
que responderia a esta pergunta."
         │
         ▼
[Documento Hipotético Alucinado]
"O medicamento X foi aprovado em... Os principais efeitos
adversos incluem... Os estudos clínicos mostraram..."
(Este documento pode estar ERRADO — não importa)
         │
         ▼
[Embedding do Documento Hipotético]
→ Agora está no mesmo espaço linguístico dos documentos reais
         │
         ▼
[Busca na Base Vectorial]
→ Muito mais próximo dos documentos relevantes
→ Recuperação significativamente melhorada
```

> [!tip] Por que funciona mesmo com alucinações?
> O documento hipotético não precisa de estar correcto — apenas precisa de usar o mesmo **estilo linguístico** dos documentos reais. A embedding captura o estilo, não os factos. Isso aproxima o vetor da consulta dos vetores dos documentos relevantes.

---

## RAG vs. Fine-tuning — Comparação Directa

| Critério | RAG | Fine-tuning |
| --- | --- | --- |
| **Conhecimento actualizado** | Sim — adiciona documentos | Não — requer re-treino |
| **Fontes citáveis** | Sim — página/linha exacta | Não — pesos opacos |
| **Custo** | Baixo (infraestrutura de busca) | Alto (compute + dados + tempo) |
| **Portabilidade** | Troca o modelo facilmente | Preso ao modelo base |
| **Domínio específico** | Adequado para a maioria | Necessário apenas para linguagem inexistente no treino |
| **Risco de alucinação** | Baixo (grounded em documentos) | Alto (modelo memoriza padrões) |

> [!success] Regra Prática
> RAG resolve 80% dos casos onde se pensa em fine-tuning. Começa sempre por RAG. Fine-tuning só quando a linguagem de domínio é tão específica que não existe nos dados de treino do modelo base.

---

## Aplicação para QA Automation

> [!example] Como RAG Transforma QA
> Imagina um sistema de QA automation onde o LLM precisa de verificar se um bug já foi reportado:
>
> ```text
> [Sem RAG]
> "Este erro já foi reportado?" → LLM alucina um ID de ticket
>
> [Com RAG]
> Pergunta → embedding → busca em Jira/Linear vectorizado
> → recupera tickets similares → LLM responde com IDs reais
> ```

Outras aplicações diretas em QA:
- **Test case generation**: RAG busca requirements docs → gera testes fundamentados
- **Relatórios de bugs**: RAG busca histórico de bugs similares → relatório com contexto
- **Triage automatizado**: RAG busca runbooks → sugere resolução baseada em casos anteriores

---

## O Estado da Arte em RAG (2024-2025)

> *"Só queria mostrar-lhes quanta pesquisa foi feita entre 2020 e 2025 em RAGs e quantos ramos de pesquisa existem agora."*

Kian menciona que a árvore de técnicas RAG cresceu enormemente. Algumas áreas activas:

- **GraphRAG** (Microsoft): combina RAG com knowledge graphs para relações entre entidades
- **Self-RAG**: o modelo decide dinamicamente se precisa de recuperar ou não
- **Adaptive RAG**: ajusta a estratégia de recuperação baseada na complexidade da consulta
- **Corrective RAG**: verifica a qualidade dos documentos recuperados antes de gerar resposta

Para referência aprofundada: **[[RAG vs Long Context]]** — debate Yao Fu sobre quando usar cada abordagem.

---

## Connections

- [[CS230 — Beyond LLM (Kian Katanforoosh)]] — documento principal da aula
- [[RAG vs Long Context]] — debate académico sobre RAG vs janela de contexto longa
- [[CS230 — Secção 3 — Fine-tuning]] — alternativa que RAG frequentemente substitui
- [[CS230 — Secção 5 — Agentic AI Workflows]] — como RAG é integrado em sistemas mais complexos
- [[Prompt Engineering — Princípios e Recursos]] — técnicas de PE que complementam RAG

---

## Source References

- Aula CS230 Deep Learning — Kian Katanforoosh, Stanford University
- HyDE: Gao et al. (2022) — "Precise Zero-Shot Dense Retrieval without Relevance Labels"
- RAG Survey paper mencionado na aula (link nos slides da aula)
