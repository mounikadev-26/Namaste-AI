# Namaste AI – Season 1, Episode 03

## Does ChatGPT Know or Does It Guess?

## 1. Overview

This episode explores how ChatGPT generates responses, how Large Language Models (LLMs) differ from Google Search, and why AI-generated answers can sometimes be misleading or incorrect.

The main focus is understanding how LLMs generate responses, how they learn patterns, and how additional tools extend their capabilities.

## 2. Important Concepts & Theory

### 2.1 Google Search vs ChatGPT

**Google Search – Retrieval**

When we search on Google:

1. Google receives the search query.
2. It searches its indexed webpages.
3. It ranks relevant documents.
4. It returns links to the information sources.

**ChatGPT – Generation**

When we provide a prompt to ChatGPT:

1. The model processes the prompt.
2. It uses patterns learned during training.
3. It generates its own version of the answer.

| Google Search                   | ChatGPT                                  |
| ------------------------------- | ---------------------------------------- |
| Searches an index               | Generates responses                      |
| Retrieves existing information  | Uses learned patterns                    |
| Returns relevant webpages       | Provides ready-made answers              |
| Allows users to inspect sources | Sources may not be visible automatically |

**Key difference:** Google primarily retrieves information, whereas ChatGPT generates responses.

### 2.2 Google Indexing

Google indexing is the process of storing and organizing information from webpages in a massive digital database.

**How it works:**

1. Crawlers or spiders discover webpages across the internet.
2. Information from those webpages is collected and organized.
3. Google stores this information in its index.
4. When someone searches, Google retrieves and ranks relevant results.

An index is similar to a book's contents page. Instead of reading every page, we use the index to locate relevant information.

Some factors discussed in the episode that influence webpage identification and ranking include:

- Domain Authority
- Page Speed
- Keywords
- Average Time Spent (Retention)
- Backlinks
- Meta Tags
- Content Date
- SEO practices

**Important:** Search engines do not guarantee the truth. Results can be outdated, and ranking may not always place the most relevant information first. However, users can inspect the websites from which information comes.

### 2.3 How LLMs Generate Responses

LLMs generate responses by predicting what words or content are likely to come next.

For example:

```text
The sun rises in the _____

Possible continuation: East
```

Another example:

```text
Roses are _____

Possible continuations: Beautiful, Red, Blue
```

The model predicts a suitable continuation based on patterns learned during training.

This is similar to autocomplete, but much more advanced.

Modern LLMs can learn complex patterns involving:

- Grammar
- Programming
- Reasoning
- Facts
- Languages
- Stories
- Mathematics
- Associations between people, places, events and ideas

The generated response is based on learned patterns and probability scores.

### 2.4 What Knowledge Does an LLM Contain?

LLMs are trained using neural networks containing large collections of numerical values called **parameters or weights**.

These parameters help models learn patterns and relationships from training data.

When a prompt is provided, the model uses these learned patterns to generate a response.

### 2.5 Knowledge Cutoff

Every LLM has a knowledge cutoff.

It refers to the limit of information available through the model's training data.

- Models are trained using information available during their training process.
- They are not automatically trained on every new event.
- Training requires significant resources and cost.

The episode also introduces the question of how models can provide current information despite having a knowledge cutoff. This is discussed as a topic to explore further.

### 2.6 Base Model

A base model is the foundational model trained to predict the next word or token.

It is the raw, core artificial intelligence trained using large amounts of text from sources such as the internet, books and articles.

Think of it as a highly advanced autocomplete system.

A modern AI assistant is built on top of a base model with additional capabilities such as:

- Tool Access
- Human Feedback
- Security and Authentication
- Web Search
- Guardrails
- Content Filters
- Conversation Management
- System Instructions

**Analogy:**

- Car = ChatGPT (AI Assistant)
- Engine = Base Model

The base model provides the foundation, while additional capabilities make it a useful AI assistant.

### 2.7 Training vs Inference

These are two important stages in how artificial intelligence works.

**Training – Learning Phase**

- The model processes large amounts of training data.
- It learns rules, patterns and relationships.

**Inference – Working Phase**

- A trained model receives a prompt.
- It uses its learned knowledge to process the input.
- It generates a response or makes a prediction.

**Basic representation:**

```text
Training:
Data → Learning Patterns → Trained Model

Inference:
Prompt → Trained Model → Response
```

### 2.8 Why Models Are Fake Fluent – Hallucination

An AI hallucination occurs when an AI model makes up information and presents it as a fact.

An LLM may generate a confident and well-structured answer even when the information is incorrect.

The model is not necessarily trying to lie. It generates responses based on learned patterns and predictions.

