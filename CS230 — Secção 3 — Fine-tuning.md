---
tags:
  - ia/aprendizado
  - ia/fine-tuning
  - ia/llm
  - cs230
date_created: 2026-04-13
date_updated: 2026-04-13
sources:
  - "[[raw/youtube — CS230 Deep Learning — Kian Katanforoosh — Beyond LLM]]"
type: wiki
links:
  - "[[CS230 — Beyond LLM (Kian Katanforoosh)]]"
  - "[[Prompt Engineering — Princípios e Recursos]]"
---

# CS230 — Secção 3 — Fine-tuning

> *"Não sou fã de ajustes finos. E no Workera, afastamo-nos do fine-tuning o máximo possível."*
> — Kian Katanforoosh

Fine-tuning é o processo de pegar num modelo pré-treinado (como GPT-4, Claude, Gemma) e **re-treinar os seus pesos** com os teus próprios dados para uma tarefa específica. É o terceiro pilar da aula "Beyond LLM" — e Kian dedica grande parte da secção a explicar **quando não deve ser a tua primeira escolha**.

---

## O que é Fine-tuning — Explicação para Autodidatas

Imagina que o GPT-4 é um médico generalista que sabe um pouco de tudo. **Fine-tuning** seria como mandar esse médico fazer uma especialização em cardiologia — ele passa meses a estudar apenas cardiologia, usando os teus dados, até se tornar expert nessa área.

O problema? Enquanto ele estava na especialização, saiu um médico generalista ainda melhor (GPT-5). E a tua especialização ficou presa ao médico antigo.

> [!abstract] Analogia Central
> Fine-tuning modifica os **pesos internos** do modelo. É como reprogramar o cérebro do modelo para o teu domínio. Diferente do Prompt Engineering, que apenas muda o que dizes ao modelo — não o que ele é.

---

## Prompt Engineering vs. Fine-tuning — A Diferença Fundamental

| Aspecto | Prompt Engineering | Fine-tuning |
| --- | --- | --- |
| O que muda? | As instruções que dás ao modelo | Os pesos internos do modelo |
| Custo | Baixo (apenas tempo de iteração) | Alto (dados, compute, semanas) |
| Velocidade | Instantâneo | Semanas a meses |
| Portabilidade | Troca o modelo base livremente | Preso ao modelo base específico |
| Quando o próximo modelo sai | Actualizas o código e funciona | Tens de re-fazer o fine-tuning |
| Risco | Baixo | Alto (overfitting, perda de generalidade) |

> [!important] Regra Prática de Kian
> **Esgota todas as opções de Prompt Engineering antes de considerar fine-tuning.** A vantagem dos métodos de PE é que podes colocar o próximo melhor modelo pré-treinado directamente no teu código — ele actualiza tudo imediatamente. O fine-tuning não funciona assim.

---

## Por que Kian Evita Fine-tuning: 4 Razões

### Razão 1 — Deprecação Rápida

O ciclo de vida de um modelo base está a comprimir-se. Em 2024-2025, novos modelos saem de 3 em 3 meses. Se passas 6 semanas a fazer fine-tuning de GPT-4, quando terminares:

- Já saiu GPT-4o que bate o teu fine-tuned GPT-4 sem fine-tuning
- Tens de recomeçar do zero com o novo modelo
- Todo o investimento em dados e compute foi para um modelo legado

### Razão 2 — Requer Dados Rotulados em Volume

Fine-tuning supervisionado clássico precisa de centenas a milhares de exemplos input/output de alta qualidade. Recolher, limpar e rotular esses dados é caro e demorado — e qualquer enviesamento nos dados contamina o modelo permanentemente.

### Razão 3 — Perda de Generalidade

> [!warning] O Efeito Túnel
> Quando fine-tunas um modelo numa tarefa estreita, **degradas o desempenho noutras tarefas**. O modelo começa a esquecer capacidades gerais para se especializar. Isto é especialmente problemático se a tua aplicação precisar de raciocínio geral além da tarefa específica.

Da aula: *"Ajustar um modelo pode fazer bem na sua tarefa, mas quando alguém faz uma pergunta muito genérica, já não faz bem."*

### Razão 4 — Difícil de Depurar

