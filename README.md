# 🧠 Caderno Temático: Inteligência Artificial Generativa na Prática

> **Projeto DIO** · Explorando IA como ferramenta de aprendizagem ativa com NotebookLM  
> **Autor:** [Seu Nome]  
> **Data:** Maio de 2026

---

## 📌 Contexto e Objetivos

### Por que Inteligência Artificial Generativa?

A Inteligência Artificial Generativa representa uma das maiores transformações tecnológicas da nossa era. Ferramentas como modelos de linguagem grandes (LLMs), geradores de imagem e sistemas multimodais estão redefinindo como humanos interagem com máquinas e como o conhecimento é produzido e distribuído.

Escolhi esse tema porque ele é simultaneamente **teórico e prático**: exige entender fundamentos de machine learning, arquiteturas de redes neurais e conceitos matemáticos, ao mesmo tempo que tem aplicações imediatas no mercado de trabalho, na criatividade e no dia a dia.

### Objetivos de Estudo

| # | Objetivo | Resultado Esperado |
|---|----------|--------------------|
| 1 | Compreender a arquitetura Transformer | Ser capaz de explicar mecanismos de atenção e sua importância |
| 2 | Entender como LLMs são treinados | Dominar conceitos de pré-treino, fine-tuning e RLHF |
| 3 | Conhecer os principais modelos e suas diferenças | Comparar GPT, Claude, Gemini, Llama com critérios técnicos |
| 4 | Explorar técnicas de prompt engineering | Aplicar estratégias de prompting em situações reais |
| 5 | Avaliar limitações éticas e riscos | Articular preocupações sobre viés, alucinação e segurança |

---

## 📚 Curadoria de Fontes

Abaixo estão as 5 fontes abertas selecionadas, enviadas como upload no NotebookLM:

