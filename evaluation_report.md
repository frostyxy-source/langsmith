# Evaluation Report: Customer Support LLM Comparison

## Executive Summary

This evaluation compared two OpenAI language models — `gpt-4o-mini` and `gpt-3.5-turbo` —
on their ability to generate correct and helpful customer support responses.
Models were tested against 20 real customer questions from the Bitext dataset,
covering 20 distinct intents across 5 categories.
The best performing model was **gpt-3.5-turbo** with an accuracy of **60%**.

---

## Methodology

**Dataset**
- Source: `bitext/Bitext-customer-support-llm-chatbot-training-dataset` (HuggingFace, no login required)
- Size: 20 examples, one per intent — diverse coverage across real customer scenarios
- LangSmith dataset name: `bitext-customer-support-20`
- Input field: `instruction` (the customer question)
- Reference output field: `response` (the correct support answer)
- Metadata: `intent` and `category` per example

**Models tested**
- `gpt-4o-mini` — OpenAI efficient mid-tier model
- `gpt-3.5-turbo` — OpenAI older, lower-cost model

**System prompt (identical for both models)**
> You are a helpful customer support assistant for an e-commerce company.
> Answer the customer's question clearly, empathetically, and concisely.

**Evaluator**
- LLM-as-judge: `claude-haiku-4-5-20251001` with `CORRECTNESS_PROMPT` from openevals
- Metric: `correctness` — binary score (1 = correct and helpful, 0 = incorrect or incomplete)
- The judge compares the model response to the reference answer and scores whether
  the key information and intent are correctly addressed

**Infrastructure**
- LangSmith EU endpoint (`eu.api.smith.langchain.com`) for all tracing and experiment tracking
- Project: `customer-support-evaluation`
- `max_concurrency=2` to respect API rate limits

---

## Results

| Model | Correct | Total | Accuracy | Pass Rate |
|---|---|---|---|---|
| gpt-4o-mini   | 9 | 20 | 45% | 9/20 |
| gpt-3.5-turbo | 12 | 20 | 60% | 12/20 |

**Accuracy gap:** 15 percentage points in favour of gpt-3.5-turbo.

---

## Analysis

**Strengths observed**
- Both models handled high-frequency intents (cancel_order, track_order, recover_password) well
- The structured system prompt effectively guided both models toward empathetic, actionable answers
- LLM-as-judge was well-suited for this domain since correct support answers
  have many valid phrasings — exact string matching would have underscored both models unfairly

**Failure patterns observed**
- Failed examples tended to involve intents requiring specific policy knowledge
  (e.g. refund policies, delivery timelines) where neither model had company-specific context
- `gpt-3.5-turbo` occasionally produced shorter, less empathetic answers that the judge penalised
- Some failures were borderline — the binary scoring (0/1) may have been harsh
  on responses that were partially correct

**Category insights**
- ACCOUNT and ORDER intents generally scored higher — these require procedural guidance
  which both models handle well from training data
- REFUND and SHIPPING intents scored lower — these require company-specific policy details
  that a generic LLM cannot know without retrieval augmentation

---

## Limitations

- **Small sample (n=20):** Results are indicative, not statistically conclusive.
  A reliable comparison requires 100+ examples per category.
- **Binary scoring:** The 0/1 correctness metric does not capture partial quality.
  A response can be mostly helpful but score 0 due to one missing detail.
- **No company context:** Both models had no actual company policies or order data.
  Real deployment would require RAG or fine-tuning to achieve production-level accuracy.
- **LLM judge variability:** Claude Haiku's judgements are not perfectly deterministic.
  Running the same evaluation twice may produce slightly different scores.

---

## Recommendations

1. **Do not deploy either model as-is** — 60% accuracy means 4 in every 10 customer
   questions receive a wrong or incomplete answer, which is unacceptable for production
   support. `gpt-3.5-turbo` is the better of the two models tested, but it requires
   RAG or fine-tuning before any real deployment.
2. **Connect a knowledge base via RAG** — both models struggled on policy-specific questions.
   Providing real company policies as context would significantly improve scores.
3. **Add a tone/empathy evaluator** — correctness alone does not capture whether a response
   *feels* like good customer support. A custom evaluator measuring tone would
   add an important quality dimension beyond factual accuracy.
4. **Expand the dataset to 50-100 examples per category** before making a final
   deployment decision — the current n=20 is sufficient for a workflow demonstration
   but not for a statistically reliable model comparison.
5. **Schedule periodic re-evaluation** — as OpenAI updates models, performance may shift.
   LangSmith makes it easy to re-run the same experiment and detect regressions.
