The language model writes the chancellery's interpretation of your orders, the replies of other powers, reports, notes and news. It does **not** decide outcomes: the engine checks every proposed change and computes results itself. A weak or failing model makes the world quieter and less articulate; it does not break the game.

## What you need

Any service with an **OpenAI-compatible API**: an address ending in `/v1`, a model name and, for online services, a key. Open **Settings → Model** and fill in three fields: *API address*, *Model*, *API key*. Then press **Test the connection**.

The **How to connect** button in Settings opens the same instructions inside the game, with a *Fill in* button that enters the address and model for you.

## Services

| Service | API address | Example model | Notes |
|---|---|---|---|
| **OpenRouter** — easiest | `https://openrouter.ai/api/v1` | `deepseek/deepseek-chat` | One key opens hundreds of models. Models ending in `:free` cost nothing but are rate-limited. |
| **DeepSeek** — cheap | `https://api.deepseek.com/v1` | `deepseek-chat` | Top up a couple of dollars; a whole game costs very little. |
| **OpenAI** | `https://api.openai.com/v1` | `gpt-4o-mini` | The key works only with billing set up. |
| **LM Studio** — offline | `http://localhost:1234/v1` | the name of the loaded model | No key. Start the server in the Developer tab and enable CORS. |
| **Ollama** — offline | `http://localhost:11434/v1` | e.g. `qwen2.5:14b` | No key. Set `OLLAMA_ORIGINS=*` before starting Ollama. |

Model names change often; check the provider's list for current ones.

### OpenRouter, step by step

1. Sign up at [openrouter.ai](https://openrouter.ai) and open **Keys**.
2. Create a key and copy it. Consider setting a credit limit on the key.
3. In the game: **Settings → Model → How to connect → OpenRouter → Fill in**, paste the key, **Test the connection**.

Free models on OpenRouter are limited to 20 requests a minute and 50 a day; after a one-time purchase of at least $10 in credits the daily cap rises to 1,000. A turn costs several requests, so on the plain free tier expect a short session a day.

### DeepSeek, step by step

1. Sign up at [platform.deepseek.com](https://platform.deepseek.com).
2. Under **API Keys** create a key; top up a small balance.
3. In the game: **How to connect → DeepSeek → Fill in**, paste the key, **Test the connection**.

### A local model

Local models keep everything on your computer and cost nothing per turn, but they need a capable machine; small models follow the game's response format less reliably.

- **LM Studio:** download a model, go to **Developer**, start the server, enable **CORS**. In the game enter `http://localhost:1234/v1` and the model's name; leave the key empty.
- **Ollama:** set the environment variable `OLLAMA_ORIGINS=*`, start Ollama, pull a model. Enter `http://localhost:11434/v1` and the model name.

If the online version refuses to talk to `localhost`, open the downloaded `index.html` from disk instead; some browsers restrict requests from a website to local addresses.

### Inside Claude

When the game runs as an artifact inside claude.ai and the model fields are empty, it uses Claude through the platform; no key is needed. Filled-in fields take precedence.

## Usage level

**Settings → Usage** controls how much the world talks:

- **Light** — fewer powers answer each turn, shorter world memory. The default and the cheapest.
- **Standard** — three powers answer, the world remembers more.
- **Deep** — four powers and a long memory; best for long games, the most requests.

The level applies to any model. If you hit rate limits, switch to *Light*.

## Errors

| You see | Meaning | What to do |
|---|---|---|
| Network or CORS error | The service does not accept requests from a browser. | Use OpenRouter, or a local server with CORS enabled. |
| 401 or 403 | Wrong or revoked key. | Create a new key, paste it again without spaces. |
| 402 | No credit, or a negative balance. | Top up at the provider. On OpenRouter a negative balance blocks free models too. |
| 404 | Wrong address or model name. | The address must end in `/v1`; check the model name character by character. |
| 429 | Rate limit reached. | Wait, switch usage to *Light*, or use a paid model. |
| Request stopped after 75 seconds | The model is too slow or overloaded. | Try a faster model or later. |
| Answers in the wrong language | The model ignores the language instruction. | Choose a stronger model; report it if it repeats. |

## Your key and your data

The key is stored only in this browser's local storage and is sent only to the address you entered, together with the game's requests. The provider sees the text of your orders and a selection of the world's state needed to answer them; their terms and privacy policy apply.

- Use a **separate key** for the game, with a spending limit.
- On a shared computer, **clear the key** after playing.
- In build 1.2 the key is included in exported **save files** — clear it before sharing a save.
- **Never** post a key in an issue, discussion or screenshot. If you did, revoke it at the provider.

Still stuck? See [FAQ and troubleshooting](FAQ-and-Troubleshooting) or use the [general bug report form](https://github.com/alexxnep/polarity-game/issues/new/choose).
