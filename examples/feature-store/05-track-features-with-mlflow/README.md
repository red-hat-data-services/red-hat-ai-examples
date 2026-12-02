# Step 5: Track features with MLflow

[← Step 4: Monitor the feature store](../04-monitor-feature-store/README.md) ·
[Guide index](../README.md)

This step needs a **cluster admin** to create the MLflow server. The rest uses
the same **RHOAI user** with project `admin` permissions as Steps 2 and 3.

## Overview

MLflow records your training runs and models. With the MLflow integration of
the feature store turned on, Feast adds the features to those records for you:

| Question | Where the answer is |
| --- | --- |
| Which features was this model trained on? | The `feast.*` tags and the `feast_features.json` file on the training run |
| Which features does this registered model need? | `store.mlflow.resolve_features(...)` returns its feature service |
| Can I build the same training data again? | The `entity_df.parquet` file on the training run holds the rows you asked for |
| Which training run is behind this prediction? | The `feast.training_run_id` tag on the prediction run |

You run the notebook
[Track_Features_With_MLflow.ipynb](Track_Features_With_MLflow.ipynb) and then
look at the result in the RHOAI dashboard. In the dashboard, the MLflow
*workspace* is the OpenShift project (`feature-store-demo`) and the MLflow
*experiment* is the Feast project (`demo`).

Feast records features only when a run is active. Reading features outside a
run works as before and records nothing.

## Prerequisites

- [Step 3](../03-use-feature-store-api/README.md) is complete and
  `feast-workbench` is running.
- The `mlflowoperator` component is `Managed` in the `DataScienceCluster`:

  ```bash
  oc get datasciencecluster \
    -o jsonpath='{.items[0].spec.components.mlflowoperator.managementState}{"\n"}'
  ```

- A cluster admin account for the first procedure.

## Procedure

Run the commands from `examples/feature-store/05-track-features-with-mlflow/`.

### 1. Create the MLflow server (cluster admin)

Check whether the cluster already has an MLflow server:

```bash
oc get mlflow
```

