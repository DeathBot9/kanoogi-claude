---
name: publish-to-kanoogi
description: Use when the person wants to publish, release, build, list or playtest their game on Kanoogi, or asks about their Kanoogi publisher.
---

Use the `kanoogi` MCP tools. Start with `kanoogi_capabilities`, which says what this account may do.

If a Kanoogi tool says sign-in is needed, tell the person, in plain words, that Claude will open a
Kanoogi page where they sign in and press Allow. In Claude Code that is `/mcp`, then `kanoogi`, then
Authenticate. Never ask them for a token, a password or a config file.

Releasing to players goes through Kanoogi's review; say so before promising a date.

To upload a release's files, use `kanoogi_release_upload_url` for each file and run the `curl`
command it returns in the shell, where the file is. Never paste a file's bytes into a tool call as
base64: it is slow and costs a great deal. Run each `curl` command as it was given, one per file;
do not loop over "file url" pairs held in one string, because zsh (the macOS shell) does not split
`$var` on spaces. Each link expires after 15 minutes: ask for a new one if it has. Then call
`kanoogi_inspect_release`.
