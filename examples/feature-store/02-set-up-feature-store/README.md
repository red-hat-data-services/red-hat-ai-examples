# Step 2: Set up a feature store

[← Step 1: Configure the Feature Store](../01-configure-feature-store/README.md) ·
[Step 3: Use the Feature Store API →](../03-use-feature-store-api/README.md) ·
[Guide index](../README.md)

This step uses an **RHOAI user** with project `admin` permissions. The
project `admin` role includes permission to create `FeatureStore` resources with
`oc`. Creating one in the dashboard also needs an RHOAI admin account; see
[Create the feature store](#2-create-the-feature-store).

## Overview

You create one `FeatureStore` custom resource in an RHOAI project. The Feast
operator then:

1. creates a starter feature repository from the Feast `local` template, with
   demo data about drivers (`driver_hourly_stats`);
2. registers the feature definitions (`feast apply`);
3. starts the registry, online, and offline servers in one pod;
4. writes a client configuration that workbenches use in Step 3.

All three stores use files inside the pod (see
[Step 1](../01-configure-feature-store/README.md#choosing-where-the-data-is-stored)),
so no database is needed. The data is lost when the pod restarts, which is fine
for learning.

## Prerequisites

- [Step 1](../01-configure-feature-store/README.md) is complete.
- You are logged in with `oc` as an RHOAI user who can create projects, or who
  has `admin` on an existing project.

## Procedure

Run the commands from `examples/feature-store/02-set-up-feature-store/`.

### 1. Create the project

Create a data science project named `feature-store-demo` in the RHOAI
dashboard. The red outlines in the screenshots show where to click.

1. Click **Projects**, then **Create project**.

   ![Projects page with the Projects menu item and the Create project button highlighted](images/create-project.png)

2. Enter the name `Feature Store Demo`. The form shows that the resource name
   will be `feature-store-demo`. Click **Create**.

   ![Create project form with the Name field and the Create button highlighted](images/create-project-form.png)

A cluster admin can create the project with `oc` instead. Projects created
with `oc` do not show in the dashboard until they have the dashboard label, and
a project `admin` cannot add labels to a namespace:

```bash
oc new-project feature-store-demo --display-name="Feature Store Demo"
oc label namespace feature-store-demo opendatahub.io/dashboard=true
```

If you use a different project name, change `metadata.namespace` in
[feature-store.yaml](feature-store.yaml) too.

### 2. Create the feature store

Use the dashboard (option A) or `oc` (option B). Both create the same feature
store.

| | Option A: dashboard | Option B: `oc apply` |
| --- | --- | --- |
| Who | An RHOAI admin who also has `admin` on the project | A project `admin` |
| Needs | The [dashboard page](../01-configure-feature-store/README.md#show-the-page-that-creates-feature-stores) turned on in Step 1 | The file [feature-store.yaml](feature-store.yaml) |

An RHOAI admin is a member of an RHOAI admin group, such as `rhods-admins`. Cluster
admin is not needed. The dashboard page checks for permission to create
`FeatureStore` resources in the RHOAI namespace (`redhat-ods-applications`). RHOAI
admins have it, but a project `admin` does not.

#### Option A: Create it in the dashboard

1. Open **Settings → Environment setup → Feature stores** and click **Create
   feature store**.

   ![Feature stores page with the Feature stores menu item and the Create feature store button highlighted](images/wizard-feature-stores.png)

2. **Details**: enter the name `demo`, select the project **Feature Store Demo**,
   set **Source** to **Feast init**, and set **Template** to **local**. Click
   **Next**.

   ![Details step of the wizard with the Name, Project, Source, and Template fields highlighted](images/wizard-details.png)

   The wizard uses this one name for the `FeatureStore` resource and for the
   Feast project. The *Existing feature store detected* message appears when the
   cluster already has another feature store.

3. **Registry**: keep **Local registry**, **REST API**, **gRPC**, and
   **File-based**. Click **Next**.

   ![Registry step with Local registry, REST API, gRPC, and File-based highlighted](images/wizard-registry.png)

   If **Remote registry** is selected and locked, the cluster already has a
   feature store with the `feature-store-ui` label. The wizard then shares that
   store's registry. This guide needs its own registry, so use option B.

4. **Online & offline stores**: open **Online store server configuration** and
   turn on **Prometheus metrics**, which Step 4 needs. Then turn on **Enable
   offline store**, which Step 3 needs.

   ![Online store with Online store server configuration, Prometheus metrics, and Enable offline store highlighted](images/wizard-online-store.png)

5. Scroll down, open **Offline store server configuration**, and set **Log
   level** to **info**. Click **Next**. Do not skip this: the wizard adds an
   offline server only when one of its server settings is set.

   ![Offline store with Enable offline store, Offline store server configuration, and Log level highlighted](images/wizard-offline-store.png)

6. **Advanced options**: keep **Kubernetes RBAC** and click **Next**.

   ![Advanced options step with Kubernetes RBAC and the Next button highlighted](images/wizard-advanced.png)

7. **Review**: the **YAML preview** shows the resource that the wizard creates.
   Click **Create feature store**.

   ![Review step with the YAML preview and the Create feature store button highlighted](images/wizard-review.png)

8. Wait until the status is **Ready**. You can then skip
   [step 3](#3-wait-for-the-feature-store).

   ![Deployment page of the demo feature store with the Ready status and the completed conditions highlighted](images/wizard-ready.png)

#### Option B: Create it with `oc apply`

Review [feature-store.yaml](feature-store.yaml), then apply it:

```bash
oc apply -f feature-store.yaml
```

#### The fields used in this example

| Field | Purpose |
| --- | --- |
| `metadata.name` | Name of the feature store. Pods and services are named `feast-<name>`, for example `feast-demo-online`. |
| `metadata.labels[feature-store-ui]` | `enabled` makes the feature store appear in the dashboard and in the workbench form. |
| `spec.feastProject` | Name of the Feast project inside the store (`demo`). Workbenches refer to the store by this name. |
| `spec.feastProjectDir.init.template` | Creates a starter feature repository with demo data. `local` uses files only. |
| `spec.authz.kubernetes` | Callers authenticate with their OpenShift token. |
| `spec.services.runFeastApplyOnInit` | Runs `feast apply` when the pod starts, so the definitions are registered. This is the default, so the wizard does not write it. |
| `spec.services.registry.local.server` | Starts the registry server. `grpc` is used by the Python SDK; `restAPI` is used by the dashboard. |
| `spec.services.onlineStore.server` | Starts the online feature server. `metrics: true` turns on the Prometheus metrics used in Step 4. |
| `spec.services.offlineStore.server` | Starts the offline server, which builds training datasets for remote clients. |

#### The `feature-store-ui` label

The label `feature-store-ui: enabled` controls only whether RHOAI *shows* the
feature store in its UI:

- the **Develop & train → Feature store** pages, and
- the **Connected feature stores** list in the workbench form (Step 3).

It does not change how the feature store runs. Without the label, the servers
work the same and you can still reach them from code, but the dashboard and the
workbench form do not list the feature store. The dashboard reads the feature
definitions through the registry REST API, so keep `restAPI: true` as well.

To add the label to a feature store that already exists:

```bash
oc label featurestore/demo -n feature-store-demo feature-store-ui=enabled
```

### 3. Wait for the feature store

```bash
oc wait featurestore/demo -n feature-store-demo \
  --for=jsonpath='{.status.phase}'=Ready --timeout=10m
```

### 4. Load the latest values into the online store

`feast apply` registers the definitions but does not copy data to the online
store. That copy is called *materialization*. The operator creates a CronJob
for it, suspended by default. Run it once:

```bash
oc create job --from=cronjob/feast-demo feast-demo-materialize -n feature-store-demo
oc wait job/feast-demo-materialize -n feature-store-demo --for=condition=complete --timeout=5m
oc logs job/feast-demo-materialize -n feature-store-demo
```

The log ends with lines such as
`driver_hourly_stats from <time> to <time>`.

To load the data again, for example after the pod restarts, use a new job name
such as `feast-demo-materialize-2`. A job name can be used only once.

## Verification

Check what the operator created:

```bash
oc get featurestore/demo -n feature-store-demo
oc get pods,services,configmaps -n feature-store-demo
```

You see:

- one pod `feast-demo-…` with 3/3 containers running (`registry`, `online`, `offline`);
- the services `feast-demo-registry`, `feast-demo-registry-rest`,
  `feast-demo-online`, and `feast-demo-offline`;
- the ConfigMap `feast-demo-client`, which holds the client
  `feature_store.yaml`.

List the registered feature views from inside the pod:

```bash
oc exec -n feature-store-demo deploy/feast-demo -c registry -- \
  bash -c 'cd /feast-data/demo/feature_repo && feast feature-views list'
```

If the feature store does not become ready, look at its status and events:

```bash
oc describe featurestore/demo -n feature-store-demo
oc get events -n feature-store-demo --sort-by='.lastTimestamp'
```

## Explore the feature store in the dashboard

Open **Develop & train → Feature store** in the RHOAI dashboard. Every page has
a **Feature store** selector at the top; choose **demo**. The red outlines in the
screenshots show where to click.

Each part below starts with a short explanation of the term. The example is a
taxi company that keeps facts about its drivers, so that a model can make
predictions about them.

### Overview page

The **Metrics** tab counts the objects in the feature store: entities, data
sources, datasets, features, feature views, and feature services. Most of them
are explained below. A *dataset* is a saved copy of training data that you can
use again.

![Feature store overview with the demo selector and the Metrics tab highlighted](images/overview-metrics.png)

**Lineage** is the family tree of your data. It shows where a piece of
information came from and who uses it. If a number looks wrong, you follow the
lines back to its source. Before you change something, you follow them forward
to see what it affects.

The **Lineage** tab draws this map: data sources and entities feed feature
views, and feature views feed feature services.

![Lineage graph of the demo feature store with the Lineage tab highlighted](images/overview-lineage.png)

### Entities

An **entity** is the person or thing that you collect information about, such
as a driver, a customer, or a product. Each one has an ID, so that the facts
about driver 1001 are never mixed with those about driver 1002.

The demo has the entity `driver`, identified by `driver_id`. (`__dummy` is
an internal entity that Feast adds for feature views without an entity.)

![Entities page listing driver and __dummy, with the Entities menu item highlighted](images/entities.png)

### Data sources

A **data source** is the place where the raw information is kept, such as a
file or a database table. At the taxi company, it is the log where every trip is
written down.

The demo has file sources (Parquet files), push sources (for streaming writes),
and a request source (values sent with each request).

![Data sources page listing the file, push, and request sources, with the Data sources menu item highlighted](images/data-sources.png)

### Features

A **feature** is one fact about an entity that helps a model make a
prediction. For a driver, that can be the number of trips per day or how often
the driver accepts a trip. If you picture a spreadsheet with one row per
driver, each column is a feature.

The page lists every feature with its type and the feature view it belongs to:

![Features page listing acc_rate, avg_daily_trips, and conv_rate, with the Features menu item highlighted](images/features.png)

### Feature views

A **feature view** is a group of related features that belong together, like
one labeled sheet in a spreadsheet file. It says which facts are on the sheet,
whom they describe (the entity), and where they come from (the data source).

The list shows four feature views, including `driver_hourly_stats`. Click
**driver_hourly_stats** to open it.

![Feature views page with the Feature views menu item and the driver_hourly_stats link highlighted](images/feature-views.png)

The **Details** tab shows its data source and entity:

![driver_hourly_stats details with its data source and entity, Details tab highlighted](images/feature-view-details.png)

The **Lineage** tab shows the family tree of this one feature view: the data
source and entity that feed it, and the feature services that use it:

![driver_hourly_stats lineage with the entity, data source, and feature services, Lineage tab highlighted](images/feature-view-lineage.png)

**Materialization** means copying the latest values from the full history to a
small, fast storage called the *online store*. It is like saving a phone number
in your phone: the number is the same, but you get it at once. The saved copy
does not refresh itself, so you repeat the copy to keep it up to date.

The **Materialization** tab shows the time range that was loaded into the
online store by the job in step 4:

![driver_hourly_stats materialization interval, Materialization tab highlighted](images/feature-view-materialization.png)

### Feature services

A **feature service** is the list of features that one model needs, saved under
a name. It is like a recipe: it lists what is needed, so everyone who uses it
gets the same features, both when the model learns and when it makes real
predictions.

The demo has three versions of a driver activity service:

![Feature services page listing driver_activity_v1, v2, and v3, with the Feature services menu item highlighted](images/feature-services.png)

## Going further

To use production storage, add a `persistence` section per store. The
`store.secretRef` points to a Secret that holds the store settings exactly as
they would appear in `feature_store.yaml`. For example, a PostgreSQL online
store and SQL registry:

```yaml
spec:
  services:
    onlineStore:
      persistence:
        store:
          type: postgres
          secretRef:
            name: feature-store-data-stores
    registry:
      local:
        persistence:
          store:
            type: sql
            secretRef:
              name: feature-store-data-stores
```

This guide does not cover setting up the database. See the RHOAI
documentation for the full set of options.

## Next steps

Continue with [Step 3: Use the Feature Store API](../03-use-feature-store-api/README.md).
