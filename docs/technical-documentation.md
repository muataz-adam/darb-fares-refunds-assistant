# Technical documentation

## Data and retrieval

The notebook downloads the Academy's AE-203 repository and reads `labs/data` using `labs/darb.py`. Active Arabic and English policy sections are embedded with `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`. Chroma uses cosine distance. The baseline retrieves three results across both languages. The improved version filters by the question language and selects distinct section IDs, still returning at most three. It does not apply a calibrated distance cutoff. The answer prompt limits the model to the retrieved context and requires citations; invalid or missing citations cause abstention.

## Complaint schema and tools

`Complaint` has nullable route and date, a complaint category (delay, cancellation, overcharge or other), and a Boolean refund request. The reference date is 2026-11-15. `RequestIntent` separates policy questions, complaints and out-of-scope requests, with a ticket request flag. The improved extraction prompt forbids defaulting a missing date to the reference date.

`get_trip_status` validates route and date, then calls the official service with a one-second timeout. The model's tool arguments must exactly match the extracted complaint before execution. `create_ticket` validates the category, route, date and summary, masks detected PII and delegates to the official in-memory service. The workflow prepares a pending ticket and only `confirm_ticket` executes it on approval. The consumed pending request cannot be reused in the same sequential flow. The Gradio demo keeps pending state per session; it is not hardened against concurrent or forged requests in a production environment.

## Refund rules

P03: metro delay at least 15 minutes; bus delay at least 25 minutes; claims within 14 days; delays announced at least 24 hours in advance are excluded. P04: cancellation qualifies when the next trip on the same route leaves more than 30 minutes later. Taxi costs are not refunded. Python returns `True`, `False` or `None` (unresolved/not requested) with a reason and policy references. Positive decisions in the tests use synthetic additional fields; those fields are not returned by the official status service. The code does not verify payment card ownership or process a refund.

## Evaluation

The fixed dataset has 15 refund rule cases (7 official records and 8 synthetic boundary cases), 10 policy cases, 5 extraction cases, 4 tool cases and 6 safety cases. Automated checks compare expected fields, error strings, facts and citations. Both evaluation runs are included unchanged. The recorded token counts come from LangChain callbacks. The logs lack historical commit IDs; no IDs have been invented. The average latency includes cases that make no model calls.

## Running and maintenance

Open the notebook in Colab and run in order with an OpenAI secret. The optional Gradio launch is at the end and disabled by default in the publication copy. The original evaluation files are separate from regenerated runtime files. No package versions or upstream revision were captured at evaluation time. The release notebook was statically checked during packaging, but not rerun with live API credentials. The original source logic is preserved except for the launch placement/opt-in and minor wording corrections. See README for limitations and the original rubric distinction.
