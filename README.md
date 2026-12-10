# ShinAPI for Antigravity

Japanese web search for AI agents. Returns relevant pages with excerpts and sources.

This plugin gives Antigravity's agent the `japanese_web_search` tool of ShinAPI's MCP server at https://api.shinapi.com/mcp, and the
`shinapi` skill, which tells it when to search. It needs no key: you sign in once, and the searches are
charged to the workspace you allow.

## Install

```
agy plugin install https://github.com/ShinAPISearch/antigravity-plugin
```

Then run `agy` and sign in to ShinAPI: open `/plugin`, expand shinapi under Installed, and choose Sign in.

## What it sends

Each search sends its query and options to https://api.shinapi.com/mcp, and is charged to the workspace you signed in to. The plugin runs
nothing on your machine: it holds no hook, command or script. The privacy policy is at https://shinapi.com/en/privacy/.

Read the docs at https://docs.shinapi.com.
