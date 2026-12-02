# Step 4: Monitor the feature store

[← Step 3: Use the Feature Store API](../03-use-feature-store-api/README.md) ·
[Step 5: Track features with MLflow →](../05-track-features-with-mlflow/README.md) ·
[Guide index](../README.md)

This step needs a **cluster admin** to turn on monitoring and grant access.
After that, any user with that access can run the query.

## Overview

The online feature server from Step 2 exposes Prometheus metrics, because
`metrics: true` is set in
[feature-store.yaml](../02-set-up-feature-store/feature-store.yaml). The Feast
operator also created a `ServiceMonitor` and a `NetworkPolicy` for OpenShift
monitoring, so you do not need to configure the scrape yourself.

In this step you turn on OpenShift monitoring for user projects, get the Thanos
Querier endpoint, and query the Feast metrics.

```text
Feature server (feast-demo-online)  →  OpenShift user workload monitoring  →  Thanos Querier  →  your query
```

## Prerequisites

- [Step 3](../03-use-feature-store-api/README.md) is complete. Its notebook
  sends requests to the feature server, so the metrics have values.
- A cluster admin account for the first two procedures.

## Procedure

Run the commands from `examples/feature-store/04-monitor-feature-store/`.

### 1. Enable monitoring for user projects (cluster admin)

This is a cluster-wide setting. OpenShift also starts to collect metrics from
other user projects that have a `ServiceMonitor` or `PodMonitor`.

Check whether the monitoring configuration already exists:

```bash
oc get configmap cluster-monitoring-config -n openshift-monitoring
```

If it does not exist, create it from
[enable-user-workload-monitoring.yaml](enable-user-workload-monitoring.yaml):

```bash
oc create -f enable-user-workload-monitoring.yaml
```

If it exists, add `enableUserWorkload: true` under `data/config.yaml` and keep
the other settings:

```bash
oc edit configmap cluster-monitoring-config -n openshift-monitoring
```

Wait until the monitoring pods are running:

```bash
oc get pods -n openshift-user-workload-monitoring
```

The list includes `prometheus-user-workload` pods.

### 2. Allow a user to query (cluster admin)

The Thanos Querier route needs the `cluster-monitoring-view` cluster role. It
gives read access to the metrics of the whole cluster, so grant it only to users
who should have that access:

```bash
oc adm policy add-cluster-role-to-user cluster-monitoring-view <user>
```

### 3. Get the Thanos Querier endpoint

```bash
TOKEN=$(oc whoami -t)
HOST=$(oc -n openshift-monitoring get route thanos-querier \
  -o jsonpath='{.status.ingress[].host}')
echo "https://$HOST"
```

If you cannot read the route, ask a cluster admin for the host name.

### 4. Query the Feast metrics

```bash
curl -G -H "Authorization: Bearer $TOKEN" "https://$HOST/api/v1/query" \
  --data-urlencode 'query=feast_feature_server_request_total{namespace="feature-store-demo"}'
```

## Verification

The query returns `"status":"success"` and at least one result from
`feast-demo-online`. New metrics can take a few minutes to appear after you
enable monitoring.

To check that the scrape works, run the same command with this query. The value
is `1` when OpenShift can reach the feature server:

```text
up{namespace="feature-store-demo", job="feast-demo-online"}
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `403 Forbidden` | Your account does not have the `cluster-monitoring-view` role. |
| The result is empty | Run the Step 3 notebook to create requests, wait a few minutes, and try again. Check that `metrics: true` is set on the online store server. |
| A certificate error from `curl` | Your cluster uses a private ingress certificate. Pass its CA with `--cacert <file>`. |

## Next steps

Continue with [Step 5: Track features with MLflow](../05-track-features-with-mlflow/README.md).
To stop here and remove everything, see [Clean up](../README.md#clean-up).
