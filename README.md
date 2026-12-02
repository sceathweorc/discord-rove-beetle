# discord-utcp

![logo](./assets/logo.png)

A typed client for the Discord REST API (v10), one function per endpoint,
generated with [RoveBeetle](https://github.com/Smiduweorc/RoveBeetle) from
Discord's OpenAPI spec converted to a UTCP manual. A client built without
`DISCORD_BOT_TOKEN` does not compile.

> **Disclaimer:** This is an unofficial project, not affiliated with or
> endorsed by Discord. It is meant for personal use and testing only. It is
> generated from Discord's preview OpenAPI spec and has not been checked
> against the live API, so some endpoints may be wrong or out of date. Use it
> at your own risk, and follow Discord's Developer Terms and rate limits.

> I was also considering making a scheduled action to check if there are changes,
> but I realized that the spec is still only in preview.

It covers REST only. There is no Gateway (websocket) support, so it cannot
receive events.

Needs Node 22 or later, or Bun 1.4.4 or later.

> There are known issues on Windows. Avoid it there for now.

## Install

```sh
npm install @smiduweorc/discord-utcp
```

## Use

```ts
import { createMessage, getMyUser } from "@smiduweorc/discord-utcp";
import { HttpClient } from "@smiduweorc/discord-utcp/http";

const discord = new HttpClient({
	variables: { DISCORD_BOT_TOKEN: token },
	maxResponseBytes: 1_048_576,
});

const me = await discord.call(getMyUser(), {
	signal: AbortSignal.timeout(5_000),
});

await discord.call(
	createMessage({ channel_id: "123", body: { content: "hello" } }),
	{ signal: AbortSignal.timeout(5_000) },
);
```

The token is sent as `Authorization: Bot <token>`.

## The UTCP manual

The package ships the manual itself, for UTCP clients and agents that load
manuals directly:

```ts
import { readFile } from "node:fs/promises";

const path = new URL("../discord.utcp.json", import.meta.resolve("@smiduweorc/discord-utcp"));
const manual = JSON.parse(await readFile(path, "utf8"));
```

## Regenerating

`discord.json` is Discord's OpenAPI document and `discord.utcp.json` the
converted manual. After replacing the manual, run `npm run generate` and
review the diff.

## Not included

- OpenAPI documents. Use [dung beetle](https://github.com/Smiduweorc/dung-beetle-template).
- Retries and reconnects. Use [Firefly](https://github.com/Smiduweorc/firefly).
- Timeouts. Pass an `AbortSignal` per call.
- Caching. Use [Repletes](https://github.com/Smiduweorc/Repletes).
- Validating arguments and results against the manual's schemas.
- Reading `process.env`. Pass values to the constructor.

## Known quirks

- The `cli`, `tcp`, `udp` and `file` subpaths, and stdio MCP servers, use
  Node's built-in modules, so they do not run in a browser.
- Browsers cannot set headers on a `WebSocket`, so a `websocket` tool with
  header auth only works where the runtime can.
- Discovering a manual can run the commands the config names (`cli`, stdio
  `mcp`). Review the config as you review code.

## Guides

- [Protocols](./guides/protocols.md)
- [Architecture](./guides/architecture.md)
- [Boundaries](./guides/boundaries.md)

Commit messages, hooks and `release.sh` work as described in
[black-garden-ants](https://github.com/Smiduweorc/black-garden-ants).

Licence: ISC.

## Lore

Many rove beetles live as guests in ant and termite nests. They copy the
colony's chemical signals, so the hosts feed them. RoveBeetle speaks whichever
of UTCP's eleven protocols a tool uses.

This project was made for some bun web server and LLM clients.
