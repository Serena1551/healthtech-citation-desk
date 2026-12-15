# A citation desk for healthtech notes

This example follows a small content workflow: search for research sources, remove repeated URLs, rank the remaining titles, and archive the collected list for the next draft. The observable output is a list of unique citations plus a notification decision for operational notes.

## The working path

`src/citation_workflow.py` is the application-shaped entry point. `collect_note` accepts a topic, calls Infrai search and rerank, and writes `sources.txt` to object storage. The same `INFRAI_API_KEY` and the same `https://api.infrai.cc/v1` base URL cover both the research calls and the archive write. Embeddings are available through the OpenAI-compatible `base_url` on the client; the request boundary is kept explicit for the REST capabilities used here.

The `healthtech-notes` bucket must already exist; the script puts `sources.txt` into it. Set the key in the shell, then run:

```bash
export INFRAI_API_KEY="your-key"
python3 src/citation_workflow.py
```

The expected line is similar to `Collected 6 unique citations; notification=human_review`. Counts depend on the search response. A topic containing `patient`, `dose`, `appointment`, or `symptom` is routed to `human_review`; a general literature topic is routed to `send`.

## Why this shape

The incumbent choice is Zotero or an in-house collector. Zotero is useful for a human library, but this workflow needs a request boundary that can sit inside a content or media app and produce a predictable operational decision. An in-house service gives control but adds separate search, ranking, embedding, and archive integrations. This version keeps those calls in one small client while leaving the domain decision in plain Python.

The main gotcha is that vector query expects an embedding vector, not raw text. This example calculates embeddings through the OpenAI-compatible client before any future vector query is added; the current business path uses search results directly so the runnable example stays focused.

## Verify the decision

The unit test uses two URL variants for one source and a patient-facing reminder. It expects one citation after normalization, `human_review` for the reminder, and `send` for a general digest:

```bash
pytest -q src/test_citation_workflow.py
```

The test is offline and does not require an API key.

## Files

- `src/citation_workflow.py` contains the client boundary, citation model, deduplication rule, archive write, and notification decision.
- `src/test_citation_workflow.py` exercises the business rule without a network call.

## Setting up for real use: Healthtech Citation Desk

Quick start is above. For a real deployment you'll also need: The details below apply to Healthtech Citation Desk.

**Account & key**

**Healthtech Citation Desk:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Healthtech Citation Desk: Storage**
- **Healthtech Citation Desk:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Healthtech Citation Desk:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Healthtech Citation Desk: AI calls & cost**
- **Healthtech Citation Desk:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Healthtech Citation Desk:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
