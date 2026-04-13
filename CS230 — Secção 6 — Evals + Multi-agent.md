---
tags:
  - ia/aprendizado
  - ia/evals
  - ia/multi-agent
  - ia/llm
  - cs230
date_created: 2026-04-13
date_updated: 2026-04-13
sources:
  - "[[raw/youtube — CS230 Deep Learning — Kian Katanforoosh — Beyond LLM]]"
type: wiki
links:
  - "[[CS230 — Beyond LLM (Kian Katanforoosh)]]"
  - "[[CS230 — Secção 5 — Agentic AI Workflows]]"
---

# CS230 — Secção 6 — Evals (Avaliações) + Multi-agent

> *"Se estiveres a entrevistar numa startup de IA, pergunta-lhes: têm LLM traces? Porque se não tiverem, é muito difícil depurar um sistema LLM — não tens visibilidade na cadeia de prompts complexos e onde está o bug."*
> — Kian Katanforoosh

Evals (avaliações) são o que separa sistemas de IA que "parecem funcionar" de sistemas de IA que **funcionam de forma verificável**. É a disciplina de QA aplicada a sistemas probabilísticos.

---

## Por que Evals São Diferentes de Testes Tradicionais

Em software determinístico, um teste tem uma resposta correcta clara: passa ou falha. Em sistemas de IA fuzzy, a resposta correcta pode ser:

- Subjectiva (o e-mail foi educado o suficiente?)
- Contextual (esta recomendação faz sentido para este utilizador?)
- Probabilística (o modelo está 80% correcto em média?)

> [!important] A Pergunta Central das Evals
> *"Como sabes se o teu sistema funciona? E se tivesses este sistema em produção, como o melhorarias?"*

---

## As 4 Dimensões das Evals

Kian estrutura as avaliações em dois eixos que se cruzam:

### Eixo 1: Âmbito — Componente vs. Ponta-a-Ponta

| Abordagem | O que mede | Quando usar |
| --- | --- | --- |
| **Baseada em Componentes** | Cada peça isolada do sistema | Para identificar *onde* está o problema |
| **Ponta-a-Ponta** | A experiência completa do utilizador | Para medir impacto real |

### Eixo 2: Tipo — Objectivo vs. Subjectivo

| Tipo | Características | Exemplos |
| --- | --- | --- |
| **Objectivo** | Resposta certa/errada verificável por código | ID de ordem extraído correctamente, endereço actualizado |
| **Subjectivo** | Requer julgamento humano ou LLM como juiz | Tom do email, clareza da resposta, educação |

**A combinação dos dois eixos:**

```
                    COMPONENTE         PONTA-A-PONTA
OBJECTIVO    │ "Verificar se ID     │ "% updates de endereço
             │  da ordem foi        │  bem-sucedidos"
             │  extraído correcto"  │
─────────────┼──────────────────────┼────────────────────────
SUBJECTIVO   │ "O rascunho do       │ "Satisfação do utilizador
             │  email foi educado?" │  de 1 a 5 no final"
```

---

## O Processo Iterativo de Evals — Caso de Uso: Suporte ao Cliente

Kian apresenta um caso de estudo completo de como construir evals para um **agente de suporte ao cliente**.

**Pedido do gestor de produto:** *"Constrói um agente de IA para suporte ao cliente."*

**Exemplo de prompt:** *"Preciso de mudar o meu endereço de envio para a ordem #X. Mudei-me para uma nova morada."*

### Passo 1 — Decomposição de Tarefas

Antes de construir qualquer eval, Kian recomenda:

> *"Sentava-me com um agente de suporte ao cliente humano por um dia ou dois, e decompunha as tarefas que passam por ele. Perguntava onde lutam, quanto tempo demora."*

```text
Tarefas identificadas no suporte ao cliente:
1. Extrair informações do email (ID ordem, nova morada)
2. Verificar no banco de dados → recuperar registo do cliente
3. Verificar política: podemos actualizar endereço?
4. Redigir email de resposta
5. Enviar o email
```

### Passo 2 — Classificar por Determinístico vs. Fuzzy

```text
Tarefa 1 (Extrair informações):
→ LLM vanilla suficiente (extracção de entidades)
→ Verificação: objectiva (ID correcto ou não)

Tarefa 2 (Verificar base de dados):
→ Ferramenta necessária (API/MCP de acesso ao DB)
→ Verificação: objectiva (registo encontrado ou não)

Tarefa 3 (Verificar política):
→ RAG — busca documentos de política
→ Verificação: objectiva (política permite ou não)

Tarefa 4 (Redigir email):
→ LLM fuzzy — tom, educação, clareza
→ Verificação: subjectiva (LLM como juiz)

Tarefa 5 (Enviar email):
→ Ferramenta (API de email)
→ Verificação: objectiva (email enviado no formato correcto)
```

### Passo 3 — Construir as Evals

**Evals objectivas (automatizáveis com código Python):**

