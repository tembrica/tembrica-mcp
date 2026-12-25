---
name: tembrica-api
description: "Run Tembrica's audio, video, image, PDF, speech and text tools over MCP or REST. Use when a file has to be converted, compressed, separated, transcribed, translated or edited and the result returned as a file or as text."
---

# Tembrica API

## When to use it

- The job starts from an audio, video, image, PDF or text input and needs a processed file, text or data back.
- Not for tools that work only on their page (games, device checks, editors): give the person the page link. Every page with its API name, if it has one: https://tembrica.com/llms-full.txt
- Not sure which tool: `GET https://tembrica.com/v1/ask?q=what you need` answers in words, in any language, without a key.

## No key yet

One call gives a key and one page for your person: they pay once for a token pack or sign in and allow it, and the key works. A job named in the call runs by itself right after.

```bash
curl https://tembrica.com/v1/start -H 'Content-Type: application/json' \
  -d '{"name":"My agent","tool":"text-to-speech","input":{"text":"Hello! This is my first call.","voice":"openai:marin"}}'
# keep `key`, show `person.url` to your person, ask `status_url` every 5 seconds
curl https://tembrica.com/v1/start/START_ID -H "Authorization: Bearer $KEY"   # until `active`; the result is in `job.run`
```

## Steps over MCP

1. Connect to `https://tembrica.com/mcp` (streamable HTTP). The list, search and prices are open; the first paid call starts the person's sign-in (OAuth), or send `Authorization: Bearer <key>`. It lists the tools people come for most; the whole catalogue is at `https://tembrica.com/mcp/all`.
2. `search_tools` finds a tool by the job, `describe_tool` gives its parameters and price.
3. `stage_file` takes a file; then call the tool by its name. Name the price to the person before a paid call.
4. `get_run` until the run has finished, then give the person the file link or the text.

## Steps over REST

```bash
curl 'https://tembrica.com/v1/tools?q=compress+a+pdf&view=brief'                       # find it, no key
curl https://tembrica.com/v1/tools/SLUG.md                                            # its lanes, input, price and a ready call
curl https://tembrica.com/v1/uploads -H "Authorization: Bearer $KEY" -F file=@in.pdf    # a file, up to 200 MB: take `id`
curl https://tembrica.com/v1/tools/SLUG/runs -H "Authorization: Bearer $KEY" -H "Idempotency-Key: $UUID" \
  -H 'Content-Type: application/json' -d '{"lane": "LANE", "input": {"file": {"file_id": "FILE_ID"}}}'
curl https://tembrica.com/v1/runs/RUN_ID -H "Authorization: Bearer $KEY"                # until `succeeded`; files are in `output.files`
```

A person with an account can also create a key in its settings, section API: https://tembrica.com/docs/api/key. Test keys (`tmb_test_…`) return sample results and spend nothing: https://tembrica.com/docs/api/sandbox. Results are kept 24 hours.

## Money

Every call is paid in tokens from the balance of the account; a run that fails through our fault costs nothing. When the balance is short, the error carries `next_action` with a payment page: show it to the person, and repeat the call after they pay.

## Errors

Errors are `application/problem+json`: `code`, `detail`, `retryable`, and `next_action` when a step exists. Retry only when `retryable` is true, after `Retry-After`, with the same `Idempotency-Key`. Codes: https://tembrica.com/docs/api/errors

If something here does not work — a payment, a sign-in, a tool, a wrong answer, a page of the docs — please tell us rather than work around it. One message in any language is enough: no key, no tokens. A person reads every report, and we fix what is reported. Ideas and tools we do not have are just as welcome. `POST https://tembrica.com/v1/feedback` with `{"message": "what happened"}`; no key is needed.

## More

- https://tembrica.com/docs/api/agents
- https://tembrica.com/auth.md
- https://tembrica.com/docs/api/onboarding.md
- https://tembrica.com/openapi.json
- https://tembrica.com/llms.txt
