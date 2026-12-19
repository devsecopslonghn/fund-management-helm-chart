# Fund Management Helm Chart

This repository owns the deployable umbrella chart for the Fund Management
frontend and backend. Application source remains in
`devsecopslonghn/fund-management-frontend` and
`devsecopslonghn/fund-management-backend`.

Successful source workflows publish immutable GHCR images and update the
matching `frontend.image.tag` or `backend.image.tag` in this repository. Argo
CD tracks this chart at path `.` in the `fund-management` namespace.

The chart expects a namespace-local Docker registry Secret named `ghcr-pull`.
The Secret is created by cluster operations and is intentionally not committed
to Git.

## Local validation

```bash
helm lint .
helm template fund-management . --namespace fund-management
```

## Runtime configuration

The default release matches the deployed services. MCP, telemetry export and
Gmail Pub/Sub are opt-in. Gmail polling uses the existing backend runtime
Secret. Supply FUND_GMAIL_ENABLED, FUND_GMAIL_POLLING_ENABLED,
FUND_GMAIL_EVENT_ENABLED, FUND_GMAIL_BATCH_POLL_INTERVAL_MS and the Gmail
OAuth settings listed in templates/backend.yaml. Set FUND_SSO_ISSUER in the
same Secret for Keycloak. Keep credentials and encryption keys outside Git.
Restart the backend after the Secret has synced because it reads environment
variables at startup.

To enable Pub/Sub separately, set backend.gmailPubsub.enabled, supply a topic
in the OAuth client's project and provision the referenced token Secret.