Quando um modelo fine-tunado se comporta mal, não consegues ver porquê. Os pesos foram modificados de formas opacas. Comparado com PE (onde podes ler e alterar o prompt), fine-tuning é uma caixa negra.

---

## O Exemplo do Slack — O Fine-tuning que Correu Mal

Este é o caso de estudo mais memorável da aula. Ross Lazarovitz (2023) tentou fazer fine-tuning com mensagens Slack da sua empresa.

**Objectivo:** Criar um modelo que "fale como nós no trabalho" — adoptando o tom e estilo de comunicação da empresa.

**O que aconteceu:**

```
Instrução: "Escreve um blog de 500 palavras sobre engenharia rápida."

Resposta do modelo: "Vou trabalhar nisso de manhã."

Instrução: "Já é de manhã."

Resposta do modelo: "Estou a escrever agora. São 6h30 aqui.
                    Escreve agora. Ok, por favor. Ok.
                    Não sei bem do que gostas. Fala-me de 
                    engenharia rápida. Só posso descrever 
                    o processo..."
```

**O que correu mal:**
O fine-tuning aprendeu os **padrões sociais** das conversas de Slack — as desculpas, os atrasos, o tom informal, as negociações entre colegas. Mas não aprendeu o comportamento de **assistente que segue instruções**. O modelo começou a agir como um humano preguiçoso, não como uma ferramenta útil.

> [!failure] Lição
> Fine-tuning captura o que está nos dados — incluindo os padrões que **não** queres. Mensagens de Slack têm muito ruído social que não é comportamento de assistente. O modelo aprendeu esse ruído.

---

## A Alternativa Mais Rápida: Few-shot como "Pseudo Fine-tuning"

Kian partilhou uma prática usada em AI startups mais sofisticadas que é muito mais eficiente:

**Em vez de fine-tunar**, mantêm um **prompt actualizado dinamicamente** com exemplos rotulados por humanos. Sempre que um utilizador faz algo e um humano adiciona um rótulo, esse exemplo é inserido como few-shot no prompt.

```text
[Sistema de few-shot dinâmico]

Exemplos de classificação de sentimento aprovados:
→ "Funciona bem" → Positivo
→ "Decepcionante" → Negativo  
→ [novo exemplo aprovado ontem] → [rótulo]

Classifica: [input do utilizador]
```

**Vantagens desta abordagem:**
- Não tocas nos pesos do modelo
- Actualizas instantaneamente adicionando exemplos
- Podes trocar o modelo base a qualquer momento
- Muito mais rápido para iterar

> [!tip] Para Autodidatas
> Esta abordagem é o que a maioria das startups de IA faz na prática. É basicamente "fine-tuning pobre" — usas exemplos para alinhar o modelo sem o custo e risco do fine-tuning real.

---

## Prompt Chaining — A Técnica mais Popular de PE

Antes de chegar ao fine-tuning, Kian explica a técnica mais poderosa de Prompt Engineering que muitos autodidatas saltam: **Prompt Chaining**.

### O Problema do Prompt Único Complexo

```text
[Prompt único]
"Lê esta avaliação do cliente, reconhece a preocupação,
 explica o problema, oferece uma resolução, mantém tom profissional."
```

Parece razoável. Mas quando falha, não sabes em qual das quatro instruções está o problema. É impossível de depurar isoladamente.

### A Solução: Separar em Prompts Independentes

```text
Prompt 1: "Identifica as principais preocupações nesta avaliação."
          → Output: ["entrega atrasada", "embalagem danificada"]

Prompt 2: "Com base nestas preocupações, esboça uma resposta profissional
           que reconheça, explique e resolva cada ponto."
          → Output: [esboço estruturado]

Prompt 3: "Converte este esboço num email voltado para o cliente,
           mantendo o vocabulário da nossa empresa."
          → Output: [email final]
```

**Por que é melhor:**
- Podes testar cada prompt independentemente
- Sabes exactamente onde está o problema quando falha
- Podes optimizar cada passo separadamente
- Medes outputs intermédios (a qualidade do esboço influencia o email final)

> [!example] Insight da Workera
> Kian: *"Talvez o esboço seja exactamente o que quero que o LLM faça, mas a tradução para email voltado ao cliente não é boa. Então sei que o terceiro prompt é onde obtenho mais ganhos."*

