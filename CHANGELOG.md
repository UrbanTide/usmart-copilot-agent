# Changelog

Each agent has its own version. Releases are tagged `v<version>` for uSmart and `open-v<version>` for
uSmart Open Data.

## uSmart

### 1.0.3 (2026-11-11)

First release to organisations.

- Six tools: `whoami`, `search_datasets`, `list_datasets`, `describe_dataset`, `query_dataset`, `urql_guide`.
- Sign in with your uSmart account; the agent sees only what you can see on usmart.ai. Read-only.
- When a user belongs to more than five organisations, the agent asks which to look at first.

Earlier versions (1.0.0 to 1.0.2) were internal.

## uSmart Open Data

### 1.0.0 (2026-12-08)

First release.

- Five tools: `search_open_datasets`, `list_themes`, `describe_open_dataset`, `query_open_dataset`, `urql_guide`.
- No sign-in and no uSmart account needed. Open, published datasets only; the agent names each dataset's
  publisher and licence. Read-only.