### Fonte 1 — Attention Is All You Need (2017)
- **Autores:** Vaswani et al. (Google Brain / Google Research)
- **Formato:** PDF (artigo científico original)
- **Link:** [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
- **Relevância:** Este é o artigo fundacional que introduziu a arquitetura Transformer — base de todos os grandes modelos de linguagem modernos. Essencial para entender como mecanismos de self-attention funcionam.

### Fonte 2 — Language Models are Few-Shot Learners (GPT-3, 2020)
- **Autores:** Brown et al. (OpenAI)
- **Formato:** PDF (artigo científico)
- **Link:** [https://arxiv.org/abs/2005.14165](https://arxiv.org/abs/2005.14165)
- **Relevância:** Apresenta o GPT-3 e demonstra empiricamente a capacidade de few-shot learning, conceito fundamental para entender como LLMs generalizam sem fine-tuning.

### Fonte 3 — Constitutional AI: Harmlessness from AI Feedback (2022)
- **Autores:** Bai et al. (Anthropic)
- **Formato:** PDF (artigo científico)
- **Link:** [https://arxiv.org/abs/2212.08073](https://arxiv.org/abs/2212.08073)
- **Relevância:** Descreve a técnica Constitutional AI usada para alinhar modelos com valores humanos, essencial para entender RLHF e segurança em IA.

### Fonte 4 — A Survey of Large Language Models (2023)
- **Autores:** Zhao et al. (Renmin University of China)
- **Formato:** PDF (survey acadêmico)
- **Link:** [https://arxiv.org/abs/2303.18223](https://arxiv.org/abs/2303.18223)
- **Relevância:** Survey abrangente que cobre arquitetura, treinamento, adaptação e uso de LLMs. Excelente ponto de partida para uma visão panorâmica do campo.

### Fonte 5 — Prompt Engineering Guide (2023)
- **Autores:** DAIR.AI (open-source community)
- **Formato:** PDF / Web
- **Link:** [https://www.promptingguide.ai/](https://www.promptingguide.ai/)
- **Relevância:** Guia prático e bem estruturado sobre técnicas de engenharia de prompts, com exemplos reais e casos de uso.

---

## 🔬 Engenharia de Prompts e "Cicatrizes"

Esta seção documenta os prompts testados no NotebookLM, as respostas obtidas e as lições aprendidas com cada iteração.

---

### 🧪 Sessão 1: Entendendo a Arquitetura Transformer

**Contexto:** Comecei com perguntas diretas para mapear o nível de profundidade que o NotebookLM conseguia extrair das fontes.

---

#### Prompt 1.1 (versão inicial — muito vaga)
```
O que é o Transformer?
```

**Resposta obtida:** Resposta genérica sobre o artigo "Attention Is All You Need", mencionando que eliminou recorrência e convoluções. Citou a fonte corretamente, mas sem profundidade.

**Problema identificado:** Pergunta aberta demais. O modelo ficou na superfície sem entrar em mecanismos internos.

---

#### Prompt 1.2 (versão refinada — mais específica)
```
Com base no artigo "Attention Is All You Need", explique passo a passo 
como o mecanismo de self-attention calcula a relação entre tokens. 
Inclua as matrizes Q, K e V na explicação.
```

**Resposta obtida:** Explicação muito mais rica. O NotebookLM extraiu a fórmula de atenção, explicou que Q (Query), K (Key) e V (Value) são projeções lineares da entrada, e descreveu como o produto escalar Q·Kᵀ dividido pela raiz de dk gera os pesos de atenção. Citou páginas específicas do artigo.

**Lição aprendida:** ✅ Ser específico sobre o mecanismo desejado e mencionar elementos técnicos no prompt melhora drasticamente a qualidade da resposta.

---

#### Prompt 1.3 (teste de analogia — para facilitar revisão)
```
Crie uma analogia do dia a dia para explicar o mecanismo de self-attention 
de forma que alguém sem background em ML possa entender.
```

**Resposta obtida:** O modelo criou a analogia de uma reunião de equipe: cada participante (token) presta mais atenção a colegas mais relevantes para o assunto em pauta. A relevância é calculada automaticamente com base no contexto. A analogia foi citada com base na fonte, mas adaptada criativamente.

**Problema identificado:** ⚠️ O NotebookLM às vezes misturou a analogia com afirmações técnicas sem deixar claro onde termina a metáfora. Solução: pedir explicitamente que separe "analogia" de "explicação técnica".

---

### 🧪 Sessão 2: Treinamento e Alinhamento de LLMs

---

#### Prompt 2.1 (comparação entre técnicas)
```
Compare as técnicas de pré-treino, fine-tuning supervisionado e RLHF 
descritas nas fontes disponíveis. Quais são as vantagens e desvantagens de cada abordagem?
```

**Resposta obtida:** Excelente resposta estruturada em três blocos, citando o artigo do GPT-3 para pré-treino e o Constitutional AI para RLHF. O modelo identificou corretamente que RLHF requer feedback humano mais caro, enquanto Constitutional AI (CAI) usa o próprio modelo para gerar feedback.

**Lição aprendida:** ✅ Perguntas comparativas funcionam muito bem quando há múltiplas fontes cobrindo o mesmo tema de ângulos diferentes.

---

#### Prompt 2.2 (tentativa de extrair número específico — com dificuldade)
```
Quantos parâmetros o GPT-3 possui e como isso se compara com modelos anteriores?
```

**Resposta obtida:** Primeiro resposta: o modelo hesitou e disse "por volta de 175 bilhões de parâmetros, conforme mencionado no artigo". Na segunda tentativa, com a instrução "cite a página exata", confirmou a informação com referência à seção 2.1 do paper.

**Problema identificado (Cicatriz 🔴):** O NotebookLM às vezes apresenta números sem citar a fonte específica. **Solução:** Sempre incluir "cite a seção/página exata" em perguntas sobre dados quantitativos. Isso força o modelo a ser mais rigoroso.

---

#### Prompt 2.3 (refinado com instrução de citação)
```
Com base no artigo do GPT-3 (Brown et al., 2020), quais são os tamanhos 
dos modelos testados? Liste os parâmetros em ordem crescente e cite 
a tabela ou seção onde essa informação aparece.
```

**Resposta obtida:** Resposta precisa com a tabela de modelos (Small, Medium, Large, XL, 2.7B, 6.7B, 13B, 175B) e referência à Tabela 2.1 do artigo. Muito melhor.

---

### 🧪 Sessão 3: Prompt Engineering — Aprendendo com o Guia

---

#### Prompt 3.1 (identificar técnicas principais)
```
Quais são as principais técnicas de prompt engineering descritas no 
Prompt Engineering Guide? Liste-as com uma descrição de duas linhas cada.
```

**Resposta obtida:** Lista estruturada com: Zero-shot, Few-shot, Chain-of-Thought (CoT), Self-Consistency, Tree of Thoughts, ReAct, e Directional Stimulus Prompting. Cada técnica com descrição sucinta e referência à seção do guia.

---

#### Prompt 3.2 (aplicação prática — geração de exemplo)
```
Com base nas técnicas de Chain-of-Thought descritas na fonte, 
crie um exemplo de prompt CoT para resolver o seguinte problema:
"Uma loja vendeu 150 camisetas na segunda, o dobro na terça, 
e metade do total dos dois dias na quarta. Quantas camisetas foram vendidas no total?"
```

**Resposta obtida:** O modelo gerou um prompt CoT bem estruturado com etapas de raciocínio explícitas. Interessante notar que o NotebookLM "aplicou" a técnica da fonte para gerar o exemplo, funcionando como uma ponte entre teoria e prática.

**Problema identificado (Cicatriz 🔴):** Quando peço que o NotebookLM "crie" exemplos não presentes nas fontes, ele às vezes confunde o que está nas fontes com o que ele mesmo gerou. **Solução:** Pedir explicitamente: "Separe claramente o que vem das fontes do que você está gerando como exemplo novo."

---

#### Prompt 3.3 (troubleshooting — resposta muito longa)
```
Resuma em no máximo 5 bullet points as limitações do prompting 
descritas no guia, focando apenas em limitações técnicas (não éticas).
```

**Problema anterior:** Versão sem "5 bullet points" e "apenas limitações técnicas" gerou um texto de 800 palavras cobrindo tudo.

**Resposta com refinamento:** 5 bullets concisos e precisos sobre sensibilidade a variações mínimas de wording, custo computacional de técnicas como CoT, dependência do tamanho do modelo, inconsistência entre runs, e dificuldade de reprodutibilidade.

**Lição aprendida:** ✅ Sempre definir formato de saída (bullet points, tabela, parágrafos), tamanho máximo e escopo temático.

---

## 📖 Miniguia de Estudo — Entrega Final

---

### 1. Resumos Estruturados

#### 1.1 Arquitetura Transformer

O Transformer, introduzido em 2017, abandonou arquiteturas recorrentes (RNNs, LSTMs) e convolucionais em favor de um mecanismo de **atenção** puro. Sua estrutura é composta por:

- **Encoder:** Processa a sequência de entrada, gerando representações contextuais para cada token
- **Decoder:** Gera a saída token a token, usando atenção sobre as representações do encoder
- **Multi-Head Attention:** Permite que o modelo aprenda diferentes tipos de relações em paralelo
- **Feed-Forward Networks:** Transformações não-lineares aplicadas após cada camada de atenção
- **Positional Encoding:** Injeta informação de posição, já que o modelo não tem recorrência

O mecanismo de atenção calcula: `Attention(Q, K, V) = softmax(QKᵀ / √dk) · V`

---

#### 1.2 Treinamento de LLMs — Do Pré-treino ao Alinhamento

```
FASE 1: Pré-treino
─────────────────
Dataset massivo (web, livros, código)
         ↓
Objetivo: prever próximo token (causal LM)
         ↓
Parâmetros aprendidos: billions de pesos

FASE 2: Fine-tuning Supervisionado (SFT)
────────────────────────────────────────
Dataset curado (pares pergunta-resposta)
         ↓
Modelo aprende formato de conversação

FASE 3: RLHF / Constitutional AI
──────────────────────────────────
Feedback humano ou princípios (constituição)
         ↓
Reward Model treinado
         ↓
PPO ou outros algoritmos de RL ajustam o modelo
         ↓
Modelo mais útil, inofensivo e honesto
```

---

#### 1.3 Few-Shot Learning e Emergência

O GPT-3 demonstrou que modelos suficientemente grandes exibem **capacidades emergentes** — comportamentos que surgem apenas acima de certas escalas de parâmetros:

- **Zero-shot:** O modelo executa tarefas apenas com a instrução, sem exemplos
- **One-shot:** Um único exemplo é fornecido no prompt
- **Few-shot:** Múltiplos exemplos no contexto guiam o comportamento

Isso sugere que muitas capacidades "aparecem" com escala, sem treinamento específico para a tarefa.

---

#### 1.4 Técnicas de Prompt Engineering

| Técnica | Quando Usar | Exemplo de Aplicação |
|---------|-------------|----------------------|
| Zero-shot | Tarefas simples e bem definidas | Classificação de sentimento direto |
| Few-shot | Tarefas com formato específico | Extração de dados estruturados |
| Chain-of-Thought | Problemas multi-etapa e raciocínio | Matemática, lógica, planejamento |
| Self-Consistency | Reduzir variabilidade em respostas | Geração múltipla + votação majoritária |
| Tree of Thoughts | Exploração de soluções alternativas | Problemas combinatoriais |
| ReAct | Ação + raciocínio com ferramentas | Agentes que consultam APIs |

---

### 2. Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| **LLM** | Large Language Model — modelo de linguagem com bilhões de parâmetros treinado em dados massivos |
| **Token** | Unidade básica de texto processada pelo modelo (pode ser uma palavra, parte de palavra ou caractere) |
| **Self-Attention** | Mecanismo que permite a cada token "prestar atenção" a outros tokens na sequência para capturar dependências contextuais |
| **Transformer** | Arquitetura de rede neural baseada exclusivamente em mecanismos de atenção, sem recorrência |
| **Pré-treino** | Fase inicial de treinamento em grandes corpora com objetivo de modelagem de linguagem |
| **Fine-tuning** | Adaptação de um modelo pré-treinado para uma tarefa específica com dados menores e rotulados |
| **RLHF** | Reinforcement Learning from Human Feedback — técnica de alinhamento usando feedback humano como sinal de recompensa |
| **Constitutional AI** | Abordagem da Anthropic que usa princípios explícitos (uma "constituição") para guiar o alinhamento sem tanto feedback humano manual |
| **Zero-shot** | Capacidade de executar tarefas sem exemplos no prompt, apenas com instrução natural |
| **Few-shot** | Uso de poucos exemplos no contexto (prompt) para guiar o comportamento do modelo |
| **Chain-of-Thought** | Técnica de prompting que instrui o modelo a mostrar o raciocínio intermediário antes da resposta final |
| **Emergência** | Fenômeno pelo qual capacidades inesperadas surgem em modelos acima de certas escalas |
| **Alucinação** | Fenômeno em que o modelo gera informações factualmente incorretas com aparente confiança |
| **Embeddings** | Representações vetoriais densas de tokens em espaço de alta dimensão |
| **Temperatura** | Hiperparâmetro que controla a aleatoriedade das amostras geradas pelo modelo |
| **Context Window** | Quantidade máxima de tokens que o modelo pode processar em uma única inferência |
| **Reward Model** | Modelo auxiliar treinado para prever preferências humanas, usado no RLHF |
| **PPO** | Proximal Policy Optimization — algoritmo de RL comumente usado na fase de alinhamento |
| **Multi-Head Attention** | Versão do mecanismo de atenção com múltiplas "cabeças" paralelas que capturam diferentes tipos de relações |
| **Positional Encoding** | Técnica para injetar informação de posição em sequências processadas por Transformers |

---

### 3. Prompts Reutilizáveis para Revisão Futura

Estes prompts foram validados durante o estudo e podem ser reutilizados com novos materiais no NotebookLM:

---

#### 🔄 Prompt de Mapa Conceitual
```
Com base nas fontes disponíveis, crie um mapa conceitual textual do tema [TEMA].
Liste os conceitos centrais, suas relações e hierarquias. 
Use o formato: CONCEITO → relação → CONCEITO.
Cite a fonte de cada relação.
```

---

#### 🔄 Prompt de Explicação em Camadas
```
Explique [CONCEITO] em três níveis de profundidade:
1. Para leigos (sem jargão técnico, máximo 3 linhas)
2. Para estudantes de tecnologia (conceitos básicos, máximo 5 linhas)
3. Para especialistas (detalhes técnicos completos, incluindo fórmulas se relevante)
Cite as fontes utilizadas para cada nível.
```

---

#### 🔄 Prompt de Comparação Estruturada
```
Compare [CONCEITO A] e [CONCEITO B] usando as fontes disponíveis.
Estruture a resposta com:
- Semelhanças (mínimo 3)
- Diferenças fundamentais (mínimo 3)
- Quando usar cada um
- Limitações de cada abordagem
```

---

#### 🔄 Prompt de Síntese de Controvérsias
```
Quais são os principais debates e controvérsias em torno de [TEMA] 
mencionados nas fontes? Liste os argumentos de diferentes perspectivas.
Não tome partido, apenas apresente os pontos de vista com suas respectivas fontes.
```

---

#### 🔄 Prompt de Quiz de Revisão
```
Com base nas fontes disponíveis sobre [TEMA], crie 10 perguntas de revisão 
no estilo vestibular (múltipla escolha ou verdadeiro/falso).
Para cada pergunta, forneça a resposta correta e a justificativa citando 
a seção específica da fonte.
```

---

#### 🔄 Prompt de Aplicação Prática
```
Para cada conceito principal de [TEMA] nas fontes, sugira um caso de uso 
prático no mercado de trabalho. Formato:
CONCEITO → Aplicação prática → Exemplo real ou hipotético → Habilidade desenvolvida
```

---

#### 🔄 Prompt de Verificação Factual
```
Tenho a seguinte afirmação sobre [TEMA]: "[AFIRMAÇÃO]"
Esta informação está presente nas fontes carregadas? 
Se sim, cite a página/seção exata.
Se não, diga claramente que não está nas fontes.
Não complete com conhecimento externo.
```

---

## 🎯 Reflexões Finais

### O que funcionou bem com o NotebookLM

- **Prompts específicos e estruturados** geraram respostas muito mais ricas do que perguntas abertas
- **Solicitar citações de fontes** aumentou significativamente a confiabilidade das respostas
- **Comparações entre fontes** funcionaram excelentemente quando múltiplos documentos cobriam o mesmo tema
- **Definir o formato de saída** (bullet points, tabela, lista numerada) garantiu respostas mais utilizáveis

### Limitações Encontradas

- O NotebookLM não distingue claramente o que está nas fontes do que ele "infere" sem instrução explícita
- Perguntas muito abertas produzem respostas superficiais e genéricas
- Para dados quantitativos, sempre é necessário solicitar a citação exata para evitar paráfrases imprecisas
- O modelo às vezes não sinaliza quando uma informação não está nas fontes — é preciso perguntar explicitamente

### Lições de Prompt Engineering

1. **Seja específico sobre o mecanismo ou conceito desejado**
2. **Defina sempre o formato e tamanho da resposta**
3. **Peça citações de páginas/seções para dados importantes**
4. **Use prompts de comparação para extrair mais valor de múltiplas fontes**
5. **Itere e refine — a primeira versão raramente é a melhor**

---

## 🔗 Referências Completas

1. Vaswani, A. et al. (2017). *Attention Is All You Need*. arXiv:1706.03762
2. Brown, T. et al. (2020). *Language Models are Few-Shot Learners*. arXiv:2005.14165
3. Bai, Y. et al. (2022). *Constitutional AI: Harmlessness from AI Feedback*. arXiv:2212.08073
4. Zhao, W. et al. (2023). *A Survey of Large Language Models*. arXiv:2303.18223
5. DAIR.AI (2023). *Prompt Engineering Guide*. https://www.promptingguide.ai/

---

*Projeto desenvolvido para a DIO · Explorando IA Generativa com NotebookLM como ferramenta de aprendizagem ativa*
