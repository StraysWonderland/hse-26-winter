# Student projects

Pick one technology from the [CNCF landscape](https://landscape.cncf.io) and build a demo around it on top of the
TODO system. The demo must show a concrete, observable before/after: what the system could not do, or did worse,
without the technology.

## Baseline

The starting point is the system as deployed in lecture 07:

- the services in `todo-system/services/`, built as container images,
- running on Kubernetes (a local kind cluster is enough),
- installed with the Helm chart in `todo-system/helm/todo-system/`.

Kubernetes and Helm are the baseline, so they do not count as the chosen technology. The same applies to NATS
itself; extending it (for example with JetStream) does count.

## Choosing a technology

- It must be a CNCF project (sandbox, incubating or graduated). Check its current status and recent release
  activity on the landscape before deciding; sandbox projects can change quickly.
- Supporting tools that are not CNCF projects (for example Grafana for dashboards) may be used, but they are not the
  subject of the demo.
- Prefer a technology that changes the behaviour of *this* system. "It is installed and its UI opens" is not a demo.

## Ground rules

- Fork the repository. Your fork must deploy reproducibly with documented commands, ideally one script.
- Deliver Kubernetes changes through Helm: change the chart's values or templates, add the technology's official chart
  as a [dependency](https://helm.sh/docs/topics/charts/#chart-dependencies), or install it as a separate release.
  Do not apply hand-edited YAML that is not in the repository.
- Keep application code changes minimal and explain each one.
- Name at least one limitation or trade-off of the technology, ideally one you hit yourself.

## Deliverables

1. `PROJECT.md` in your fork: the problem, the chosen technology and why, architecture diagram, setup steps.
2. A demo script (live or recorded) that shows the before/after on the running system.
3. Evidence of the effect: a measurement, dashboard, log excerpt or failure that no longer happens.
4. The limitation or trade-off, and what you would do next.

## Extension points in the system

| Hook | Where | Typical use |
|---|---|---|
| Pod annotations | `<component>.podAnnotations` in the chart | sidecar injection (service mesh, Dapr), scrape hints |
| Extra environment variables | `<component>.extraEnv` | OpenTelemetry exporter settings, feature flags |
| External Postgres | `postgres.enabled=false`, `postgres.external.host` | operator-managed database |
| External NATS | `nats.enabled=false`, `nats.externalUrl` | NATS JetStream cluster, other brokers via bridges |
| Fault injection | `todoService.chaos.failureRate`, `.latencyMs` | resilience patterns, chaos experiments, alerting |
| Metrics | `/actuator/prometheus` on both Spring services | Prometheus, autoscaling on custom metrics |
| Structured logs | `SPRING_PROFILES_ACTIVE=json` (ECS JSON on stdout) | log collection and correlation |
| Health probes | `/actuator/health/liveness`, `/actuator/health/readiness` | rollout analysis, readiness gates |
| Events | NATS subjects `todo.*`, CloudEvents JSON | event-driven scaling, eventing, auditing |
| Instance identity | `X-Served-By`, `X-App-Version` response headers | traffic splitting, canary analysis |
| Chart tests | `templates/tests/` | automated verification after install or upgrade |

Missing a hook you need? Add it to the chart in your fork (new value, template condition, schema entry) and
document it. That is part of the work.

## Project ideas (non-exhaustive)

| Area | CNCF projects | What to demonstrate with this system |
|---|---|---|
| GitOps | Argo CD, Flux | deploy the chart by commit, drift detection and self-healing, promotion between environments |
| Progressive delivery | Argo Rollouts, Flagger | canary of todo-service 0.2.0, automated rollback using metrics or `X-App-Version` |
| Metrics and alerting | Prometheus | RED metrics per service; alert when `todoService.chaos.failureRate` raises the error rate |
| Tracing | OpenTelemetry, Jaeger | trace browser → nginx → service → database; propagate context across NATS |
| Logs | Fluent Bit, Fluentd | collect the JSON logs, correlate an event across both services by event id |
| Service mesh | Linkerd, Istio | mTLS between services; retries and timeouts against injected failures; traffic split |
| Ingress and TLS | Envoy Gateway, Contour, cert-manager | Gateway API routing for the frontend, automatic TLS certificates |
| Autoscaling | KEDA | scale activity-service on message backlog (requires JetStream) |
| Messaging | NATS JetStream, Strimzi (Kafka) | durable delivery and replay; compare with the at-most-once core NATS |
| Database | CloudNativePG | highly available Postgres, failover while the app runs, backups and restore |
| Chaos engineering | Chaos Mesh, LitmusChaos | Pod kills and network delay; show what breaks and which fix helps |
| Policy | Kyverno, Open Policy Agent (Gatekeeper) | reject root containers, unpinned image tags, missing resource limits |
| Supply chain | Harbor, Notary Project, in-toto | host images and the chart in a private registry, sign them, verify before deploy |
| Image builds | Cloud Native Buildpacks | images without a Dockerfile; compare size, layers and rebuild time with ours |
| Identity | Keycloak | OIDC login in the frontend, token validation in the services |
| Runtime security | Falco | detect a shell started in a container, a write below `/etc`, unexpected network traffic |
| Networking | Cilium | network policies between components, flow visibility |
| Developer portal | Backstage | catalog of the components, API documentation, ownership, links to dashboards |
| Application runtime | Dapr | replace the NATS client with Dapr pub/sub; compare coupling and portability |
