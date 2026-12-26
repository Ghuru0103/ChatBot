# Local GGUF chat agent

The default is **Qwen2.5 1.5B Instruct Q4_K_M**, served by **llama.cpp** on CPU. The terminal client streams answers as the model writes them. The HTTP API also offers a complete-answer endpoint for other clients. Plain chat runs locally. Composio requests go to Composio only when invoked through a connector command. Telegram and WhatsApp send chat messages through their respective providers.

## Run

The bootstrap targets Linux x86-64 with curl, Python 3.13, and uv. It fetches a pinned llama.cpp release and GGUF, checks their SHA-256 digests, installs pinned Python dependencies, and generates private local API credentials.

```sh
./setup
```

Start the engine and API in separate terminals. Run one instance of each.

```sh
./run engine
./run api
```

Open a chat or ask a single question.

```sh
./run chat
./run chat "Explain why the sky looks blue in two short sentences."
```

On the build VM both services are already running on localhost as transient user services, `gguf-chat-engine.service` and `gguf-chat-api.service`. Use `systemctl --user restart gguf-chat-api` to reload connector settings. The services need to be started again after a VM reboot. The engine uses port 18081 and the chat API uses port 18082. The local API accepts a bearer token from the `CHAT_API_KEY` entry in `.env`. Keep `.env` and `runtime/engine.key` private. If you change the ports, also set `LLAMA_URL` or `CHAT_URL` as applicable.

| Endpoint | Behavior |
| --- | --- |
| `GET /health` | Returns readiness of the local model |
| `POST /chat` | Accepts `message` and an optional `session_id`, returns `answer` |
| `POST /chat/stream` | Accepts the same fields, returns one JSON object per line with a text `delta`, an `error`, or `{"done":true}` |
| `GET /webhooks/whatsapp` | Answers Meta's verification challenge when WhatsApp is configured |
| `POST /webhooks/whatsapp` | Verifies signed events and queues incoming text messages |

Use a different `session_id` for each conversation. The agent keeps one short previous exchange per session in memory. It serves one generation at a time and caps answers at 256 tokens by default. Set `MAX_REPLY_TOKENS` to adjust that limit.

## Connectors

Configure only the connectors you need in `.env`, then restart the API. See `.env.example` for the setting names. The adapters have been exercised with simulated services. Live accounts, delivery, and Meta webhook registration still need verification.

- **Telegram** uses long polling and works without a public port. Set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_ALLOWED_USER_IDS` to a comma-separated list of numeric Telegram user IDs. The bot replies to private text messages from those users. Use a dedicated bot or stop any other poller using the same bot.
- **WhatsApp** uses Meta's WhatsApp Cloud API. Set the Graph API version supported by your Meta app, the phone number ID, access token, app secret, a private verification token, and the allowed sender numbers in international format using digits only. Route public HTTPS requests for `/webhooks/whatsapp` to the local API and subscribe to message events in Meta. The VM has no public address. Keep the engine and chat endpoints local. The adapter verifies signatures and stores message IDs in SQLite to avoid processing webhook retries twice. Failed or uncertain outbound deliveries are logged.
- **Composio** uses the documented v3.1 tools execution endpoint. Set `COMPOSIO_API_KEY`, copy `composio.tools.example.json` to `composio.tools.json`, and point `COMPOSIO_TOOLS_FILE` to it. Fill in the exact slug, connected account ID, description, and JSON argument schema of each approved tool. In the local client, `/tools` lists configured tools and `/tool TOOL_SLUG {"key":"value"}` runs one with validated arguments. For trusted read-only tools, set `"auto": true` to let `/agent <question>` choose and run up to one tool. Composio is restricted to the authenticated local chat API. The project uses a single operator's accounts.

## Model check

Benchmarked on this VM with four CPU threads, a 4,096-token context, one model loaded at a time, and five short Q&A prompts after warmup. The table reports medians. Completion time includes generating each model's own answer.

| Model | First token | Full answer | Core answers correct |
| --- | ---: | ---: | ---: |
| Qwen2.5 1.5B Instruct Q4_K_M | 0.36 s | 0.58 s | 5/5 |
| Qwen3 4B Instruct 2507 Q4_K_M | 0.74 s | 2.00 s | 5/5 |

The five checks covered factual recall, a short explanation, arithmetic, a simple inference, and an antibiotics question. The 4B gave fuller explanations on the sky and common-cold prompts. The 1.5B sometimes omitted a requested explanation or sentence. This small sample measures basic usability on this VM.

Install the optional 4B model with `./setup --quality-model`. To switch, stop the current engine and run the command below. The API can keep its existing configuration.

```sh
GGUF_MODEL=models/qwen3-4b-instruct-2507-q4_k_m.gguf ./run engine
```

Reproduce the checks with `.venv/bin/python benchmark.py` and run connector tests with `.venv/bin/python -m unittest -v` after setup.

## References

- [Qwen2.5 1.5B Instruct GGUF](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF)
- [Qwen3 4B Instruct 2507 GGUF quantization](https://huggingface.co/ggufvault/Qwen3-4B-Instruct-2507-GGUF)
- [llama.cpp release used](https://github.com/ggml-org/llama.cpp/releases/tag/b13368)
- [Composio tool execution](https://docs.composio.dev/reference/api-reference/tools/postToolsExecuteByToolSlug)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [WhatsApp webhook documentation](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview)

# ChatBot
