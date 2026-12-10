# 🧠 Segundo Cérebro em Engenharia de Prompt

Notebook especialista em **Engenharia de Prompt**, criado no [Gemini Notebook](https://notebook.google.com/) (antigo NotebookLM) para o desafio de projeto da DIO *"Segundo cérebro com IA"*.

O notebook responde **apenas com base nas fontes que eu selecionei**, mostra de qual fonte tirou cada informação e gera materiais de estudo a partir delas.

🔗 **Notebook compartilhado:** https://notebook.google.com/notebook/21aad5f4-94de-4c0d-acb6-dc045679bf45

---

## 🎯 Tema e objetivo

**Tema:** Engenharia de Prompt, das técnicas básicas (zero-shot, few-shot) às abordagens mais avançadas (Chain-of-Thought, ReAct, saídas estruturadas e otimização automática de prompts com DSPy).

**Objetivo:**
> Montar um segundo cérebro que me ajude a entender e aplicar técnicas de engenharia de prompt, do básico ao avançado, com base em fontes confiáveis.

---

## 📚 Fontes que entraram (20 fontes)

Escolhi fontes em **formatos diferentes** (artigos científicos, documentação oficial, guias técnicos, vídeos do YouTube e um relatório do Deep Research) e **em inglês e português**.

📸 Lista de fontes no notebook: [`prints/fontes-do-notebook.png`](prints/fontes-do-notebook.png)

### Artigos científicos (arXiv)

| Fonte | Por que eu confio |
|---|---|
| The Prompt Report: A Systematic Survey of Prompt Engineering Techniques (arXiv:2406.06608) | Revisão sistemática que cataloga e classifica dezenas de técnicas de prompt. É uma das referências mais citadas da área. |
| arXiv:2406.06608v6 [cs.CL] (PDF do The Prompt Report) | Versão em PDF do mesmo artigo, com o texto completo para o notebook consultar. |
| arXiv:2402.07927v2 [cs.AI]: revisão sistemática de técnicas de engenharia de prompt | Artigo de revisão que organiza as técnicas por tipo de aplicação. |
| A Practical Survey on Zero-shot Prompt Design for In-context Learning (arXiv:2309.13205) | Estudo focado em prompts zero-shot, com comparações práticas. |
| Revisiting Chain-of-Thought Prompting: Zero-shot Can Be Stronger than Few-shot | Pesquisa recente que testa CoT em modelos de raciocínio e questiona a ideia de que few-shot é sempre melhor. |
| Selection of Prompt Engineering Techniques for Code Generation through Predicting Code Complexity | Mostra como escolher a técnica de prompt de acordo com a tarefa (geração de código). |
| DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines | Artigo original do DSPy, framework da Universidade de Stanford. É a fonte primária sobre o assunto. |
| Is It Time To Treat Prompts As Code? A Multi-Use Case Study For Prompt Optimization Using DSPy | Estudo de casos que aplica DSPy na prática e mede os resultados. |

### Documentação oficial

| Fonte | Por que eu confio |
|---|---|
| DSPy Cheatsheet | Documentação oficial do DSPy, escrita por quem mantém o framework. |
| MIPROv2 - DSPy | Documentação oficial do otimizador MIPROv2. |
| InferRules - DSPy | Documentação oficial do otimizador InferRules. |
| Structured outputs in Python - Instructor | Documentação oficial da biblioteca Instructor. |
| What is zero-shot prompting? - IBM | Conteúdo educativo da IBM, empresa de referência em IA. |

### Guias e artigos técnicos

| Fonte | Por que eu confio |
|---|---|
| Prompt Engineering Guide: Chain-of-Thought, ReAct & Few-Shot Techniques [2026] | Guia atualizado que reúne as técnicas principais com exemplos. |
| DSPy: Definition and Examples - Prompt Guide | Explica o DSPy de forma didática, com exemplos. |
| Instructor for Structured LLM Output - Complete Implementation Guide | Guia passo a passo de implementação do Instructor. |
| Build a Type-Safe Financial Extraction Engine with Pydantic AI Structured Output | Exemplo prático de extração de dados tipados com Pydantic. |

### Vídeos (YouTube)

| Fonte | Por que eu confio |
|---|---|
| Engenharia de Prompt: O Guia Definitivo | Visão geral em português, boa para fixar os conceitos básicos. |
| How to Generate and Validate Structured LLM Outputs Using Pydantic, Instructor, and Claude | Demonstração prática, em código, de saídas estruturadas e validadas. |

### Relatório do Deep Research

| Fonte | Por que eu confio |
|---|---|
| Arquitetura e Fundamentos da Engenharia de Prompt: Da Modelagem Acadêmica à Implementação em Escala Empresarial | Relatório gerado pelo Deep Research do próprio Gemini Notebook. Revisei o conteúdo antes de importar, e ele organiza o tema conectando as fontes acadêmicas às aplicações práticas. |

> **Critério de seleção:** dei preferência a artigos revisados ou muito citados, à documentação oficial das ferramentas e a guias com exemplos práticos. O Deep Research ajudou a encontrar fontes, mas só importei as que conferi.
>
> Tentei adicionar mais duas páginas (a integração do Instructor na documentação da Writer e um tutorial do Medium), mas o notebook não conseguiu importá-las. Por isso elas não contam como fontes.

---

## 🧭 Diretriz de comportamento

A diretriz que dei ao notebook (salva como a nota *"Segundo Cérebro em Engenharia de Prompt"*):

> *"Quero que você se comporte como um especialista em Engenharia de Prompt. Quero que você se torne um segundo cérebro para me ajudar nesse assunto."*

---

## 💬 Perguntas, respostas e fontes

### Pergunta 1: *"Quero que você me fale técnicas de engenharia de prompt"*

**O que o notebook respondeu (resumo):**

O notebook explicou que a engenharia de prompt deixou de ser um conjunto de "truques" e virou uma disciplina de programação e otimização. Ele organizou as técnicas em 5 grupos:

1. **Paradigmas fundamentais (In-Context Learning):** zero-shot, few-shot e seleção automática de exemplos (KNN e Vote-K).
2. **Raciocínio e decomposição:** Chain-of-Thought (CoT), Zero-Shot CoT ("vamos pensar passo a passo"), Tabular CoT, Contrastive CoT, Thread-of-Thought, Chain of Draft, Tree-of-Thoughts, Graph-of-Thoughts e Least-to-Most.
3. **Consistência, autocrítica e agentes:** Self-Consistency, Self-Refine, Chain-of-Verification (CoVe) e ReAct.
4. **Validação estruturada e redução de alucinações:** Instructor + Pydantic (respostas em JSON validado) e RAG.
5. **Otimização algorítmica (prompts como código):** DSPy (Signatures, Modules e otimizadores), MIPROv2, BootstrapFewShot, InferRules, APE e OPRO.

Ele também observou que, em modelos de raciocínio (como DeepSeek-R1 e Qwen2.5), os exemplos do few-shot servem mais para padronizar o formato da resposta do que para melhorar o raciocínio.

**Fontes citadas na resposta:**

| Trecho da resposta | Fonte |
|---|---|
| Evolução da engenharia de prompt, zero-shot, few-shot, KNN/Vote-K, CoT, Tab-CoT, Contrastive CoT, validação com Instructor/Pydantic, DSPy | Relatório do Deep Research: *Arquitetura e Fundamentos da Engenharia de Prompt* |
| Few-shot, Thread-of-Thought, Chain of Draft, Graph-of-Thoughts, Chain-of-Verification, RAG | *arXiv:2402.07927v2* |
| Chain-of-Thought | *Prompt Engineering Guide: Chain-of-Thought, ReAct & Few-Shot Techniques [2026]* |
| Few-shot em modelos de raciocínio, Tree-of-Thoughts | *Revisiting Chain-of-Thought Prompting: Zero-shot Can Be Stronger than Few-shot* |
| Least-to-Most, Self-Refine, Chain-of-Verification | *The Prompt Report (arXiv:2406.06608v6)* |
| DSPy como programação declarativa | *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines* |
| BootstrapFewShot | *MIPROv2 - DSPy* |
| APE e OPRO (otimizadores automáticos de prompt) | *Is It Time To Treat Prompts As Code? (arXiv)* |

📸 Prints:

- Resposta com o painel da citação aberto: [`prints/pergunta-1-chat.png`](prints/pergunta-1-chat.png)
- Ao clicar na citação, o notebook abre a fonte com o trecho usado destacado (aqui, a seção *Few-Shot Prompting* do artigo arXiv:2402.07927): [`prints/pergunta-1-citacao-arxiv.png`](prints/pergunta-1-citacao-arxiv.png)

![Pergunta 1 com citação](prints/pergunta-1-chat.png)

![Citação aberta na fonte original](prints/pergunta-1-citacao-arxiv.png)

---

### Pergunta 2: *"Quero exemplos de prompt completos"*

**O que o notebook respondeu (resumo):**

O notebook gerou 5 exemplos de prompts completos, cada um aplicando uma técnica diferente:

1. **Mega-prompt com delimitadores XML:** um "advogado sênior" analisa um contrato e avalia riscos. Usa Role Prompting, separação do contexto em tags e a regra de responder só com base no documento.
2. **Tabular CoT + exemplo contrastivo:** um problema financeiro resolvido numa tabela Markdown, com um exemplo de raciocínio **errado** e um **certo** para o modelo comparar.
3. **Loop ReAct:** um agente de suporte de TI que alterna entre *Pensamento → Ação → Observação* usando ferramentas.
4. **Extração estruturada em Python (Instructor + Pydantic):** código que força o modelo a responder num esquema JSON validado, com novas tentativas automáticas quando o dado vem inválido.
5. **DSPy:** uma `Signature` declarativa e um módulo `ChainOfThought` que deixam o prompt pronto para ser otimizado automaticamente (MIPROv2, BootstrapFewShot).

**Fontes citadas na resposta:**

| Trecho da resposta | Fonte |
|---|---|
| Todos os 5 exemplos (estrutura XML, Tab-CoT, ReAct, Instructor/Pydantic, DSPy) | Relatório do Deep Research: *Arquitetura e Fundamentos da Engenharia de Prompt* |

> **Observação:** nesta resposta, todas as citações vieram do relatório do Deep Research, que funciona como um resumo consolidado das outras fontes. Na pergunta 1, as citações se espalharam por 8 fontes diferentes.

📸 Print: [`prints/pergunta-2-chat.png`](prints/pergunta-2-chat.png)

![Pergunta 2 com citação](prints/pergunta-2-chat.png)

---

## 🗂️ Materiais gerados no Estúdio

| Material | Arquivo / link |
|---|---|
| Mapa mental | [`materiais/mapa-mental.png`](materiais/mapa-mental.png) · [abrir no notebook](https://notebooklm.link.google/H4jRlwlp036K) |
| Slides: *Arquitetura de Engenharia de Prompt: Do Rascunho Artesanal à Escala Empresarial* (15 slides) | [`materiais/slides-arquitetura-de-engenharia-de-prompt.pdf`](materiais/slides-arquitetura-de-engenharia-de-prompt.pdf) |
| Resumo em áudio (podcast, ~24 min): *O fim da engenharia de prompt artesanal* | [`materiais/resumo-em-audio-o-fim-da-engenharia-de-prompt-artesanal.m4a`](materiais/resumo-em-audio-o-fim-da-engenharia-de-prompt-artesanal.m4a) |
| Guia de estudos interativo: *Engenharia de Prompt Enterprise*, com mapa mental, flashcards e quiz | [abrir no notebook](https://notebooklm.link.google/7XfppPCKVzEs) |

![Mapa mental](materiais/mapa-mental.png)

---

## 💡 O que aprendi

- A qualidade das respostas depende diretamente da qualidade das fontes. Escolher bem o que entra é a parte mais importante.
- As citações permitem conferir cada afirmação na fonte original, o que dá muito mais confiança do que um chat comum.
- O Deep Research ajuda a encontrar material, mas a decisão de importar ou não uma fonte continua sendo minha.

---

## 🚀 Próximos passos

- Fazer o quiz e os flashcards do guia de estudos para testar o que aprendi.
- Comparar as respostas usando só fontes em português e só fontes em inglês.
- Usar o notebook como roteirista de vídeos curtos sobre engenharia de prompt.

---

Projeto desenvolvido para o desafio da [DIO](https://www.dio.me/).