**Custo de latência:** Chaining adiciona latência (cada prompt é uma chamada ao modelo). Para sistemas em tempo real, deves equilibrar qualidade vs. velocidade.

---

## Quando Fine-tuning AINDA Faz Sentido

Apesar de tudo, há casos onde fine-tuning é justificável:

### Caso 1 — Linguagem de Domínio Muito Específica

Se a tua tarefa requer terminologia que não existe nos dados de treino do modelo base — jargão médico ultra-especializado, linguagem jurídica de um país específico, código de um sistema proprietário — fine-tuning pode ser necessário porque PE não consegue injectar esse conhecimento.

### Caso 2 — Saídas de Alta Precisão Repetidas

Se precisas que o modelo produza exactamente o mesmo formato para milhares de documentos (relatórios jurídicos, laudos médicos, contratos), fine-tuning pode ser mais consistente do que PE.

### Caso 3 — Modelos Pequenos em Produção

Às vezes o requisito é um modelo pequeno (Gemma 2B, Mistral 7B) por razões de custo ou latência. Um modelo pequeno fine-tunado para uma tarefa específica pode superar um modelo grande com PE. Para [[CS230 — Beyond LLM (Kian Katanforoosh)|a aula CS230]], isto é o cenário mais legítimo.

> [!tip] Tabela de Decisão

| Pergunta | Sim → | Não → |
| --- | --- | --- |
| Esgotaste todas as opções de PE? | Considera fine-tuning | Volta ao PE |
| A tarefa é altamente repetitiva com output fixo? | Fine-tuning pode ajudar | PE + RAG provavelmente chega |
| Tens dados de qualidade suficientes (500+ exemplos)? | Considera fine-tuning | Usa few-shot primeiro |
| Podes investir 2-4 semanas sabendo que pode deprecar? | Vai em frente | Usa PE |

---

## Tipos de Fine-tuning (Referência Rápida)

Não foram cobertos em detalhe na aula, mas são importantes saber:

| Tipo | O que faz | Quando usar |
| --- | --- | --- |
| **SFT** (Supervised Fine-Tuning) | Treina com pares input/output | Alinhar com outputs específicos |
| **RLHF** (Reinforcement Learning from Human Feedback) | Usa feedback humano como recompensa | Alinhamento de valores, seguir instruções |
| **LoRA** (Low-Rank Adaptation) | Fine-tuning eficiente modificando apenas matrizes pequenas | Quando tens recursos limitados |
| **PEFT** (Parameter-Efficient Fine-Tuning) | Família de técnicas incluindo LoRA | Fine-tuning com menos GPU |

> [!note] Para a tua transição de carreira
> Não precisas de saber implementar fine-tuning agora. O mais importante é saber **quando não usar** e dominar PE + RAG primeiro. Fine-tuning é uma competência avançada para quando já tens produção a funcionar com PE.

---

## Conclusão desta Secção

> [!success] Os 3 Takeaways
>
> 1. **Fine-tuning é o último recurso**, não o primeiro. Esgota PE completamente antes de considerar.
>
> 2. **Few-shot dinâmico** (exemplos nos prompts actualizados por humanos) é uma alternativa mais ágil que resolve 80% dos casos de uso onde se pensa em fine-tuning.
>
> 3. **Prompt Chaining** é a técnica mais poderosa de PE — separa tarefas complexas em prompts independentes para depurar, optimizar e medir cada passo isoladamente.

---

## Connections

- [[CS230 — Beyond LLM (Kian Katanforoosh)]] — documento principal com visão geral da aula
- [[Prompt Engineering — Princípios e Recursos]] — técnicas de PE que deves dominar antes do fine-tuning
- [[CS230 — Secção 4 — RAG]] — a alternativa a fine-tuning para conhecimento de domínio
- [[CS230 — Secção 6 — Evals + Multi-agent]] — como medir se fine-tuning (ou PE) funciona

---

## Source References

- Aula CS230 Deep Learning — Kian Katanforoosh, Stanford University
- Exemplo Slack: Ross Lazarovitz, 2023
- PromptFoo: plataforma de testing de prompts mencionada na aula
