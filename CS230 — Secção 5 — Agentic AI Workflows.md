---
tags:
  - ia/aprendizado
  - ia/agentes
  - ia/llm
  - cs230
date_created: 2026-04-13
date_updated: 2026-04-13
sources:
  - "[[raw/youtube — CS230 Deep Learning — Kian Katanforoosh — Beyond LLM]]"
type: wiki
links:
  - "[[CS230 — Beyond LLM (Kian Katanforoosh)]]"
  - "[[CS230 — Secção 4 — RAG]]"
  - "[[CS230 — Secção 6 — Evals + Multi-agent]]"
---

# CS230 — Secção 5 — Agentic AI Workflows

> *"Andrew Ng cunhou o termo 'fluxo de trabalho agente' porque na prática é um conjunto de prompts com ferramentas, recursos adicionais, chamadas API — colocados num fluxo de trabalho. Podes chamar isso de agente de fluxo de trabalho."*
> — Kian Katanforoosh

Agentic AI representa a evolução dos LLMs de ferramentas de pergunta-resposta para **sistemas autónomos multi-passo** capazes de planear, executar e iterar sobre tarefas complexas.

---

## Por que "Fluxo de Trabalho Agente" em vez de "Agente"

Andrew Ng propôs intencionalmente este termo para resolver uma confusão semântica na indústria:

> [!abstract] O Problema de Nomenclatura
> *"Muitas empresas usam 'agentes' para coisas muito diferentes. Alguns têm um prompt e chamam-lhe agente. Outros têm um sistema multi-agente muito complexo e também chamam agente. E assim chamar tudo de agente não lhe faz justiça."*

Além disso, "agente" já tem uma definição técnica precisa em **Reinforcement Learning**: interage com um ambiente, passa de estado em estado, tem uma recompensa e uma observação. Misturar os dois conceitos cria confusão.

**"Fluxo de trabalho agente"** = processo multi-passo para completar uma tarefa com LLMs + ferramentas + memória.

---

## O Salto de Qualidade: RAG vs. Agente

Kian ilustra a diferença com um exemplo de chatbot de e-commerce:

### Resposta com RAG (um passo)

```text
Utilizador: "Qual é a vossa política de reembolso?"

RAG → busca documentos → responde:
"Reembolsos disponíveis no prazo de 30 dias após a compra."
[link para documento de política]
```

### Resposta com Fluxo de Trabalho Agente (multi-passo)

```text
Utilizador: "Posso obter um reembolso para o meu pedido?"

Passo 1 → Agente recupera política de reembolso (RAG)
Passo 2 → Agente pergunta: "Pode fornecer o seu número de encomenda?"
Passo 3 → Agente consulta API para verificar detalhes da ordem
Passo 4 → Agente confirma:
          "O seu pedido #12345 qualifica-se para reembolso.
           O montante será processado em 3-5 dias úteis."
```

O segundo é **muito mais atencioso** — resolve o problema real, não apenas responde à pergunta de política.

---

## A Mudança de Paradigma: Determinístico → Fuzzy

Esta é a secção mais importante para engenheiros de software que transitam para IA.

> [!important] A Mudança Fundamental
> *"Os melhores engenheiros com quem trabalhei conseguem mover-se de uma mentalidade determinística para uma mentalidade fuzzy — e equilibrar entre os dois sempre que necessário."*

### Comparação dos dois paradigmas

| Dimensão | Software Tradicional | Software de IA Agente |
| --- | --- | --- |
| **Dados** | Estruturados: JSON, tabelas, formulários | Texto livre, imagens, interpretação dinâmica |
| **Comportamento** | Determinístico: mesma entrada → mesma saída | Fuzzy: outputs probabilísticos |
| **Erros** | Previsíveis, rastreáveis no código | Imprevisíveis, difíceis de depurar |
| **Testes** | Testes unitários e de integração claros | Requer evals especializados (ver Secção 6) |
| **Mentalidade de design** | Caixas de responsabilidade técnica | Pensa como um gestor: que papéis humanos substituirias? |

### O Risco do Software Fuzzy

Kian é explícito sobre os perigos:

