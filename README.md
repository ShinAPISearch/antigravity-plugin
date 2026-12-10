# ShinAPI for Antigravity

Search Japanese web pages. Returns their URLs, with short excerpts and credit lines.

This plugin gives Antigravity's agent the `japanese_web_search` tool of ShinAPI's MCP server at https://api.shinapi.com/mcp, and the
`shinapi` skill, which tells it when to search and what an answer means. It needs no key: the first search
opens ShinAPI's sign-in, and the searches are charged to the workspace you allow.

## Install

```
agy plugin install https://github.com/ShinAPISearch/antigravity-plugin
```

## What it sends

Each search sends its query and options to https://api.shinapi.com/mcp, and is charged to the workspace you signed in to. The plugin runs
nothing on your machine: it holds no hook, command or script. The privacy policy is at https://shinapi.com/en/privacy/.

Read the docs at https://docs.shinapi.com.
