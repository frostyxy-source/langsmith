# LangSmith Lab: Customer Support LLM Evaluation

## Domain & Dataset

This lab evaluates how well two LLMs answer real customer support questions.
The dataset comes from [`bitext/Bitext-customer-support-llm-chatbot-training-dataset`](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset) on HuggingFace — 20 examples were selected, one per intent, covering categories like ORDER, REFUND, ACCOUNT, SHIPPING, and CONTACT.

## Approach

- Loaded the dataset from HuggingFace using `load_dataset()` — no manual downloads
- Uploaded 20 diverse examples to LangSmith as a reusable dataset
- Ran two models (`gpt-4o-mini` and `gpt-3.5-turbo`) against the same dataset
- Used Claude Haiku as an LLM-as-judge to score correctness of each response
- Analysed results by model, category, and intent

## How to Run

1. Clone or download this folder
2. Create a `.env` file with your API keys:
```
LANGSMITH_API_KEY=your_key
OPENAI_API_KEY=your_key
ANTHROPIC_API_KEY=your_key
```
3. Open `lab_langsmith.ipynb` and run all cells top to bottom

## Key Finding

`gpt-3.5-turbo` (60% accuracy) outperformed `gpt-4o-mini` (45% accuracy) on this task.
However, `gpt-4o-mini` is **3x cheaper** ($0.084 vs $0.220 per 1,000 queries) and delivers
better value per dollar spent (5.4 accuracy points per $1 vs 2.7 for gpt-3.5-turbo).
Full analysis is in `evaluation_report.md`. Cost-performance breakdown is in `cost_performance_report.md`.

## LangSmith Links

- Dataset: `bitext-customer-support-20` — visible in your LangSmith account under Datasets & Experiments
- Experiments: `gpt-4o-mini` and `gpt-3.5-turbo` runs are available for side-by-side comparison in the same dataset view
