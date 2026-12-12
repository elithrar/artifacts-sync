# Cloudflare Worker example

This Worker synchronizes one repository pair:

- `elithrar/artifacts-sync` ↔ `default/artifacts-sync`

GitHub and Artifacts pushes use the same Workflow to keep the repositories synchronized in both directions.

## Configure repository pairs

Edit `src/index.ts`:

```ts
import { syncRepos } from "artifacts-sync";

export { SyncCoordinator, SyncWorkflow, WorkspaceProxy } from "artifacts-sync";

export default syncRepos({
  github: "elithrar/artifacts-sync",
  artifacts: "artifacts-sync",
  artifactsRemote:
    "https://d458dbe698b8eef41837f941d73bc5b3.artifacts.cloudflare.net/git/default/artifacts-sync.git",
  direction: "bidirectional",
});
```

A repository without a namespace uses `default` and the `ARTIFACTS` binding. A `namespace/repo` value requires `artifactsBinding`. `artifactsRemote` supplies the Git URL explicitly while the binding mints short-lived repo tokens.

To use a native Cursor Origin repository instead, keep the Artifacts settings and replace the peer configuration:

```ts
export default syncRepos({
  origin: "elithrar/artifacts-sync",
  originInstallationId: "i_01...",
  artifacts: "artifacts-sync",
  artifactsRemote:
    "https://d458dbe698b8eef41837f941d73bc5b3.artifacts.cloudflare.net/git/default/artifacts-sync.git",
  direction: "bidirectional",
});
```

## Configure Cloudflare

Keep each Artifacts binding aligned with the namespace in `src/index.ts`:

```jsonc
"artifacts": [
  {
    "binding": "ARTIFACTS",
    "namespace": "default",
  },
]
```

The checked-in `wrangler.jsonc` also declares:

- The `SyncCoordinator` SQLite-backed Durable Object and Computer container.
- The `SyncWorkflow` Workflow binding.
- A filtered `cf.artifacts.repo.pushed` trigger for the Artifacts repository.
- Worker logs and traces.

Remove a repository's Artifacts event trigger when its direction only accepts pushes from its
GitHub or Origin peer.

Generate binding types after editing `wrangler.jsonc`:

```sh
pnpm types:example
```

## Configure GitHub

Add a fine-grained token with read/write access to `elithrar/artifacts-sync` and a webhook secret:

```sh
pnpm exec wrangler secret put GITHUB_TOKEN --config examples/cloudflare-worker/wrangler.jsonc
pnpm exec wrangler secret put GITHUB_WEBHOOK_SECRET --config examples/cloudflare-worker/wrangler.jsonc
```

Configure the GitHub repository to send JSON `push` webhooks to:

```text
https://<worker>/webhooks/github
```

Use the same webhook secret in GitHub and the Worker.

## Deploy

Keep the `computerd` image tag in `Dockerfile` aligned with the `@cloudflare/computer` version in the root `package.json`.

Wrangler warns about legacy container scheduling because `SyncCoordinator` uses `LegacyContainerBackend`. The warning does not block deployment. [Migrating to Durable Object scheduling](https://developers.cloudflare.com/containers/guides/migrate-to-durable-object-scheduling-policy/) requires updating the backend and replacing the container application.

```sh
pnpm deploy:example
```

An accepted GitHub delivery returns HTTP `202` with the pair-specific Workflow ID. The Workflow output reports the repository pair, whether work ran, the selected strategy, affected refs, and the planning reason.

Duplicate GitHub deliveries reuse the same pair-specific ID and do not create another Workflow instance.

For Origin, store `ORIGIN_APP_ID` and the app's PKCS#8 `ORIGIN_APP_PRIVATE_KEY` as Worker secrets.
Grant the installation the scopes required by its configured direction. Subscribe the Origin App to
`repository.pushed` and send deliveries to `https://<worker>/webhooks/origin` only for
`origin-to-artifacts` or `bidirectional` pairs. Origin delivery IDs use the same pair-specific
Workflow deduplication.
