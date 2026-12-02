# Step 1: Configure the Feature Store

[Step 2: Set up a feature store →](../02-set-up-feature-store/README.md) ·
[Guide index](../README.md)

This step uses an **RHOAI admin** account with permission to configure RHOAI
components. After it, an RHOAI user with project `admin` permissions can follow
Steps 2 and 3 without cluster-wide access.

## Overview

### What a feature store does

A *feature* is an input value for a model, for example "a driver's acceptance
rate over the last hour". Without a feature store, each team computes features
in its own training code and again in its own serving code. The two versions
drift apart, and the model sees different values in production than in
training.

A feature store fixes this:

- **One definition.** You define each feature once, in Python, and register it.
- **Two ways to read it.** Training jobs read *historical* values that are
  correct for each point in time. Online inference reads the *latest* values in
  milliseconds.
- **Discovery.** Everyone can see which features exist, who owns them, and
  where the data comes from.

You need one when several models or teams reuse the same features, when online
inference needs low-latency feature lookups, or when training/serving skew is
hurting model quality.

### How the Feature Store runs in RHOAI

```text
RHOAI admin                                  RHOAI user (project admin)
    │ enables the component (this step)          │ creates a FeatureStore (Step 2)
    ▼                                            ▼
Feast operator ─────── reconciles ───────► FeatureStore custom resource
(redhat-ods-applications)                      │
                                               ▼  in the user's project
                              ┌──────────────────────────────────────┐
                              │ pod feast-<name>                     │
                              │  ├─ registry server  (definitions)   │
                              │  ├─ online server    (latest values) │
                              │  └─ offline server   (training data) │
                              └──────────────────────────────────────┘
                                   │                       │
                client config ConfigMap            label feature-store-ui
                (feast-<name>-client)               │
                                   ▼                       ▼
                     Workbench (Step 3)      Dashboard Feature store pages
```

| Part | What it does |
| --- | --- |
| Feast operator | Watches `FeatureStore` resources and creates the pods, services, client config, and network policies for each one. |
| Registry server | Stores the feature definitions: entities, data sources, feature views, feature services. |
| Online server | Returns the latest feature values for given entity keys over HTTPS. |
| Offline server | Builds training datasets with point-in-time correct joins over Apache Arrow Flight. |
| Client config | A `feature_store.yaml` that points the Python SDK at the three servers. RHOAI mounts it into workbenches. |

### Choosing where the data is stored

Each server needs storage. The table shows what this guide uses and what to
consider for production. Check the RHOAI documentation for the stores that are
supported in your release.

| Store | This guide (Step 2) | Typical production choice |
| --- | --- | --- |
| Registry | File in the pod | `sql` registry on PostgreSQL, so definitions survive pod restarts and can be shared |
| Online store | SQLite file in the pod | PostgreSQL or Redis |
| Offline store | Parquet files read with Dask | Files on S3-compatible storage (`dask` or `duckdb`), or a data warehouse |

How to choose the **online store**:

| Online store | Choose it when |
| --- | --- |
| SQLite (default) | You are learning or testing. One pod, data lives in the pod's storage. Not for production. |
| PostgreSQL | You already run PostgreSQL and need moderate request rates. Simple to operate and back up. |
| Redis | You need the lowest latency or very high request rates. Data is kept in memory. |

The operator also accepts other online store types, such as `dynamodb`,
`bigtable`, `cassandra`, `mysql`, `milvus`, and `mongodb`. To list every type
your cluster accepts:

```bash
oc explain featurestore.spec.services.onlineStore.persistence.store.type
```

## Prerequisites

You need:

- Red Hat OpenShift AI 3.6 installed on OpenShift;
- an `oc` client matching your OpenShift version, logged in to the cluster;
- an RHOAI admin account with permission to manage the `DataScienceCluster`
  and the dashboard configuration.

## Procedure

### Enable the Feature Store component

Find the `DataScienceCluster` resource used by your RHOAI installation:

```bash
oc get datasciencecluster
```

Check the current state of the Feature Store (`default-dsc` below):

```bash
oc get datasciencecluster default-dsc \
  -o jsonpath='{.spec.components.data.featureStore.managementState}{"\n"}'
```

If it does not print `Managed`, enable it:

```bash
oc patch datasciencecluster default-dsc --type=merge \
  -p '{"spec":{"components":{"data":{"featureStore":{"managementState":"Managed"}}}}}'
```

The Feature Store and the Data Registry share the `data` section but have
separate management states. Changing one does not change the other.

### Show the Feature Store in the dashboard

The dashboard hides the Feature Store pages when `disableFeatureStore` is
`true` in the dashboard configuration. Check it:

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.disableFeatureStore}{"\n"}'
```

An empty result or `false` means the pages are shown. If it prints `true`,
turn the pages on:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  --type=merge -p '{"spec":{"dashboardConfig":{"disableFeatureStore":false}}}'
```

### Show the page that creates feature stores

In Step 2 you can create the feature store in the dashboard or with `oc`. The
dashboard page is off by default. To use it, turn it on:

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  --type=merge -p '{"spec":{"dashboardConfig":{"featureStoreAdmin":true}}}'
```

Reload the dashboard. **Settings → Environment setup → Feature stores** is now in
the menu. Skip this if you use `oc` in Step 2.

## Verification

Wait until the data components report ready, then check the operator:

```bash
oc wait --for=condition=DataReady datasciencecluster/default-dsc --timeout=10m

oc get deployment feast-operator-controller-manager -n redhat-ods-applications
```

The deployment shows `1/1` ready.

In the RHOAI dashboard, open **Develop & train → Feature store**. The
**Overview** page loads. Its counts stay at zero until you finish Step 2; the
screenshot below was taken after Step 2.

![Feature store overview page with the Develop & train and Feature store menu items highlighted](images/feature-store-overview.png)

If the menu entry is missing, check the operator and its events from a
**cluster-admin terminal**:

```bash
oc describe deployment feast-operator-controller-manager -n redhat-ods-applications
oc get events -n redhat-ods-applications --sort-by='.lastTimestamp' | grep -i feast
```

## Next steps

Continue with [Step 2: Set up a feature store](../02-set-up-feature-store/README.md).