> [!warning] Engenharia Fuzzy é Difícil
> *"Imagina deixares o teu utilizador perguntar algo no teu site. As hipóteses de quebrar são tremendas. As hipóteses de seres atacado são tremendas. Podes receber ódio como empresa porque um utilizador fez algo que autorizaste que acabou quebrando a base de dados."*

**Regra prática:** O que pode ser determinístico, **deve** ser determinístico. O fuzzy só onde a interação dinâmica acrescenta valor real — e com guardrails bem desenhados.

---

## Os 4 Componentes Essenciais de um Agente

Kian usa o exemplo de um **agente de reserva de viagens** para explicar a arquitectura:

### 1. Prompts

Os prompts que vimos nas secções anteriores. Todas as técnicas de PE, few-shot, CoT, chaining aplicam-se aqui.

### 2. Sistema de Gestão de Contexto (Memória)

A memória do agente sobre o utilizador — não é tudo igual:

| Tipo de Memória | O que contém | Velocidade de Acesso | Exemplo |
| --- | --- | --- | --- |
| **Memória de Trabalho** | Informação usada frequentemente na sessão | Rápida (no contexto) | Nome do utilizador, preferências actuais |
| **Memória de Arquivo** | Informação de longo prazo raramente consultada | Mais lenta (recuperada quando necessário) | Data de aniversário, histórico de reservas |

> [!tip] Por que a distinção importa?
> *"Quando interages com o ChatGPT, sentes que é muito pessoal. Mas imagina que cada vez que lhe chamas, ele tem de ler todas as memórias — isso seria muito caro. Acontece sempre que falas com ele. Por isso, queres ser altamente optimizado com a memória de trabalho."*

### 3. Ferramentas (Tools)

APIs e sistemas externos que o agente pode chamar:

```text
Agente de Viagens:
├── API de pesquisa de voos
├── API de reserva de hotéis
├── API de aluguer de carros
├── API de tempo
└── API de processamento de pagamento
```

> [!note] LLMs são excelentes a ler documentação de API
> *"Dás a documentação API e ele lê o JSON, percebe o que é um pedido GET, e qual é o formato que precisa de enviar — e depois envia nesse formato."*

### 4. MCP (Model Context Protocol)

Anthropic desenvolveu o MCP para escalar a comunicação entre agentes e fontes de dados:

| Abordagem | Como Funciona | Escalabilidade |
| --- | --- | --- |
| **API Directa** | Cada API é ensinada ao LLM individualmente com documentação | Baixa — cada API requer trabalho manual |
| **MCP** | Servidor intermédio: agente comunica com servidor MCP, que gere as fontes | Alta — empresas expõem MCPs, agentes descobrem dinamicamente |

> [!quote] Da aula (pergunta de aluno)
> *"MCP não é apenas mudar o assunto — se a API precisa de ser actualizada, o MCP também precisa?"*
>
> *"Concordo que não é totalmente autónomo. Mas pelo menos permite ao agente ir e vir e perceber os requisitos. E é sobre eficiência — o agente pode comunicar com múltiplos servidores MCP de forma muito eficiente."*

---

## O Espectro de Autonomia

Não existe apenas "agente" e "não-agente" — há um espectro:

### Menos Autónomo — Passos Codificados

```text
Agente de Viagens (hardcoded):
1. Identifica intenção
2. Busca histórico do cliente
3. Chama API de voos
4. Chama API de hotéis
5. Apresenta opções
```

O desenvolvedor definiu cada passo. O agente executa a sequência.

### Semi-Autónomo — Ferramentas Codificadas, Passos Livres

```text
Instrução: "Age como agente de viagens.
            Ajuda o utilizador a reservar uma viagem.
            Estas são as ferramentas disponíveis: [lista]"
```

O agente decide a sequência de passos, mas apenas pode usar as ferramentas definidas.

### Totalmente Autónomo — Agente Cria as Próprias Ferramentas

O agente tem acesso a um editor de código, pode:
- Pesquisar novas APIs na web
- Escrever código para calcular rotas
- Criar ferramentas personalizadas dinamicamente

> [!warning] Autonomia Alta = Risco Alto
> Kian admite: *"Ainda não consegui usar um agente para reservar uma viagem — fiquei com medo de ele reservar uma viagem muito cara ou muito longa."* A autonomia total requer guardrails robustos.

---

