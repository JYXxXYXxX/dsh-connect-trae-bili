# DSH Connect Trae bili Bridge

> **Fork notice**: This is `dsh-connect-trae-bili`, a fork of the MIT-licensed
> [dsh-connect-trae-models](https://github.com/DragonHorizon-xtihc/dsh-connect-trae-models).
> It keeps the upstream credential pool and all pool/sign-in features, and tunnels
> **only** outbound Trae chat requests (`POST /api/agent/v3/llm_utils_chat`, after
> auth headers and wire envelope are built) through the local bili bridge at
> `127.0.0.1:18787` so requests are attributed to the live DSH conversation.
> The bridge injects four headers: `x-bili-plugin: 1`,
> `x-bili-plugin-conversation: <sid>`, `x-bili-plugin-agent: main`,
> `x-bili-plugin-purpose: conversation`. Environment: `BILI_BRIDGE_ENABLED=0`
> bypasses the bridge, `BILI_BRIDGE_SID=<uuid>` pins the conversation id,
> `BILI_BRIDGE_PROXY` / `BILI_BRIDGE_TTL_MS` / `BILI_BRIDGE_MODE` tune the proxy.
> Auth/check-in/credits/catalog requests stay direct; `globalThis.fetch` is
> never patched. Provider ids: `trae-bili` / `trae-bili-global`.

This plugin connects Trae models to DeepSeek Harness with a multi-account pool
and automatic failover. See [README.md](README.md) for the Chinese
documentation and [CHANGELOG-BILI.md](CHANGELOG-BILI.md) for the fork changelog.

[![npm version](https://img.shields.io/npm/v/dsh-connect-trae-bili.svg)](https://www.npmjs.com/package/dsh-connect-trae-bili)
[![npm downloads](https://img.shields.io/npm/dm/dsh-connect-trae-bili.svg)](https://www.npmjs.com/package/dsh-connect-trae-bili)
[![license](https://img.shields.io/npm/l/dsh-connect-trae-bili.svg)](./LICENSE)

## License

MIT — upstream copyright retained; see [LICENSE](LICENSE).
