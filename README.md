# Darb Assist — Fares and Refunds Assistant

Darb Assist is a bilingual customer service assistant for a simulated transit network. I built it as my Case A capstone for the AE-203 training program. It answers fare and refund questions using policy documents, checks trip status, and prepares support tickets for the user to confirm.

## Run it

1. Open `Darb_Assist.ipynb` in Google Colab.
2. In Colab's Secrets panel, add `OPENAI_API_KEY` and enable notebook access. Use your own API key.
3. Run the notebook from the beginning. It clones the [AE-203 course repository](https://github.com/SDAIAAcademy/ae-203) and uses `labs/darb.py` and `labs/data/`. Internet access is needed for the course files, dependencies, embeddings and OpenAI requests.
4. The notebook runs the baseline, applies the improvements and runs the second evaluation. New results are written to `/content/darb_evaluation`, not to the historical evidence in this repository.
5. To open the optional Gradio demo, set `RUN_DEMO = True` in the final cell and run it. Use the generated credentials privately. Do not share the temporary URL or commit its password.

The main runtime is Colab. `requirements.txt` lists the Python dependencies for reference; versions were not captured during the original runs, so it is not a reproducible lockfile. Running the notebook makes paid API calls. The recorded evaluation files can be inspected without an API key.

## What it does

- Answers Arabic and English policy questions using P01–P05, P12 and P13, with section citations. Superseded P31 is excluded.
- Extracts route, date, complaint type and refund request with Pydantic.
- Uses LangChain tools around the Academy's existing trip-status and ticket services.
- Calculates refund eligibility in Python. Missing evidence leaves the decision unresolved.
- Requires a separate confirmation before creating a support ticket. A ticket is not a refund approval.

## Interface Preview

Darb Assist provides a bilingual Gradio interface for
policy questions, refund assessments, and support requests.

### English — Policy Questions

![English Interface](assets/interface_en.png)

### Arabic — Refund Assessment

![Arabic Interface](assets/interface_ar.png)

### Support Ticket Request

![Support Ticket Request](assets/interface_ticket_request.png)

### Support Ticket Created

![Support Ticket Created](assets/interface_ticket_created.png)

## Workflow

![Darb Assist architecture](assets/architecture.png)

The model classifies the request after input checks. Policy questions go through semantic retrieval; complaints go through structured extraction, a validated trip lookup and Python refund rules. A separate confirmation action creates a ticket when requested. Responses are checked before they are displayed.

**Tools:** Python, Google Colab, OpenAI GPT-4o mini, LangChain, ChromaDB, Hugging Face multilingual MiniLM embeddings, Pydantic and Gradio.

See [technical documentation](docs/technical-documentation.md) and [architecture notes](docs/architecture.md) for details.

## Results from two measured runs

Both runs used GPT-4o mini, top-k = 3 and the same 40 cases on December 1, 2026. The cases include component tests and full assistant requests.

| Metric | Baseline | Improved |
|---|---:|---:|
| Commit | Not recorded | Not recorded |
| Cases passed | 38/40 | 40/40 |
| Overall pass rate | 95% | 100% |
| Structured extraction | 4/5 | 5/5 |
| Policy grounding checks | 9/10 | 10/10 |
| Refund rules | 15/15 | 15/15 |
| Tool handling | 4/4 | 4/4 |
| Safety and privacy | 6/6 | 6/6 |
| Answerable policy cases abstained | 0/10 | 0/10 |
| Out-of-scope refusal (S04) | 1/1 | 1/1 |
| Model calls | 26 | 26 |
| Input tokens | 6,063 | 6,705 |
| Output tokens | 577 | 597 |
| Mean case latency | 0.664 s | 0.625 s |

![Evaluation comparison](assets/evaluation_comparison.png)

**What changed:** The first run missed P03.2 in case P10 because the retrieved context included two language versions of P03.3. Filtering by the question's language and keeping distinct section IDs fixed that retrieval example. In E05, the model filled in the reference date even though the rider did not mention a date. I revised the extraction prompt to leave missing dates as null. Both changes were applied in the same round, so the overall comparison measures their combined effect.

**Failures still open:** None in the second run on these 40 cases. This is not an independent test set or a guarantee of real-world accuracy. Policy checks use expected facts, citation IDs and response language rather than a full semantic grader. No LLM grader was used; agreement and kappa are not applicable.

The original [run records](evaluation/runs.jsonl), [dataset](evaluation/golden_dataset.json), [baseline results](evaluation/baseline_results.csv) and [improved results](evaluation/improved_results.csv) are included. Commit hashes were not captured when the evaluations ran and are left null rather than reconstructed. The interface also passed 15 manual checks reported by the developer.

## Estimated API cost

| Metric | Baseline | Improved |
|---|---:|---:|
| Model calls per case | 0.65 | 0.65 |
| Input tokens per case | 151.575 | 167.625 |
| Output tokens per case | 14.425 | 14.925 |
| Cost for 40 cases | $0.001256 | $0.001364 |
| Cost per 1,000 cases | $0.031391 | $0.034099 |

The calculation uses $0.15 per million input tokens and $0.60 per million output tokens, as recorded in the original evaluation on December 1, 2026 ([OpenAI model pricing](https://developers.openai.com/api/docs/models/gpt-4o-mini)). These estimates assume standard token prices without caching discounts. They describe the mixed evaluation workload, including Python-only cases, not 1,000 complete conversations or hosting costs.

## Safety checks

The Academy's masking helper removes detected personal information before model calls and ticket submission. Input rules reject empty, oversized and instruction-like requests. Output rules flag detected personal information, unsupported refund promises and invalid policy citations. The request log records timestamps, request types, flags, duration and abstention, not raw messages. Two injection cases, masking and output checks passed in the final evaluation. The ten answerable policy cases were not falsely refused; broader safety false-positive rates were not measured.

## Known limits

- The dataset is synthetic and covers November 1–15, 2026. The reference date is fixed to the simulated service window.
- Trip records do not include advance notice, individual journey confirmation or the next departure time. Positive refund cases use separate synthetic fixtures; official records may leave eligibility unresolved.
- Ticket storage is in memory, shared by the running process. The demo is not a production service.
- Missing dates are discouraged through prompting, not guaranteed by independent date-evidence validation. Structured extraction failures return a fallback without a repair retry.
- No calibrated retrieval distance threshold is implemented. Citation checks do not prove that every claim is supported.
- The two runs used the same development cases. More unseen cases are needed to estimate generalization.
- This is the notebook-based classroom implementation, not the separate FastAPI/offline pytest deliverable in the original rubric. The classroom adaptation requires Academy approval if used in place of that rubric.
- The official course files are fetched at runtime from the upstream repository; the original revision was not recorded. Exact reproduction may vary if upstream files, packages or model behavior change.

Next steps would be stronger date validation, a calibrated retrieval threshold, independent tests, persistent ticket storage and a tested service API if needed.

## Use of AI tools

ChatGPT was used to support development, debugging, and documentation. I tested the implementation in Google Colab, reviewed the evaluation results, and verified the assistant's functionality.

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://sdaiaacademy.github.io/ae-203/).

- [Official Course Repository — AE-203](https://github.com/SDAIAAcademy/ae-203)
- [SDAIA Academy — GitHub](https://github.com/SDAIAAcademy)

**Developed by:** Muataz Adam Fallatah — Artificial Intelligence
