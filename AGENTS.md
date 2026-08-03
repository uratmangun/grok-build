# grok-build (no-login fork)

Private working fork of [xai-org/grok-build](https://github.com/xai-org/grok-build) that keeps **API-key / BYOK auth** (no browser login) on a dedicated branch while `main` tracks upstream.

## Remotes

| Remote     | URL                                      | Role                          |
|------------|------------------------------------------|-------------------------------|
| `upstream` | `https://github.com/xai-org/grok-build`  | Official source of truth      |
| `origin`   | `https://github.com/uratmangun/grok-build` | This fork (push releases here) |

## Branches (mandatory)

| Branch     | Policy |
|------------|--------|
| `main`     | **Must match `upstream/main`**. Never commit BYOK / no-login patches here. |
| `no-login` | Fork patches: BYOK / API-key default, skip browser OIDC login, related fixes. **Release builds run from this branch.** |

## Sync workflow (always do this)

When updating from upstream, keep `main` clean and merge into `no-login`:

```sh
git fetch upstream
git checkout main
git reset --hard upstream/main
git push origin main

git checkout no-login
git merge main
# resolve conflicts favoring no-login auth behavior where needed
git push origin no-login
```

Do **not** merge `no-login` into `main`. Do **not** force-push `upstream`.

## No-login / BYOK behavior (keep intact on `no-login`)

Preserve these behaviors when merging upstream:

- Prefer `[auth] preferred_method = "api_key"` / `XAI_API_KEY` / `~/.grok/api_key` over OIDC browser login
- Synthesize `AuthMode::ApiKey` when a BYOK key is present so the TUI does not open Approve-in-browser
- Do not reintroduce mandatory grok.com device login for API-key users
- Empty `no_visible_content` + `finish_reason=stop` should fail fast (not retry ~15×)

Key files historically touched:

- `crates/codegen/xai-grok-shell/src/auth/manager.rs`
- `crates/codegen/xai-grok-shell/src/auth/config.rs`
- `crates/codegen/xai-grok-shell/src/agent/auth_method.rs`
- `crates/codegen/xai-grok-shell/src/agent/mvp_agent/acp_agent.rs`
- `crates/codegen/xai-grok-sampling-types/src/error.rs`
- `crates/codegen/xai-grok-sampler/src/retry.rs`

## Releases

Push (or merge) to `no-login` triggers `.github/workflows/release-no-login.yml`, which builds `xai-grok-pager` and publishes a GitHub Release artifact named `grok` / `grok-linux-x86_64`.

## Agent rules

- Always `git fetch upstream` before changing sync/merge plans
- Put fork-only work on `no-login`, never on `main`
- After upstream merges, re-verify API-key startup (no browser code flow)
- Install built binaries as `~/.grok/downloads/grok` (filename `grok`) so process name is `grok`, and keep `[cli] auto_update = false` for custom builds
