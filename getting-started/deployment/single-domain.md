# Single-domain deployment

{% hint style="warning" %}
**Experimental in 2.35.** Keep the separate hostnames if you don't need a shared address. For an existing installation, [prepare the move](#prepare-the-move) before changing any routes.
{% endhint %}

You can serve the UI, API, registry and Dex at one address, such as `https://terrakube.example.com`. Use a dedicated hostname with a trusted TLS certificate. A subpath such as `/terrakube` isn't supported.

## Prepare the move

1. Upgrade to 2.35 on your existing hostnames first. Follow the [upgrade and recovery guide](https://github.com/terrakube-io/terrakube/blob/main/docs/contributing/vcs-oauth-recovery.md). Stop every old API replica before starting the first new one. Verify a normal run before changing routing or enabling other features.
2. Save your current ingress, issuer, client redirects, connector callbacks and CLI broker URL. Record each VCS provider’s OAuth callback and webhook URLs, including any `TerrakubeVcsPublicUrl` and `TerrakubeWebhookPublicUrl` overrides. Arrange to keep the old hostnames and certificates working **outside the shared ingress**. Enabling it removes the chart's separate UI, API and registry routes. Existing links, module sources and VCS registrations may still use them.
3. Finish pending CLI runs. If you use dynamic credentials, preserve the issuer your cloud trusts with `DynamicCredentialHostname` and keep its discovery and key endpoints reachable.
4. For each Dex connector that uses a callback, register `https://terrakube.example.com/dex/callback` with the upstream identity provider first. Keep the old callback registered. When you switch the Dex issuer, update the connector's `redirectURI` to the new callback. Test sign-in through each connector before retiring the old host.
5. Register the shared URL on the existing Dex client. Changing the Dex issuer signs users out. Keep the old redirect URIs during the move.

## Configure Helm

Use a chart with `ingress.singleDomain` and matching 2.35 images for all components. Add this overlay to your existing values. Replace the example host, ingress class and TLS secret with your own.

```yaml
ingress:
  singleDomain:
    enabled: true
    domain: terrakube.example.com
    useTls: true
    tlsSecretName: tls-secret-terrakube
    ingressClassName: nginx
    maxBodySize: "512m"
  executor:
    enabled: false
dex:
  config:
    issuer: https://terrakube.example.com/dex
```

Edit the existing client's `redirectURIs` in `dex.config.staticClients`. Helm replaces lists, so keep all the clients and redirects you still need.

- Add `https://terrakube.example.com` for the UI.
- If you use the CLI login broker, add `https://terrakube.example.com/api/oauth/callback` to its client. Then update `TerraformLoginApiUrl` on the API to `https://terrakube.example.com/api` or remove the old override so the broker uses the shared URL. Verify that discovery advertises the new authorize and token URLs and test a fresh CLI login before retiring the old host.
- If you enable [MCP](https://github.com/terrakube-io/terrakube/blob/main/docs/ops/mcp.md#single-domain), register `https://terrakube.example.com/api/mcp-oauth/callback` separately.

Render the chart before applying it. Check the issuer, redirects and image tags. With Gateway API, configure the gateway listener and TLS there. The chart renders an HTTPRoute instead of an Ingress. Keep the executor and health probes internal.

## Check the routes

Forward the original path without stripping a prefix. Use the longest matching prefix. Preserve the host and authorization header, and apply existing proxy access rules to the new paths too.

| Path | Destination |
| --- | --- |
| `/api/private-registry/` | Registry |
| `/api/` | API |
| `/callback/`, `/webhook/`, `/access-token/` | API for existing integrations |
| `/dex/` | Dex |
| All remaining paths | UI |

Route these **exact** paths to the API before the UI fallback, including the two OAuth paths when MCP is disabled. The API returns 404 for disabled MCP discovery.

```text
/.well-known/terraform.json
/.well-known/openid-configuration
/.well-known/jwks
/.well-known/oauth-protected-resource/api/mcp
/.well-known/oauth-authorization-server/api/mcp
```

Compare the rendered routes with the [route table](https://github.com/terrakube-io/terrakube/blob/main/docs/single-domain/route-table.yaml). Allow long-lived log streams without buffering and WebSocket upgrades on `/api/subscriptions`. Test configuration and state uploads separately. The ingress limit and API limits both apply.

## Other deployments

Set `TerrakubePublicUrl` on the API, registry and executor to the shared HTTPS URL without a trailing slash. Keep service-to-service URLs internal. For external executors, set `AzBuilderApiUrl` and `TerrakubeApiUrl` to `https://terrakube.example.com/api`.

If the registry will keep its own hostname, set `AzBuilderRegistry` on the API and registry to the separate registry URL. Keep that hostname in module sources and `TerrakubeRegistryDomain` on the executor. Point the UI's `REACT_APP_REGISTRY_URI` there too.

Set the Dex issuer as above. For a fully shared deployment, use these UI entries in `env-config.js`.

```js
REACT_APP_TERRAKUBE_PUBLIC_URL: "https://terrakube.example.com",
REACT_APP_TERRAKUBE_API_URL: "https://terrakube.example.com/api/v1/",
REACT_APP_AUTHORITY: "https://terrakube.example.com/dex",
REACT_APP_REDIRECT_URI: "https://terrakube.example.com",
REACT_APP_REGISTRY_URI: "https://terrakube.example.com/api/private-registry",
```

For a local trial, run this from `docker-compose/` in the Terrakube repository after the usual Compose setup.

```sh
docker compose -f docker-compose.yml -f docker-compose.single-domain.yml up -d
```

The included `config-ldap.single-domain.yaml` and `env-config.single-domain.js` use `terrakube.localhost`. Update both if you change `DOMAIN`.

## Move clients and verify

1. Sign in through the new host. Check `https://terrakube.example.com/.well-known/terraform.json`. Use the bare hostname for `terraform login terrakube.example.com` or `tofu login terrakube.example.com` and for the `cloud` block's `hostname`.
2. Try a module source such as `terrakube.example.com/platform/network/aws`. Run `init` and a remote plan. Check live logs, status changes and state access. Submit a fresh configuration on the shared host before using **Run now** if the saved archive still points to the old API.
3. Test OAuth and webhook delivery. Keep callback IDs when updating [VCS registrations](https://github.com/terrakube-io/terrakube/blob/main/docs/ops/vcs-public-urls.md). Check any explicit `TerrakubeVcsPublicUrl` and `TerrakubeWebhookPublicUrl` overrides.
4. Check old links before retiring any host. An explicit `TerrakubeHostname` keeps generated API links on the old host. Remove it once clients have moved. If an old API host advertises `/api/private-registry/`, route that prefix to the registry there as well.

### Existing paths

JSON:API stays at `/api/v1/`. For new integrations on the shared host, use `/api/remote/tfe/v2/`, `/api/tfstate/v1/` and `/api/graphql/api/v1` in place of their old root paths. Registry requests move from `/terraform/modules/v1/` on the registry host to `/api/private-registry/terraform/modules/v1/`. Keep the root callback and webhook routes for existing registrations.

### Undo a routing change

Pause new runs and finish active runs. Restore the saved split-host values, issuer, connector callbacks, client redirects and CLI broker URL together. Restore any previous VCS and webhook URL overrides and remove any added for the move. Put each VCS provider’s OAuth callback and webhook URLs back, keeping the original callback IDs.

Verify discovery, sign-in, VCS authorisation, webhook delivery and a fresh plan on the original hosts before reopening traffic. This reverses the hostname change only. For a version downgrade, follow the recovery guide.
