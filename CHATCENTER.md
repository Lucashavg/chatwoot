# Chatcenter fork

This is the **Móveis Valcenter** fork of [Chatwoot](https://github.com/chatwoot/chatwoot), used in production at <https://chat.moveisvalcenter.com.br>.

The main ChatMoveisValcenter repository (compose, app, infra) is at <https://github.com/Lucashavg/ChatMoveisValcenter> — see its `docs/adr/0003-chatwoot-fork-via-ghcr.md` for the full rationale of why this fork exists.

## Branches

| Branch | Base | What it changes |
| --- | --- | --- |
| `chatcenter/v4.14.0-search` | tag `v4.14.0` (upstream) | Inline conversation search in `app/javascript/dashboard/components/ChatList.vue` (PT-BR); **"Gestão de Grupos" sidebar item** — a new account-scoped route (`group_management_index` → `/gestao-grupos`) whose view (`routes/dashboard/group-management/GroupManagementView.vue`) embeds the external group app (`/ext/dashboard-app/groups`) in an iframe, plus the `menuItems` entry in `components-next/sidebar/Sidebar.vue` and the `SIDEBAR.GROUP_MANAGEMENT` i18n key (en + pt_BR) |

Upstream branches (`develop`, `release/*`, etc.) are kept in sync with the original Chatwoot repository and **must not be modified here**.

## How to bump to a new Chatwoot version

1. `git fetch --tags upstream`
2. `git checkout -b chatcenter/vX.Y.Z-search vX.Y.Z`
3. Cherry-pick or rebase the chatcenter commits from the previous branch:
   ```sh
   git cherry-pick chatcenter/v<previous>-search~..chatcenter/v<previous>-search
   ```
4. Resolve any conflicts. The customizations should stay small precisely so this stays cheap.
5. `git push -u origin chatcenter/vX.Y.Z-search` — the `chatcenter-image` workflow publishes the new image to GHCR.
6. In the ChatMoveisValcenter repo, bump `docker-compose.yml` to point at the new tag.

## Image publication

`.github/workflows/chatcenter-image.yml` builds `docker/Dockerfile` on every push to a `chatcenter/**` branch and pushes:

- `ghcr.io/lucashavg/chatwoot:<branch-with-slashes-as-dashes>` (e.g. `chatcenter-v4.14.0-search`)
- `ghcr.io/lucashavg/chatwoot:sha-<short>`
