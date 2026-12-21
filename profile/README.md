# swarm-deploy

**Keep Docker Swarm. Add the delivery and operations layer around it.**

swarm-deploy is an open-source ecosystem of focused, Swarm-native tools for
delivering, operating, and observing services.

The main project keeps your cluster aligned with Git and gives operators one
place to inspect deployments, drift, service state, infrastructure events, and
runtime failures. Supporting components solve specific operational problems and
can be adopted independently.

[Website](https://swarm-deploy.dev) ·
[Main project](https://github.com/swarm-deploy/swarm-deploy) ·
[Configuration wizard](https://swarm-deploy.github.io/swarm-deploy/docs/configurator/) ·
[Deployment examples](https://github.com/swarm-deploy/deploy-examples)

## Start here

### [swarm-deploy](https://github.com/swarm-deploy/swarm-deploy)

**Continuous delivery and operations for Docker Swarm.**

- Reconcile Compose stacks and managed networks from Git.
- Detect drift, prune orphaned resources, and track every deployment.
- Inspect services, tasks, dependencies, events, and cluster resources through
  the web UI, API, and optional AI assistant.

[Explore the main project](https://github.com/swarm-deploy/swarm-deploy) or
[run the basic example](https://github.com/swarm-deploy/deploy-examples/tree/main/01-basic).

## Ecosystem

| Area | Projects | What they solve |
| --- | --- | --- |
| Delivery & desired state | [swarm-deploy](https://github.com/swarm-deploy/swarm-deploy), [manifest-repo](https://github.com/swarm-deploy/manifest-repo), [init-jobs](https://github.com/swarm-deploy/init-jobs), [cron-controller](https://github.com/swarm-deploy/cron-controller) | Reconcile desired state, publish manifests, and run initialization or scheduled work. |
| Ingress | [ingress-gen](https://github.com/swarm-deploy/ingress-gen), [webroute](https://github.com/swarm-deploy/webroute) | Generate nginx configuration and resolve public HTTP routes from service metadata. |
| Secrets & Docker API access | [cloud-secrets](https://github.com/swarm-deploy/cloud-secrets), [dockauthz](https://github.com/swarm-deploy/dockauthz) | Rotate external secrets and restrict Docker API mutations by client identity. |
| Cluster observability | [node-agent](https://github.com/swarm-deploy/node-agent), [node-journal](https://github.com/swarm-deploy/node-journal), [cloud-vector](https://github.com/swarm-deploy/cloud-vector) | Collect node signals and Docker events, preserve operational history, and forward container logs. |
| Application metadata | [downward](https://github.com/swarm-deploy/downward), [downward-otel](https://github.com/swarm-deploy/downward-otel) | Expose Swarm identity to applications and OpenTelemetry. |
| Integrations & tooling | [assistant-telegram-bot](https://github.com/swarm-deploy/assistant-telegram-bot), [deploy-examples](https://github.com/swarm-deploy/deploy-examples), [dockertester](https://github.com/swarm-deploy/dockertester) | Bring the assistant into Telegram, explore runnable examples, and test Docker API integrations. |

Start with [swarm-deploy](https://github.com/swarm-deploy/swarm-deploy), then
adopt only the components your cluster needs.