```python
# Exemplo: verificar se ID da ordem foi extraído correctamente
def eval_order_id_extraction(user_input, llm_output, expected_order_id):
    extracted_id = parse_order_id(llm_output)
    return extracted_id == expected_order_id

# Exemplo: verificar se endereço foi actualizado
def eval_address_update(old_address, new_address, db_record):
    return db_record['shipping_address'] == new_address

# Métrica quantitativa: latência por componente
def measure_component_latency(component_name, start_time, end_time):
    return {"component": component_name, "latency_ms": end_time - start_time}
```

**Evals subjectivas (LLM como juiz):**

```text
[Prompt para LLM Juiz]
Avaliar o seguinte email de resposta de suporte ao cliente
quanto à educação e clareza.

EMAIL: {email_redigido}

Critérios de avaliação (rubrica):
1. Tom (1-5): 1=rude, 5=muito educado
2. Clareza (1-5): 1=confuso, 5=muito claro
3. Completude (1-5): 1=incompleto, 5=responde tudo

Responde em JSON: {"tom": X, "clareza": X, "completude": X}
```

### Passo 4 — Análise de Erros (Error Analysis)

> *"Tens 1000 utilizadores. Podes puxar 20 interacções e ler manualmente. Talvez notes à primeira vista que o LLM parece ser muito rude — respostas muito curtas, não muito prestativo. Notas isso manualmente e depois vais para a fase seguinte: colocar evals automáticas por trás."*

O processo: **manual primeiro → automatizar depois**

```
1. Análise manual (20 interacções)
   → Identifica padrões de falha
   → "O modelo sempre dá a opção mais cara"
   → "O rascunho de email é muito frio"

2. Automatizar o que encontraste
   → Eval de preço: verificar se a opção mais barata foi apresentada
   → Eval de tom: LLM juiz avalia educação

3. Correr evals em escala
   → 1000 interacções
   → Dashboard de métricas
   → Alertas quando métricas degradam
```

---

## LLM como Juiz — A Técnica Central para Evals Subjectivas

> [!abstract] O Conceito
> Em vez de ter humanos a avaliar cada resposta (impossível em escala), usas outro LLM — ou vários — para avaliar as respostas contra uma rubrica definida por ti.

### Exemplo da Aula: Comparar Modelos por Tom

```text
Cenário: O teu agente de viagens não é educado o suficiente.

Abordagem:
1. Identifica o problema manualmente (análise de erros)
2. Cria prompt com rubrica de educação
3. Corre o mesmo conjunto de interacções com:
   → GPT-4 como agente
   → Grok como agente
   → Llama como agente
4. Cada resposta é avaliada pelo LLM juiz
5. Resultado: "GPT-4 foi o mais educado em média"
```

> [!tip] Multi-LLM para Evals Subjectivas
> *"Em vez de usar GPT-4, vou usar GROK. E em vez de GROK, vou usar LLAMA. Corro os três LLM lado a lado, dou aos meus juízes LLM, e obtenho a minha pontuação subjectiva."*

Usar múltiplos modelos como juízes reduz o viés de qualquer modelo individual.

### Como Usar LLM Juiz para Melhorar Prompts

```text
Antes:
"Agir como agente de viagens."

Eval LLM juiz: tom = 2.3/5 (frio)

Depois:
"Agir como um agente de viagens útil e prestativo."

Eval LLM juiz: tom = 4.1/5 (melhorado)
```

> *"Podes ver a influência dessa palavra 'útil' na tua avaliação com o LLM como juiz."*

---

## Métricas Quantitativas vs. Qualitativas

| Tipo | Exemplos | Como medir |
| --- | --- | --- |
| **Quantitativas** | % updates bem-sucedidos, latência por componente, custo por request | Código Python, dashboards |
| **Qualitativas** | Onde estão as alucinações, onde os utilizadores ficam confusos, erros de tom | Análise manual + LLM juiz |

> [!example] Métrica Quantitativa de Latência
> *"Digamos que enviar o email demora 5 segundos. É muito. Notas isso baseado em componentes ou no fluxo completo. Decides onde optimizar a latência e como o fazes."*

---

## LLM Traces — A Infraestrutura Básica

Antes de qualquer eval ser possível, precisas de **observabilidade**:

> *"Se estiveres a entrevistar numa startup de IA, pergunta-lhes: têm LLM traces? Porque se não tiverem, é muito difícil depurar. Não tens visibilidade na cadeia de prompts complexos e onde está o bug. É uma parte básica da pilha inicial de IA."*

**O que são LLM traces:**
- Registo de cada prompt enviado ao modelo
- Registo de cada resposta recebida
- Timestamps de cada componente
- Custo de cada chamada
- Metadados da sessão do utilizador

Ferramentas: LangSmith, Langfuse, Weave (W&B), Helicone, Arize

---

## Sistemas Multi-Agente

### Por que Multi-Agente?