Reasons discussed in the episode include:

- Insufficient knowledge
- Ambiguous information
- No new data
- False assumptions
- Unreliable patterns
- Models being optimized to answer

**Important takeaway:**

Language quality and factual accuracy are separate dimensions.

A confident answer does not necessarily mean a correct answer.

### 2.9 Why Models Sometimes Say "I Don't Know"

Models may sometimes respond that they do not have reliable information instead of generating an answer.

Factors discussed in the episode include:

- Weak pattern systems
- Instructions
- Tool requirements
- Prompt wording

These factors can influence whether a model generates an answer or indicates that it does not have sufficient information.

### 2.10 Confidence as Evidence

Humans often use confidence as evidence of correctness.

When someone gives an answer very confidently, we may assume that the answer is true.

The same problem occurs with AI-generated responses.

A model can sound confident without having sufficient evidence to support its answer.

**How can we reduce overconfident answers?**

- Ask for proof.
- Request sources for the response.
- Ask the model to identify uncertainties.
- Tell it to answer only when it has sufficient confidence.

These approaches can help reduce unsupported answers, but they do not guarantee correctness.

### 2.11 How Tools Extend LLM Capabilities

Tools provide additional capabilities to LLMs.

Examples discussed in the episode include:

- Web Search
- APIs
- Databases
- Email
- Calendar
- Location
- Weather
- Code Execution
- Internal Documents
- Files

Without tools, an LLM does not automatically have access to external information such as private files, emails, databases or other connected services.

Tools make AI assistants more capable by allowing them to access external information and perform actions.

### 2.12 RAG – Retrieval-Augmented Generation

RAG stands for **Retrieval-Augmented Generation**.

It combines external information retrieval with LLM generation.

- **Retrieval:** Provides relevant external information and evidence.
- **Generation:** Uses the available information to generate a natural-language response.

**Basic concept:**

```text
Web Search + LLM = RAG

Retrieval → External Evidence
Generation → Natural Language Response
```

RAG is an important concept for building personal and real-world AI applications because it combines external information with the language-generation capabilities of LLMs.

### 2.13 Does an AI Model Have Self-Awareness?

An LLM can provide certain information about itself, such as its model identity, knowledge cutoff, deployment and ownership.

However, this does not mean that it has complete self-awareness.

According to the episode, an LLM's responses can be influenced by four sources:

1. **Training Data:** Information and patterns learned during training.
2. **Context:** Information available in the current conversation.
3. **System Prompt / Instructions:** Instructions that guide the model's behaviour.
4. **Tools:** Additional capabilities that provide information or perform actions.

These sources help turn a base model into a more capable, instruction-tuned assistant.

## 3. Important Technical Learnings

| Term                   | Explanation                                                  |
| ---------------------- | ------------------------------------------------------------ |
| Retrieval              | Finding relevant existing information                        |
| Generation             | Producing responses using learned patterns                   |
| Indexing               | Storing and organizing webpage information                   |
| Crawlers / Spiders     | Discovering webpages                                         |
| Parameters / Weights   | Numerical values in a neural network                         |
| Knowledge Cutoff       | Limit of the model's original training knowledge             |
| Base Model             | Foundational model trained to predict the next word or token |
| Training               | Learning patterns from data                                  |
| Inference              | Generating responses using a trained model                   |
| Hallucination          | Generating incorrect or fabricated information               |
| Confidence as Evidence | Treating a confident answer as proof of correctness          |
| Tools                  | External capabilities available to an AI assistant           |
| RAG                    | Retrieval-Augmented Generation                               |

## 4. Practical Learning Outcomes

After completing this episode, I understood:

- How Google Search retrieves information using indexing.
- How LLMs generate responses using learned patterns.
- Why LLMs are more advanced than ordinary autocomplete.
- What parameters and weights represent.
- What a knowledge cutoff means.
- The difference between a base model and an AI assistant.
- The difference between training and inference.
- Why hallucinations occur.
- Why confidence does not guarantee factual accuracy.
- How tools extend LLM capabilities.
- How retrieval and generation work together through RAG.
- What information sources influence an LLM's responses.

## 5. Key Takeaways

1. Google Search retrieves information, whereas LLMs generate responses.
2. LLMs predict likely continuations using learned patterns and probabilities.
3. A base model is the foundation of a modern AI assistant.
4. Training and inference are two different stages of AI.
5. Fluent and confident responses are not always factually correct.
6. Tools extend the capabilities of LLMs.
7. RAG combines retrieval with generation to provide responses using external evidence.
8. An LLM's responses depend on training data, context, system instructions and available tools.
