# Careem Match — Project Steering

Careem Builders '26 hackathon. Demo at 18:00. Two developers (Awni and Laith).

## What We're Building

Tinder for food. Two people swipe on real dishes from Careem Food. An AI agent finds ONE restaurant that satisfies both cravings, builds the basket, prices it, and presents the result. It must be a real tool-using agent that re-plans when a call fails.

## Required Tech

- Amazon Bedrock (Converse API with tool use)
- Careem MCP
- Kiro

## Stack

| Layer | Choice |
|---|---|
| Backend | Python 3.11 + FastAPI |
| Agent | Bedrock Converse API, model `global.anthropic.claude-sonnet-5-5`, region `us-east-1` |
| MCP client | Official Python `mcp` SDK |
| Storage | In-memory dict (session lifetime only) |
| Fallback | `fallback.json` loaded when `FALLBACK=1` |
| Frontend | Flutter Web (Dart), runs in Chrome |

## Repository Rules

- One shared GitHub repo.
- Branch per person: `awni/...`, `laith/...`. Merge to `main` at every working step.
- Pull before starting. Pull after each merge.
- `.gitignore` was committed first. `.env` is never committed.
- Each developer has their own local `.env` (AWS temp credentials + Careem refresh token).
- AWS credentials expire every hour — the backend re-reads `.env` on every Bedrock client creation. Never cache credentials at startup.

## File Ownership (to avoid merge conflicts)

| Slice | Owner | Files |
|---|---|---|
| 1 — data path | Person 1 | `.gitignore`, `backend/login.py`, `backend/mcp_client.py`, `backend/fallback.json`, `backend/main.py` (start + health), `backend/session_store.py` |
| 2 — app shell | Person 2 | `app/` (entire Flutter project) |
| 3 — agent + result | Whoever finishes first | `backend/agent.py`, `backend/fallback_data.py`, additions to `backend/main.py` (swipe/run/result), result screen in `app/` |

If you need to edit a file another person owns, say so to coordinate first.

## Architecture

```
Flutter Web (Chrome)
  Swipe UI | Handoff screen | Result screen | Agent trace (collapsible)
      |
      | REST (JSON)
      v
FastAPI (Python)
  POST /session/start
  POST /session/{id}/swipe
  POST /session/{id}/run      --> Bedrock agent loop (max 8 iterations)
  GET  /session/{id}/result
  GET  /health
      |
      | tool calls
      v
  mcp_client.py  (token refresh + tool dispatch)
      |
      | Streamable HTTP + Bearer token
      v
  https://mcp.careemapis.com/mcp
```

## API Contract

| Endpoint | Method | Request | Response |
|---|---|---|---|
| `/health` | GET | — | `{"status":"ok"}` |
| `/session/start` | POST | `{"location":"Amman"}` | `{"session_id":"uuid","dishes":[{"id","name","image_url","cuisine"}]}` — 12 cards |
| `/session/{id}/swipe` | POST | `{"player":1\|2,"dish_id":"str","liked":true\|false}` | `{"ok":true}` |
| `/session/{id}/run` | POST | `{}` | `{"ok":true}` |
| `/session/{id}/result` | GET | — | see Result schema below |

Result response:
```json
{
  "status": "ready|running|failed|no_match",
  "restaurant": {"id":"","name":"","image_url":"","cuisine":"","rating":0.0},
  "basket": [
    {"player":1,"dish_name":"","price":0.00,"image_url":""},
    {"player":2,"dish_name":"","price":0.00,"image_url":""}
  ],
  "total_price": 0.00,
  "currency": "JOD",
  "reasoning": "One sentence.",
  "agent_trace": [
    {"iteration":1,"tool":"","input":{},"output_summary":""}
  ]
}
```

## Location and Currency

- City: Amman, Jordan
- Currency: JOD

## Dish Deck

- 12 curated real dishes from 2–3 Amman restaurants (guaranteed overlap).
- `/session/start` returns this fixed deck (loaded from `fallback.json`).
- This guarantees demo reliability regardless of MCP availability.

## Agent Design

**Inputs:** Player A liked dishes, Player B liked dishes, location = Amman.

**Goal:** One restaurant both players can order from, one dish per player, priced basket.

**Tool sequence (happy path):**
1. `food_dish_search` — search top liked dishes per player, get merchant IDs + item IDs.
2. Find restaurant overlap (agent reasoning, no tool call).
3. `food_get_restaurant_menu` — confirm dishes still available.
4. `food_get_item_options` — resolve any required option groups (auto-pick first valid option).
5. `cart_add_items` — add one dish per player.
6. `cart_get_basket_price` — get total. **Stop. Never call checkout.**

**Re-plan triggers:**
| Failure | Action |
|---|---|
| `food_dish_search` returns nothing | Try next liked dish down the list |
| No restaurant overlap | Broaden: try less-liked dishes or search by cuisine |
| Restaurant closed | Drop it, try next overlapping merchant |
| `food_get_item_options` has required choice | Auto-pick first valid option, log it |
| `cart_add_items` fails | Find substitute at same restaurant |
| All overlaps exhausted | Return `no_match` with explanation |
| Loop cap (8 iterations) hit | Return best partial result with note |

## Agent System Prompt (Safety Rules)

Include these rules verbatim in the agent system prompt:

1. Never auto-confirm a mutating tool. Always surface it to the user first.
2. Never blindly retry a mutating tool. A timed-out checkout retried could place the same order twice. Retrying read/lookup tools is fine.
3. Never call `cart_checkout`, `create_ride`, or any order-placing tool. This is a development session.
4. Errors come back as readable messages. Explain them and decide whether a retry makes sense.
5. If you exhaust all options without a match, say so honestly. Do not fabricate a result.

## Careem MCP Facts

- Endpoint: `https://mcp.careemapis.com/mcp` (Streamable HTTP)
- Auth: `Authorization: Bearer <access_token>` on every request
- OAuth: Authorization Code + PKCE (S256 only), public client, NO client secret
- Discovery: `https://mcp.careemapis.com/.well-known/oauth-protected-resource`
- Issuer: `https://identity.careem.com/`
- `client_id`: `1790a895-9cef-48b7-9a57-ec5670d50c41`
- Scopes: `openid profile offline_access`
- Redirect URI: `http://localhost:8080/callback`
- This is a REAL Careem account. Mutating tools place real orders.

## Safety Rules (repeated for emphasis)

- Never commit `.env`.
- Never hardcode secrets (AWS keys, tokens) in any source file.
- Never call `cart_checkout` or any order-placing tool during development.
- Never retry a mutating tool blindly.
- Use read-only tools only until the sandbox is confirmed.
- The sandbox (details TBD) is the only environment for cart tool testing.

## Demo Risks and Cuts

**Top 5 risks:**
1. MCP/Wi-Fi fails → flip `FALLBACK=1`, pre-baked data takes over
2. AWS credentials expire mid-demo → re-read `.env` per client creation; refresh at 17:45
3. Agent hits 8-iteration cap → return best partial + trace, never hang
4. Required `food_get_item_options` blocks basket → auto-pick first valid option
5. No dish overlap → agent broadens to cuisine match, result screen handles `no_match`

**Cut list (drop if behind at 15:00):**
1. Real `cart_add_items` + `cart_get_basket_price` → use static pricing from menu data
2. Swipe animations → plain tap buttons
3. Agent trace collapsible → plain scrollable text
4. Player 2 phone handoff flow → both players swipe sequentially on same screen