## Exemplo Real: McKinsey — Memorandos de Risco de Crédito

Este caso de estudo da aula mostra o impacto real de fluxos de trabalho agentes em empresas:

**Processo actual (sem IA):**
1. Gestor de relacionamentos recolhe dados de 15+ fontes sobre o mutuário
2. Gestor e analista de crédito analisam colaborativamente
3. Analista escreve memorando: **20+ horas**
4. Gestor revê, dá feedback
5. Loop de revisão até aprovação
6. **Total: 1-4 semanas**

**Processo com Agentes GenAI:**
1. Gestor fornece materiais ao sistema agente
2. Agente subdivide em tarefas para agentes especializados
3. Agentes recolhem e analisam dados de múltiplas fontes em paralelo
4. Agente esboça memorando
5. Gestor e analista revêem juntos, dão feedback ao agente
6. **Total: 20-60% menos tempo**

> [!example] Lição do Caso McKinsey
> O fluxo de trabalho agente **não elimina** os humanos — transforma como eles trabalham. Os mesmos stakeholders, processo redesenhado com IA a fazer o trabalho pesado de recolha e síntese.

### A Realidade da Adopção

Kian é realista sobre a velocidade de adopção:

> *"Na teoria é óptimo. Mas agora tenta encaixar este segundo fluxo de trabalho para 10.000 analistas de risco de crédito e gestores de relacionamento. Vai demorar 10-20 anos para estar realmente feito em escala numa organização — porque a mudança é tão difícil."*

---

## Como Pensar o Design de Sistemas Agentes

> [!tip] A Mentalidade de Gestor
> *"Pensa como um gestor. Se fosse delegar o teu produto para ser feito por um grupo de humanos, quais seriam os papéis? Designer gráfico → gerente de marketing → especialista em performance → cientista de dados? É assim que pensas quando constróis software de IA agente."*

### Fluxo de Design do Agente de Viagens (da aula)

```text
[Passo 1] Utilizador diz:
"Quero planear uma viagem para Paris, 15-20 de Dezembro,
com voos, hotéis perto da Torre Eiffel e itinerário."

[Passo 2] Agente planeia:
→ Encontrar voos (API de busca de voos, 15 Dez)
→ Pesquisar hotéis perto da Torre Eiffel
→ Gerar recomendações de locais
→ Validar preferências e orçamento
→ Reservar (API de pagamento)

[Passo 3] Execução:
→ Usa ferramentas, combina resultados
→ Proposta inicial ao utilizador
→ Utilizador valida ou invalida
→ Loop: planeia → executa → valida

[Passo 4] Actualiza Memória:
→ "Este utilizador prefere voos directos"
→ "Orçamento máximo €200/noite em hotel"
→ Usa na próxima sessão
```

---

## Aplicação para QA Automation

> [!example] Agente de QA Autónomo
> Este padrão é directamente aplicável a pipelines de QA:
>
> **Single-step (PE):** "Analisa este log e reporta erros."
>
> **Agentic workflow:**
> 1. Agente lê log de testes
> 2. Classifica erros (determinístico)
> 3. Para erros fuzzy: consulta base de conhecimento de bugs similares (RAG)
> 4. Gera ticket no Jira com template correcto (ferramenta)
> 5. Notifica equipa relevante (ferramenta)
> 6. Actualiza memória: "padrão X → responsável Y"

---

## Connections

- [[CS230 — Beyond LLM (Kian Katanforoosh)]] — documento principal da aula
- [[CS230 — Secção 4 — RAG]] — RAG como componente fundamental dos agentes
- [[CS230 — Secção 6 — Evals + Multi-agent]] — como medir se os agentes funcionam
- [[CS230 — Secção 3 — Fine-tuning]] — alternativa a evitar antes de tentar agentes
- [[Prompt Engineering — Princípios e Recursos]] — técnicas base para os prompts dos agentes

---

## Source References

- Transcrição SRT da aula CS230 Deep Learning — Kian Katanforoosh (Stanford)
- Caso McKinsey: artigo sobre automatização de memorandos de risco de crédito (2023/2024)
- Andrew Ng: definição de "agentic AI workflow"
- Anthropic: Model Context Protocol (MCP) — artigo seminal mencionado na aula