If it lists `mlflow` with `AVAILABLE` set to `True`, go to
[step 2](#2-turn-on-mlflow-in-the-feature-store).

> **Warning:** Creating the server affects other projects. When the server is
> available, the Feast operator turns MLflow on for **every** `FeatureStore`
> without a `spec.mlflow` section and restarts its pod. A feature store that
> keeps its data inside the pod **loses that data**. This includes a Data
> Registry that uses pod storage.

Before you continue, list the feature stores on the cluster. For each one, check
where it keeps its data, and back it up if needed:

```bash
oc get featurestore -A
```

To keep MLflow off for a feature store, set `spec.mlflow.enabled: false` on it
first. This guide did not test that setting.

Then create the server. Review [mlflow.yaml](mlflow.yaml) and apply it. The name
must be `mlflow`, and there is one server for the whole cluster:

```bash
oc create -f mlflow.yaml
oc wait mlflow/mlflow --for=condition=Available --timeout=10m
```

The server takes about five minutes to become available.

This example keeps runs and models in SQLite and files on one 10 GiB volume. For
production, use PostgreSQL and S3-compatible storage.

### 2. Turn on MLflow in the feature store

The dashboard wizard from Step 2 has no MLflow settings, so use `oc` for this
change, even if you created the feature store in the dashboard.
[feature-store.yaml](feature-store.yaml) is the file from Step 2 with one
section added:

```yaml
spec:
  mlflow:
    enabled: true
    autoLog: true
    autoLogEntityDf: true
```

| Field | Purpose |
| --- | --- |
| `enabled` | Turns on the integration. The operator finds the MLflow server and adds its address to the client configuration. |
| `autoLog` | Records the feature service, feature views, and features when you read features in a run. |
| `autoLogEntityDf` | Also saves the rows you asked features for, so you can rebuild the training data. |

Apply it and wait until the feature store is ready again:

```bash
oc apply -f feature-store.yaml
oc wait featurestore/demo -n feature-store-demo \
  --for=jsonpath='{.status.applied.mlflow.autoLogEntityDf}'=true --timeout=5m
oc rollout status deployment/feast-demo -n feature-store-demo --timeout=10m
```

If you created the feature store in the dashboard, `oc apply` warns that an
annotation is missing. It adds the annotation by itself, so you can ignore the
warning.

The pod restarts, which clears the demo online store. Load the values again. A
job name can be used only once, so choose a new one if this name exists:

```bash
oc create job --from=cronjob/feast-demo feast-demo-materialize-mlflow -n feature-store-demo
oc wait job/feast-demo-materialize-mlflow -n feature-store-demo \
  --for=condition=complete --timeout=5m
```

The client configuration in the workbench updates by itself after a minute or
two. You do not need to restart the workbench. To check it:

```bash
oc exec -n feature-store-demo feast-workbench-0 -c feast-workbench -- \
  grep -A 6 '^mlflow:' /opt/app-root/src/feast-config/demo
```

### 3. Run the notebook

1. In JupyterLab, upload
   [Track_Features_With_MLflow.ipynb](Track_Features_With_MLflow.ipynb) and open
   it, as in [Step 3](../03-use-feature-store-api/README.md#2-upload-and-run-the-notebook).
2. In the first code cell, set `FEAST_VERSION` to the Feast version of your
   feature store server.
3. Click **Run → Run All Cells**.

The notebook prints links to the runs. They use an address inside the cluster,
so they do not open in your browser. Use the dashboard instead, as shown below.

## Verification

The notebook prints the following results:

- Section 2: `MLflow is on: True`.
- Section 4: the artifacts `entity_df.parquet` and `feast_features.json`, and a
  table of `feast.*` tags.
- Section 5: `Feature service: driver_activity_v2` for the registered model.
- Section 6: the tag `feast.training_run_id` with the ID of the training run.
- Section 7: 20 rows in the original request, and 20 rows read back from MLflow.

Then look at the same records in the dashboard. The red outlines in the
screenshots show where to click and what to look for.

1. Open **Develop & train → Experiments**, select the project **Feature Store
   Demo**, and click **demo**. Use the search box if the list is long.

   ![Experiments page with the Experiments menu item, the project selector, and the demo experiment highlighted](images/experiments.png)

2. The **Runs** list shows the training and the prediction run. The training run
   is linked to a version of `driver_model`. The version number goes up each time
   you run the notebook. Click **train-driver-model**.

   ![Runs of the demo experiment with train-driver-model and the driver_model link highlighted](images/experiment-runs.png)

3. The **Overview** tab shows the **Tags** that Feast added, such as
   `feast.feature_service` and `feast.feature_views`.

   ![Overview of the train-driver-model run with the Overview tab and the feast tags highlighted](images/train-run-tags.png)

4. Click **Artifacts**. `feast_features.json` lists the features, and
   `entity_df.parquet` holds the rows of the request.

   ![Artifacts of the train-driver-model run with the Artifacts tab and the two Feast files highlighted](images/train-run-artifacts.png)

5. Go back to **demo** and click **predict-driver-model**. Its tags name the
   model, the model version, and the training run.

   ![Overview of the predict-driver-model run with the feast tags highlighted](images/predict-run-tags.png)

6. Go back to **demo** and click **Models**. It lists the model, its source run,
   and the registered model `driver_model`.

   ![Models of the demo experiment with the Models menu item and the driver_model link highlighted](images/experiment-models.png)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `MLflow is on: False` | The workbench has the old client configuration. Wait a minute or two, check it with the `grep` command in [step 2](#2-turn-on-mlflow-in-the-feature-store), and restart the kernel. |
| An error about the `kubernetes` package | Install `mlflow[kubernetes]`, as in the first code cell, and restart the kernel. |
| Sign-in or permission errors from MLflow | RHOAI sets `MLFLOW_TRACKING_URI`, `MLFLOW_TRACKING_AUTH`, and `MLFLOW_K8S_INTEGRATION` in the workbench and gives it access through the role binding `feast-workbench-mlflow`. Check them with `oc exec -n feature-store-demo feast-workbench-0 -c feast-workbench -- env` and `oc get rolebinding -n feature-store-demo`. |
| An error about missing `val_to_add` | The demo feature services need the request values `val_to_add` and `val_to_add_2` in every row. |
| Online values or predictions are empty | The feature store pod restarted. Run the materialization job again with a new name. |
| The MLflow server is not `Available` | Look at its status: `oc describe mlflow mlflow`. |

`pip` warnings about `opentelemetry`, and MLflow warnings that `artifact_path`
is deprecated or that there are no artifacts at path `model`, do not affect this
notebook.

## Clean up

First [delete the project](../README.md#clean-up). To keep it, remove the
`mlflow` section from the demo feature store by applying the file from Step 2
again.

> **Warning:** The next command deletes the MLflow server with all its runs and
> models, for every project on the cluster. Run it only if you created the
> server for this guide and nobody else uses it. Other feature stores that use
> the server can restart again.

```bash
oc delete mlflow mlflow
```

## Next steps

You have finished the guide. To remove everything, see
[Clean up](../README.md#clean-up).
