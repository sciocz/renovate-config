# Shared Renovate preset

Shared dependency update policy for Scio repositories: Monday updates, a three-day release delay (except digests), grouped changes, update-type labels, and checked patch/digest/pin automerges Monday–Thursday during Prague working hours. Extend it in a repository’s `renovate.json` with `"extends": ["github>sciocz/renovate-config"]` and add any repository-specific rules locally.

Renovate's npm is held below 12 (`constraints.npm`). npm 12 sets `allow-remote=none` by default and then refuses to fetch some registry tarballs while it rebuilds a lock (`EALLOWREMOTE` on `@tailwindcss/oxide-wasm32-wasi`, so `package-lock.json` is never refreshed; see [npm/cli#9347](https://github.com/npm/cli/issues/9347)). Lift the constraint once npm 12 locks these repos again.

The `postgres` Docker image is held at 18 in ai-licence, jakouskolu, kurzy, penize and setkavani, whose production databases run Cloud SQL for PostgreSQL 18. Local and CI databases must match production, and Cloud SQL did not offer PostgreSQL 19 when it came out (19.0, 19 Nov 2026), so the 19 updates were closed (kurzy#245, setkavani#332). Lift the rule once Cloud SQL lists PostgreSQL 19 and each app's production instance is upgraded with it. Renovate ignores a major whose PR was closed, so after lifting, recreate those updates from each repository's Dependency Dashboard.
