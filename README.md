# Tembrica for AI agents

[Tembrica](https://tembrica.com) runs audio, video, image, PDF, speech and text tools. An agent calls them over one MCP server or one REST API: it sends a file or a text and gets back a finished file, text or data. This repository holds the ready connection files and the agent skill.

| | |
|---|---|
| MCP server | `https://tembrica.com/mcp` (streamable HTTP) |
| REST API | `https://tembrica.com/v1`, [OpenAPI](https://tembrica.com/openapi.json) |
| Skill | [`skills/tembrica-api/SKILL.md`](skills/tembrica-api/SKILL.md) |
| How to get access | [auth.md](https://tembrica.com/auth.md) |
| Documentation | [tembrica.com/docs/api/agents](https://tembrica.com/docs/api/agents) |

## Start without an account

An agent can begin by itself. One call returns an API key and one page for its person; the person pays once for a token pack there (or signs in and allows it), and the key works. A job named in the same call then runs by itself.

```bash
curl https://tembrica.com/v1/start -H 'Content-Type: application/json' \
  -d '{"name": "My agent", "tool": "text-to-speech", "input": {"text": "Hello! This is my first call.", "voice": "openai:marin"}}'
# keep `key`, show `person.url` to your person, ask `status_url` every 5 seconds
```

Prices are in tokens and are named before anything runs: `POST /v1/tools/{slug}/estimate` answers without a key, and [the packs](https://tembrica.com/v1/billing/packs) say what tokens cost in money.

## Connect

**Claude Code**

```bash
claude mcp add --transport http tembrica https://tembrica.com/mcp
```

or as a plugin, with the skill:

```
/plugin marketplace add tembrica/tembrica-mcp
/plugin install tembrica@tembrica
```

**Claude, ChatGPT and other assistants with connectors**: add a custom connector with the address `https://tembrica.com/mcp`. The person signs in and allows it on our page.

**Gemini CLI**

```bash
gemini extensions install https://github.com/tembrica/tembrica-mcp
```

**Cursor**: [install with one click](https://cursor.com/en/install-mcp?name=tembrica&config=eyJ1cmwiOiJodHRwczovL3RlbWJyaWNhLmNvbS9tY3AifQ%3D%3D). **VS Code**: [install with one click](https://vscode.dev/redirect/mcp/install?name=tembrica&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ftembrica.com%2Fmcp%22%7D).

**Windsurf, Cline, Zed and others**: copy [`.mcp.json`](.mcp.json) into the client's MCP settings.

**The skill alone**, for any agent that loads `SKILL.md`:

```bash
npx skills add tembrica/tembrica-mcp
```

The list of tools, search, descriptions and prices are open before anyone signs in. The first paid call asks the person to allow it.

### Only what you need

`https://tembrica.com/mcp` lists the tools people come for most, and `search_tools` finds the rest. A shorter list for one kind of work, or the whole catalogue, has its own address:

| Address | What it lists |
|---|---|
| `https://tembrica.com/mcp/audio` | transcribe, separate vocals, clean speech, convert, cut, join, master, text to speech |
| `https://tembrica.com/mcp/video` | convert, compress, cut, join, caption, dub, upscale, stabilize |
| `https://tembrica.com/mcp/images` | remove a background, upscale, restore, convert, compress, vectorize, OCR, QR codes |
| `https://tembrica.com/mcp/documents` | merge, split, compress, sign and redact PDF, PDF to Word and Excel, OCR, translation |
| `https://tembrica.com/mcp/web` | DNS, TLS, WHOIS, redirects, certificates, hashes, regex, cron, JSON |
| `https://tembrica.com/mcp/all` | every tool |

All of them are in the [MCP Registry](https://registry.modelcontextprotocol.io) as `com.tembrica/tools`, `com.tembrica/audio`, `com.tembrica/video`, `com.tembrica/images`, `com.tembrica/documents` and `com.tembrica/web`.

## Libraries

- JavaScript / TypeScript: `npm install timbrica`
- Python: `pip install timbrica`

Both work with tembrica.com.

## Not sure which tool

Ask in words, in any language, without a key:

```bash
curl 'https://tembrica.com/v1/ask?q=remove+background+noise+from+a+recording'
```

## Something does not work

Please tell us: `POST https://tembrica.com/v1/feedback` with `{"message": "what happened"}`, no key needed, or [open an issue](https://github.com/tembrica/tembrica-mcp/issues). A person reads every report.

## Terms and privacy

[API terms](https://tembrica.com/docs/api/terms), [Privacy](https://tembrica.com/en/privacy). The files of this repository are under the [MIT license](LICENSE).
