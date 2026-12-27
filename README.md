# Smirnov Labs Helm Charts

Helm charts for [ClusterMind](https://clustermind.ai), AI diagnostics for Kubernetes.

| Chart | Description |
|-------|-------------|
| [clustermind-edge](charts/clustermind-edge/) | The ClusterMind agent. It runs in your cluster and reports to app.clustermind.ai. |

## Install the agent

You need:

- Kubernetes 1.29 or later, managed (EKS, GKE, AKS) or self-hosted. The agent checks Longhorn, Argo CD and cert-manager where they are installed, and needs none of them.
- Linux AMD64 or ARM64 nodes, including mixed clusters. Chart 0.3.2 and later select the matching image automatically; see [Node architectures](#node-architectures).
- Outbound HTTPS from the cluster to api.clustermind.ai.
- A default StorageClass, for the agent's 1Gi Redis volume. New EKS clusters have none; see [Storage](#storage).
- Helm 3.8 or later.

1. In the [dashboard](https://app.clustermind.ai), add the cluster under **Clusters**, with **Let ClusterMind make changes you approve** left on. The dashboard then shows the cluster's agent token and its executor token, each once. For a cluster added without them, open **Settings**, then **Cluster connections**, and click **Manage** on the cluster's row. In the **Approved changes** section, click **Generate executor token**.
2. Create the namespace, and store both tokens and a Redis password in it:

   ```bash
   kubectl create namespace clustermind
   kubectl -n clustermind create secret generic clustermind-agent-token --save-config \
     --from-literal=CLUSTER_API_KEY=<agent token>
   kubectl -n clustermind create secret generic clustermind-super-agent-token --save-config \
     --from-literal=EXECUTOR_TOKEN=<executor token>
   kubectl -n clustermind create secret generic clustermind-redis-auth \
     --from-literal=REDIS_PASSWORD="$(openssl rand -hex 32)"
   ```

   `--save-config` lets you update a token Secret later with `kubectl apply`.

3. Install the chart:

   ```bash
   helm install clustermind-edge oci://ghcr.io/smirnov-labs/charts/clustermind-edge \
     --version 0.5.0 \
     --namespace clustermind \
     --set controlPlane.existingSecret=clustermind-agent-token \
     --set superAgent.enabled=true \
     --set superAgent.existingSecret=clustermind-super-agent-token \
     --set redis.auth.existingSecret=clustermind-redis-auth
   ```

Within a minute or two the cluster shows as connected in the dashboard. Scans use your workspace's Anthropic API key, which you set in the dashboard under **Settings**. The agent gets that key and its Slack access from ClusterMind. The chart takes no Anthropic or Slack credentials.

The agent reads the cluster and cannot read Secrets. If the cluster runs Prometheus, the agent also finds it by its Service labels and reads metrics from its query API over plain HTTP. The super-agent runs the changes someone approves in ClusterMind, such as cordoning a node or deleting a stuck pod. It runs an approved kubectl command only with the verbs label, annotate, cordon, uncordon, delete, drain and patch, and reports any other, such as exec, scale or rollout restart, as not run. It has broad write access, Secrets included; [rbac-readwrite.yaml](charts/clustermind-edge/templates/rbac-readwrite.yaml) lists everything it can do. For an agent that changes nothing, leave out the executor token and Redis Secrets and the last three `--set` lines. You can [turn approved changes on](#turn-on-approved-changes) later.

To check on the agents:

```bash
kubectl -n clustermind get pods
kubectl -n clustermind logs statefulset/clustermind-edge -c agent
kubectl -n clustermind logs deployment/clustermind-edge-super-agent
```

If the agent's log shows `websocket_connection_failed` with `"reason": "unauthorized"`, the Secret doesn't hold the cluster's current token.

The chart won't install into the `default` namespace, or without a token. With `superAgent.enabled`, it also won't install without the executor token and the Redis password.

### Node architectures

Chart **0.3.2** and later work on Linux AMD64, ARM64 and mixed clusters with the
same installation command. Both agents select Linux nodes without an architecture
restriction. Kubernetes pulls the matching variant of the multi-platform image
for whichever node runs the pod. Redis also supports both architectures.

The default edge image is release `v1.12.0`. CI built it on native AMD64 and ARM64
runners and ran the runtime and bundled-tool checks on each before publishing it.
Chart installs pin that tag, so they do not follow the mutable `latest` tag.

You can still restrict either agent with `agent.nodeSelector` or
`superAgent.nodeSelector`. Custom image overrides must support the architectures
you allow. Chart 0.3.1 and earlier still default to AMD64-only images.

When upgrading an existing release, remove old `image.tag` and architecture
overrides if you want automatic selection. To discard values retained by earlier
installs, use `--reset-values` and reapply your token, storage and other custom
settings, for example:

```bash
helm upgrade clustermind-edge oci://ghcr.io/smirnov-labs/charts/clustermind-edge \
  --version 0.5.0 --namespace clustermind --reset-values \
  --set controlPlane.existingSecret=clustermind-agent-token \
  --set superAgent.enabled=true \
  --set superAgent.existingSecret=clustermind-super-agent-token \
  --set redis.auth.existingSecret=clustermind-redis-auth
```

Leave out the last three `--set` lines if the release runs without the super-agent.

### Storage

Redis keeps the agent's conversations and Slack thread ownership on a 1Gi volume from the cluster's default StorageClass. If the cluster has no default StorageClass, the install stops and says so. Then either name a class:

```bash
--set redis.persistence.storageClass=gp3
```

or keep Redis in memory, which loses that state whenever the pod restarts:

```bash
--set redis.persistence.enabled=false
```

On EKS, volumes also need the Amazon EBS CSI driver add-on.

### Rotate the agent token

After you regenerate the token in the dashboard, update the Secret and restart the agent:

```bash
kubectl -n clustermind create secret generic clustermind-agent-token \
  --from-literal=CLUSTER_API_KEY=<new agent token> \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n clustermind rollout restart statefulset/clustermind-edge
```

### Turn on approved changes

An agent installed without the super-agent can read the cluster and change nothing, even when someone approves a change. To add the super-agent to an existing release:

```bash
kubectl -n clustermind create secret generic clustermind-super-agent-token \
  --from-literal=EXECUTOR_TOKEN=<executor token> \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n clustermind create secret generic clustermind-redis-auth \
  --from-literal=REDIS_PASSWORD="$(openssl rand -hex 32)"
helm upgrade clustermind-edge oci://ghcr.io/smirnov-labs/charts/clustermind-edge \
  --namespace clustermind \
  --reset-then-reuse-values \
  --set superAgent.enabled=true \
  --set superAgent.existingSecret=clustermind-super-agent-token \
  --set redis.auth.existingSecret=clustermind-redis-auth
```

Generate the executor token in the dashboard. Open Settings, then Cluster connections, and click Manage on the cluster's row. In the Approved changes section, click Generate executor token. The dashboard shows these same commands with the token filled in. `--reset-then-reuse-values` needs Helm 3.14 or later. It keeps the values you installed with and adds the new chart's defaults.

[rbac-readwrite.yaml](charts/clustermind-edge/templates/rbac-readwrite.yaml) lists everything the super-agent can do.

### Rotate the executor token and the Redis password

After you regenerate the executor token in the dashboard, run the commands it shows. They update the Secret and restart the super-agent, which reads the token only at startup:

```bash
kubectl -n clustermind create secret generic clustermind-super-agent-token \
  --from-literal=EXECUTOR_TOKEN=<new executor token> \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n clustermind rollout restart deployment/clustermind-edge-super-agent
```

Those commands update `clustermind-super-agent-token`. If you gave the token to the chart with `superAgent.executorToken`, the chart keeps it in a Secret of its own (`clustermind-edge-super-agent-token` for a release named `clustermind-edge`), so change the token with Helm instead, and the super-agent restarts by itself. `read -rs` waits for you to paste the token without echoing it, so it stays out of your shell history:

```bash
read -rs EXECUTOR_TOKEN
helm upgrade clustermind-edge oci://ghcr.io/smirnov-labs/charts/clustermind-edge \
  --namespace clustermind \
  --reset-then-reuse-values \
  --set superAgent.executorToken="$EXECUTOR_TOKEN"
unset EXECUTOR_TOKEN
```

To rotate the Redis password, change the Secret, then restart the agent's StatefulSet and the super-agent. Each reads the password only at startup:

```bash
kubectl -n clustermind create secret generic clustermind-redis-auth \
  --from-literal=REDIS_PASSWORD="$(openssl rand -hex 32)" \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n clustermind rollout restart statefulset/clustermind-edge
kubectl -n clustermind rollout restart deployment/clustermind-edge-super-agent
```

If you gave the password to the chart with `redis.auth.password`, change it with Helm instead, and both pods restart by themselves. `read -rs` waits for you to paste the new password (at least 16 characters, such as the output of `openssl rand -hex 32`) without echoing it, so it stays out of your shell history:

```bash
read -rs REDIS_PASSWORD
helm upgrade clustermind-edge oci://ghcr.io/smirnov-labs/charts/clustermind-edge \
  --namespace clustermind \
  --reset-then-reuse-values \
  --set redis.auth.password="$REDIS_PASSWORD"
unset REDIS_PASSWORD
```

### Upgrade

Run `helm upgrade` with the flags you installed with. Each chart version deploys the agent version in its `appVersion`; set `image.tag` to run a different release.

**From 0.2.0:**

- 0.2.0 made the release own its namespace and later versions don't, so a plain upgrade deletes the namespace and everything in it. Tell Helm to keep it first:

  ```bash
  kubectl annotate namespace <namespace> helm.sh/resource-policy=keep
  ```

- 0.3.0 turns on Redis AOF, and Redis starts empty on the first restart after that. To keep its data, switch AOF on in the running Redis before you upgrade:

  ```bash
  kubectl -n <namespace> exec <release>-clustermind-edge-0 -c redis -- redis-cli config set appendonly yes
  ```

  The pod is `clustermind-edge-0` if you named the release `clustermind-edge`.

**Upgrading to 0.4.0:**

With `superAgent.enabled`, the chart needs the executor token from the dashboard, a Redis password of at least 16 characters, and edge v1.10.0 or later. Create both Secrets and set `superAgent.existingSecret` and `redis.auth.existingSecret`, as in "Turn on approved changes". Upgrade with `--reset-then-reuse-values`, which adds 0.4.0's new defaults to the values you installed with; `--reuse-values` takes the installed values alone.

If you set `image.tag` to an earlier release, add `--set image.tag=` to the `helm upgrade` to remove it, or set it to `v1.10.0` or later. `--reset-then-reuse-values` keeps the value you installed with, and the chart stops the upgrade on an earlier release.

With the super-agent off, your existing values are enough: Redis listens on localhost, and the Service lists the http and metrics ports.

**Upgrading to 0.5.0:**

No values change, so upgrade with the flags you installed with. Chart 0.5.0 deploys edge v1.12.0 and changes three things:

- The agent's read-only ClusterRole adds get and list on CloudNativePG `clusters` and list on `poddisruptionbudgets`. The account that runs `helm upgrade` needs those permissions itself to grant them, as a cluster admin has.
- The Redis sidecar's probes start fewer processes. Liveness runs `redis-cli ping` every 30 seconds instead of every 10, and readiness no longer runs it at all. A slow node then no longer gets a healthy Redis restarted.
- The super-agent runs approved kubectl commands only with the verbs label, annotate, cordon, uncordon, delete, drain and patch. It reports any other approved command, such as exec, scale or rollout restart, as not run. It needs a ClusterMind control plane at v1.11.8 or later, which app.clustermind.ai already runs.

### Uninstall

```bash
helm uninstall clustermind-edge --namespace clustermind
kubectl -n clustermind delete pvc redis-data-clustermind-edge-0
kubectl delete namespace clustermind
```

Helm leaves the Redis volume behind, so delete it yourself or keep it for a reinstall.

### Direct Slack mode

Without the control plane, the agent can take Slack events itself. Set `controlPlane.url=""`, the `slack` values, and `ingress` so Slack can reach `/slack/events`. Installs that use app.clustermind.ai don't need any of this.

The super-agent needs the control plane.

### Configuration

Every value is in [values.yaml](charts/clustermind-edge/values.yaml). The ones you are most likely to set:

| Value | Default | Meaning |
|-------|---------|---------|
| `controlPlane.existingSecret` | `""` | Secret with the agent token, under the key `CLUSTER_API_KEY` |
| `controlPlane.clusterApiKey` | `""` | The token itself, if you'd rather the chart create the Secret. It then also sits in Helm's release history. |
| `redis.persistence.storageClass` | `""` | StorageClass for the Redis volume. Empty uses the cluster default. |
| `redis.persistence.enabled` | `true` | `false` keeps Redis in memory |
| `redis.auth.existingSecret` | `""` | Secret with the Redis password, at least 16 characters. With `superAgent.enabled`, set this or `redis.auth.password`. |
| `redis.auth.existingSecretKey` | `REDIS_PASSWORD` | Key in that Secret that holds the Redis password |
| `redis.auth.password` | `""` | The Redis password itself, if you'd rather the chart create the Secret. It then also sits in Helm's release history. At least 16 characters; Redis does not start with a shorter one. Use a long random value, such as `openssl rand -hex 32`. |
| `superAgent.enabled` | `false` | Run changes approved in the dashboard. The install above turns it on. Needs the executor token, a Redis password and edge v1.10.0 or later. |
| `superAgent.existingSecret` | `""` | Secret with the executor token from the dashboard. With `superAgent.enabled`, set this or `superAgent.executorToken`. |
| `superAgent.existingSecretKey` | `EXECUTOR_TOKEN` | Key in that Secret that holds the executor token |
| `superAgent.executorToken` | `""` | The executor token itself, if you'd rather the chart create the Secret. It then also sits in Helm's release history. |
| `agent.nodeSelector` | `kubernetes.io/os: linux` | Nodes the agent can run on; AMD64 and ARM64 are selected automatically |
| `superAgent.nodeSelector` | `kubernetes.io/os: linux` | Nodes the optional super-agent can run on |
| `metrics.serviceMonitor.enabled` | `false` | Create Prometheus Operator ServiceMonitors for the agent and, when it runs, the super-agent |
| `metrics.prometheusRule.enabled` | `false` | Create alert rules, including one for a rejected agent token |

## Development

`tests/clustermind-edge.sh` lints the chart, renders it and checks the output. It needs Helm and Python 3 with PyYAML, and the pre-commit hooks run it when the chart changes. CI runs it with Helm 3.8 and Helm 4. A chart is published only from a `v*` tag that matches the version in Chart.yaml, and a published version is never replaced.

## License

Copyright Smirnov Labs. All rights reserved.
