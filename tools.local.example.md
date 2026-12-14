# Local tools

Tooling on this machine only, kept out of claude-config: private repositories, service accounts, instances. Describe each tool the way tools.md does. The section below is an example, for [nextcloud-connect](https://github.com/TorchlightSoftware/nextcloud-connect); replace the paths and instances with your own.

## nextcloud-connect — NextCloud Deck, Forms + Files access

Location: `~/nextcloud-connect` (see its `CLAUDE.md` for full CLI docs). Thin clients over a scoped `claude` service account: `scripts/deck` (Deck REST/JSON), `scripts/forms` (Forms OCS/JSON), `scripts/dav` (Files/WebDAV), `scripts/shares` (sharing), `scripts/canvas` (Disciplined Entrepreneurship canvases), `scripts/jq` (bundled jq).

Every command selects the target instance with `NC_INSTANCE=<name>`, matching a directory under `instances/`:

```
cd ~/nextcloud-connect
NC_INSTANCE=example ./scripts/deck GET /boards
NC_INSTANCE=example ./scripts/dav PROPFIND "/Shared Folder/"
```

Instance-scoped scratch space for staged records and working files: `scratch/<instance>/`.

### Instances

- **example** — https://nextcloud.example.com — what it's for.
  - Deck board **Board name** (id 1): its stacks, and when Claude may change its cards.
  - Files: the shared folders Claude may read or write, and any it must leave alone.