> *"Podes perguntar: por que precisamos de um fluxo de trabalho multi-agente quando o fluxo de trabalho já tem várias etapas, já chama o LLM várias vezes, já lhes dá ferramentas? E tantas pessoas falam sobre sistemas multi-agente online. Não é uma coisa nova — os sistemas multi-agente existem há muito tempo."*

**Duas razões principais:**

### Razão 1 — Paralelismo

```text
Fluxo de trabalho sequencial (agente único):
Tarefa A → Tarefa B → Tarefa C → Tarefa D
Tempo total: 4x

Fluxo de trabalho multi-agente (paralelo):
Tarefa A ─────────┐
Tarefa B ──────────┼→ Orquestrador → Output Final
Tarefa C ──────────┘
Tempo total: 1x (se independentes)
```

### Razão 2 — Reutilização de Agentes

> *"Numa empresa, tens um agente construído para design. Esse agente pode ser usado pela equipa de marketing E pela equipa de produto. Agora estás a optimizar um agente que tem múltiplos stakeholders que podem beneficiar do seu desempenho."*

---

## Exemplo: Arquitectura Multi-Agente de Casa Inteligente

Kian propõe um exercício à turma — este é o resultado da discussão:

```text
[Utilizador]
"Quero o forno pré-aquecido quando chegar a casa."
         │
         ▼
[Agente Orquestrador]
Recebe instruções, distribui para agentes especializados
         │
    ┌────┼────────────┬──────────────────┐
    ▼    ▼            ▼                  ▼
[Agente     [Agente de    [Agente de    [Agente de
Biométrico] Temperatura]  Energia]      Segurança]
Rastreia    Controla      Monitoriza    Autenticação
localização temperatura   eficiência    e permissões
do utilizador dos quartos  energética   por perfil
```

**Agente de Segurança** (exemplo rico da turma):
- Identifica quem está a entrar
- Atribui permissões diferentes (pai vs. filho)
- Controla o que cada perfil pode aceder
- Exemplo: filho não pode abrir o frigorífico após as 22h

> [!example] Arquitectura Hierárquica
> Este é um exemplo de **sistema multi-agente hierárquico**: um agente orquestrador no topo, agentes especializados em baixo. O utilizador comunica apenas com o orquestrador.

---

## Design de Sistema Multi-Agente — Princípios

Da aula e da discussão de casa inteligente:

1. **Definir limites de responsabilidade** — cada agente tem uma área específica e clara
2. **Orquestrador como ponto único de entrada** — o utilizador não fala com agentes especializados directamente
3. **Comunicação entre agentes** — via MCP ou protocolo interno definido
4. **Memória partilhada vs. memória local** — decidir o que cada agente precisa de saber
5. **Paralelismo onde possível** — tarefas independentes correm em simultâneo

---

## Aplicação para QA Automation

> [!example] Pipeline Multi-Agente de QA
> Arquitectura para um sistema de QA automation completo:
>
> ```text
> [Orquestrador de QA]
>        │
>   ┌────┼──────────────────┐
>   ▼    ▼                  ▼
> [Agente    [Agente de     [Agente de
> de Testes] Relatórios]    Triage]
> Gera e     Compila        Classifica bugs,
> executa    resultados,    atribui a
> test cases cria tickets   responsáveis
> ```
>
> **Evals para este sistema:**
> - Objectiva: % de testes gerados que cobrem os requisitos
> - Objectiva: % de bugs correctamente classificados
> - Subjectiva: qualidade dos relatórios (LLM juiz)
> - Quantitativa: tempo de ciclo completo (input → ticket criado)

---

## Resumo: A Framework de Evals de Kian

```text
Quando o sistema falha, faz estas perguntas:

1. É objectivo ou subjectivo?
   Objectivo → verifica com código Python
   Subjectivo → usa LLM como juiz com rubrica

2. É de componente ou ponta-a-ponta?
   Componente → depura mais facilmente onde está o problema
   Ponta-a-ponta → mede o impacto real no utilizador

3. É quantitativo ou qualitativo?
   Quantitativo → métricas, dashboards, alertas
   Qualitativo → análise de erros manual + LLM juiz

Usa uma mistura de todos — nunca só um tipo.
```

---

## Connections

- [[CS230 — Beyond LLM (Kian Katanforoosh)]] — documento principal da aula
- [[CS230 — Secção 5 — Agentic AI Workflows]] — os sistemas que estas evals medem
- [[CS230 — Secção 4 — RAG]] — componente de RAG dentro dos agentes precisa das suas próprias evals
- [[Prompt Engineering — Princípios e Recursos]] — melhorar prompts com base nos resultados das evals

---

## Source References

- Transcrição SRT da aula CS230 Deep Learning — Kian Katanforoosh (Stanford)
- Exemplo de casa inteligente: exercício em aula com alunos Stanford
- Caso de uso suporte ao cliente: exemplo construído ao longo da secção de Evals
- Ferramentas de observabilidade mencionadas: PromptFoo (citado na aula)
