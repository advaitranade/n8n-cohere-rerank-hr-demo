# n8n + Cohere Rerank: HR support RAG demo

An n8n workflow that tests where RAG accuracy comes from. It compares plain vector search with vector search plus **Cohere Rerank** on a synthetic HR and payroll knowledge base, then serves the reranked retrieval as a support assistant powered by **Cohere Command A**.

Companion to the article: [Retrieval Is the Product: Why Rerank Is the Cheapest Accuracy Upgrade in Enterprise RAG](https://medium.com/@advaitranade4/retrieval-is-the-product-why-rerank-is-the-cheapest-accuracy-upgrade-in-enterprise-rag-fee49744cf16)

![Workflow overview](workflow.png)

## What's inside

| Part | What it does |
| --- | --- |
| 1. Ingest policies | Builds 17 synthetic HR/payroll policies for a fictional company (Maple Ridge Logistics), including look-alike pairs, and embeds them with Cohere Embed (`embed-english-v3.0`) into an in-memory vector store. |
| 2. Retrieval benchmark | Runs 12 labelled employee questions two ways: vector search top 3, and vector search top 10 reranked by Cohere Rerank (`rerank-v3.5`) to 3. Reports Hit@1, Hit@3 and MRR. |
| 3. HR support assistant | A chat endpoint that always retrieves first (top 10, reranked to 3), then has Command A (`command-a-03-2025`) answer only from those policies or tell the employee to open an HR ticket. |

## Results from my run

| Metric (12 questions) | Vector search only | Vector + Cohere Rerank |
| --- | --- | --- |
| Right policy ranked first | 11 of 12 | 11 of 12 |
| Right policy in the top 3 sent to the model | 11 of 12 | 12 of 12 |
| Mean reciprocal rank (MRR) | 0.917 | 0.958 |

This is a small test on synthetic data. It shows how Rerank behaves, not what it will do on your corpus.

## How to run it

1. In n8n, create a **Cohere** credential with your API key and name it `Cohere account`.
2. Import `cohere-rerank-hr-support-demo.json` (Workflows > Import from file).
3. Open each Cohere node and select your credential if n8n doesn't pick it up automatically.
4. Click **Run Ingest + Benchmark**. Read the output of **Compute Retrieval Metrics**.
5. Open the chat on **Employee Question** to try the assistant.

Notes:

- The vector store is in memory, so re-run step 4 after n8n restarts.
- The **Pace for Trial Rate Limit** node waits 20 seconds per question, because Cohere trial keys allow 10 calls a minute. Delete it or set it to 0 with a production key.
- To test your own data, replace the policies in **Build HR Policy Corpus** and the labelled questions in **Load Eval Questions**.

## Built with

n8n's built-in Cohere nodes: Embeddings Cohere, Reranker Cohere and Cohere Chat Model.

Author: [Advait Ranade](https://github.com/advaitranade)
