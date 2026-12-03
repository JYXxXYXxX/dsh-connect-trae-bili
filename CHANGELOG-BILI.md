# CHANGELOG — dsh-connect-trae-bili (bili bridge fork)

Fork of MIT-licensed upstream `dsh-connect-trae-models` v0.1.6. All line numbers
refer to files in `D:\Documents\deepseek-harness\default-workspace\trae-bili-bridge\`
after the edits below.

## Core exploration: the real chat HTTP egress point

Goal: find where an OUTBOUND chat request actually leaves the plugin, so the
bili rewrite can happen at the last possible moment (after auth/signing), and
so auth/credits/catalog/shim traffic stays direct.

- `lib/index.js:3286` — `const TRAE_SOLO_CHAT_PATH = "/api/agent/v3/llm_utils_chat";`
  This is the real chat endpoint. It is NOT `/v1/chat/completions` — that string
  exists only in the LOCAL loopback shim (`lib/index.js:4966` region, a server
  that forwards into this client), not as an outbound target.
- `lib/index.js:4124–4239` (edited) — `class TraeUpstreamClient`,
  `async postSoloChat(base, headers, prepared, signal)` is the single funnel:
  `chatStream` (4143) and `chatPrepared` (4174) both build headers via
  `buildTraeHeaders(request, { profile: "chat" })` (3188) and a wire envelope
  via `prepareSoloBody`, then call `postSoloChat`. Context-overrun recovery and
  retries (5276, 5313) go through `chatStream`, so one injection covers them.
- Original egress (before edit, formerly line 4208):
  `response = await this.fetchImpl(traeEndpoint(base, TRAE_SOLO_CHAT_PATH), { method: "POST", headers, body: prepared, signal: combined });`
  `fetchImpl` is assigned in the constructor (line 4031) as
  `this.fetchImpl = options.fetchImpl ?? fetch;` — i.e. globalThis.fetch, no
  override, no dependency injection elsewhere.
- URL composition: `traeEndpoint(baseUrl, path)` at `lib/index.js:3226` →
  `${baseUrl.replace(/\/$/, "")}/${path.replace(/^\//, "")}`; base is
  `this.options.bases?.chat ?? REGION_GATEWAYS[region].chat`, gateways at
  `lib/index.js:1546–1557` (CN `https://trae-api-cn.mchost.guru`, AI
  `https://coresg-normal.trae.ai`).
- Headers: `buildTraeHeaders` at `lib/index.js:3188` — `Authorization:
  Cloud-IDE-JWT <accessToken>`, `X-Ide-Token`, Content-Type, device IDs,
  x-app-id, x-custom-trace-id, x-flow-traceparent, Accept: text/event-stream.
  There is NO separate HMAC/signature step to preserve: the JWT bearer token
  IS the auth. Calling the bridge after this function keeps every credential
  byte intact; the proxy forwards headers to the real Trae gateway.
- Non-chat `fetchImpl` calls deliberately left direct: `lib/index.js:4058`
  (`fetchModels` → `/api/ide/v1/get_detail_param`), `lib/index.js:4111`
  (`fetchRemoteCatalog` → `/models?functions=`), `lib/index.js:4277`
  (`payPost` → credits/checkin/activities), `lib/index.js:1148` region
  (Trae credential refresh), and `lib/client.js:1562/1603` (local plugin
  status routes).

## Changes made

1. `lib/bili-bridge.js` (new, 104 lines) — copied verbatim from
   `dsh-workbuddy-bili-bridge\lib\bili-bridge.js`; only the leading docblock
   name changed to the Trae fork (no upstream product name left in code). Exports `bridgeChatRequest(upstreamUrl,
   headers)` and `resetBridgeCache()`. Behavior: `BILI_BRIDGE_ENABLED=0`
   bypasses; `BILI_BRIDGE_PROXY` default `http://127.0.0.1:18787`;
   `BILI_BRIDGE_SID` pins the sid; otherwise GET
   `/__bili/plugin/status?conversationId=dsh&fallback=latest` (3s timeout,
   5s `BILI_BRIDGE_TTL_MS` cache). Plugin mode injects four headers
   `x-bili-plugin: 1`, `x-bili-plugin-conversation: <sid>`,
   `x-bili-plugin-agent: main`, `x-bili-plugin-purpose: conversation`;
   `BILI_BRIDGE_MODE=wire` omits them. Fail-open on any error. Never patches
   `globalThis.fetch`.
   Live status probe confirmed the daemon reachable and returned
   `conversationId=0266fccb-cd4b-4358-ac18-2d9dec0bf3d5`.
2. `lib/index.js:12–16` — added `import { bridgeChatRequest } from
   "./bili-bridge.js";` with a comment explaining the chat-only scope.
3. `lib/index.js:4204–4217` — `postSoloChat` now calls
   `const upstreamUrl = traeEndpoint(base, TRAE_SOLO_CHAT_PATH);` then
   `const bridged = await bridgeChatRequest(upstreamUrl, headers);` immediately
   before `this.fetchImpl(bridged.url, { method:"POST", headers:
   bridged.headers, body: prepared, signal: combined })`. This is the last
   moment: token/headers and the prepared envelope already exist. The bridge
   is awaited inside the existing try/catch, so fail-open and timeout semantics
   are preserved.
4. Fork identity (all old names replaced; upstream attribution preserved only
   in LICENSE/package copyright/README/locale links):
   - `package.json:2` name `dsh-connect-trae-bili`; `:3` displayName; `:4`
     description; `:5` version `0.1.0`; `:6` author `JYXxXYXxX`;
     `:7` copyright preserves upstream MIT + © 2026 JYXxXYXxX; `:8–10` bin key
     `dsh-connect-trae-bili`; `:11–17` repo/homepage/bugs →
     `https://github.com/JYXxXYXxX/dsh-connect-trae-bili`; `:35` icon key
     borrows original filename `icons/dsh-connect-trae-models-128.png` (no icon
     file exists in the upstream tarball — intentional borrow of the original
     name per instruction); `dsh.bundle.patch` kept.
   - `cordis.patch.yml:1–4` insert `id`/`name` → `dsh-connect-trae-bili`.
   - `lib/index.js:491/493` provider ids → `trae-bili` / `trae-bili-global`;
     `:500–503` display names append " (bili bridge)"; `:2469` route prefix →
     `/plugins/dsh-connect-trae-bili` (avoid duplicate registration throw);
     `:5996` settings namespace → `connect-trae-bili`; `name` at `:6477` →
     `llm-connect-trae-bili`; all `@module`/body old-name strings renamed.
   - `lib/client.js` — plugin id, route prefix, settings namespace
     (`settings.connect-trae-bili`), entry/slot ids, CSS class prefix
     (`dsm-connect-trae-bili-*`), `row.title` locale strings (1783/1936) →
     "Trae Connect Models (bili bridge)" style; 247 old-name occurrences
     renamed to avoid settings/card collisions with the original plugin.
   - `lib/index.d.ts` — 21 provider/route/namespace declarations renamed to
     match runtime.
   - `README.md:1–17` — fork notice at top (MIT upstream link, bridge scope,
     four headers, env list, provider ids); headings/provider ids/settings
     namespace updated (lines 12, 206, 223).
   - `locale/en.json`, `locale/zh.json` (new) — `meta.title` "DSH Connect Trae
     bili Bridge" with fork/bridge description; package.json `exports` and
     `files` updated to ship them.
   - `LICENSE` — unchanged upstream MIT text/copyright (line 3 attribution
     kept intentionally).

## Verification

- `node --check lib/index.js`, `node --check lib/client.js`,
  `node --check lib/index.d.ts`, `node --check lib/bili-bridge.js` — all pass.
- `JSON.parse` of `package.json`, `locale/en.json`, `locale/zh.json` — all pass.
- `grep -R "connect-trae-models"` across the shipped files returns ONLY
  intentional upstream-attribution/link/icon occurrences (LICENSE:3,
  package.json description/copyright/icon, README.md upstream link,
  locale/en.json:4, locale/zh.json:4). CHANGELOG-BILI.md also mentions the
  upstream name as history. No live identifier, provider, route, namespace or
  CSS class retains the old name; provider grep confirms `trae-bili` /
  `trae-bili-global` (runtime) and in `lib/index.d.ts`.

## Potential issues / notes for the installer

- `BILI_BRIDGE_SID` should be pinned in the DSH process environment when more
  than one session is live; otherwise `fallback=latest` can drift. The status
  endpoint is polled at most once per 5s and cached.
- The bridge targets `http://127.0.0.1:18787` by default; if bili is down the
  request falls back to direct upstream (fail-open), so chat still works but is
  not attributed to the bili conversation.
- CSS class prefix and settings namespace were fully renamed; any user config
  written under the old `connect-trae-models` namespace is not auto-migrated
  (fresh fork starts with defaults).
- No icon file exists upstream; the `icon` key points at a borrowed original
  filename that is not present on disk. Add an icon before marketplace publish.
- The `schema` files and runtime build artifacts in lib/ are the upstream
  compiled bundle; only the targeted lines above were edited. No `npm install`,
  git init/commit/push or profile mutation was performed.
