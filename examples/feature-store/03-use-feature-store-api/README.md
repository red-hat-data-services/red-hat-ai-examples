# Step 3: Use the Feature Store API

[← Step 2: Set up a feature store](../02-set-up-feature-store/README.md) ·
[Step 4: Monitor the feature store →](../04-monitor-feature-store/README.md) ·
[Guide index](../README.md)

This step uses the same **RHOAI user** with project `admin` permissions as
Step 2.

## Overview

You create a workbench connected to the feature store and run the notebook
[Feature_Store_API_Walkthrough.ipynb](Feature_Store_API_Walkthrough.ipynb).
It shows the three ways applications read features:

| Read | Used for | API |
| --- | --- | --- |
| Online features | Real-time inference: the latest values for a few entities, in milliseconds | `store.get_online_features(...)` |
| Historical features | Training: point-in-time correct values for many rows | `store.get_historical_features(...)` |
| REST | Applications that do not use Python | `POST /get-online-features` on the online server |

When you connect a feature store to a workbench, RHOAI mounts its client
configuration at `/opt/app-root/src/feast-config/<feast project>`. For this
guide the file is `/opt/app-root/src/feast-config/driver_ranking`. It points
the Feast SDK at the registry, online, and offline servers from Step 2, and the
SDK signs every call with the workbench's OpenShift token.

> **Note:** The workbench form shows example code with the path
> `/opt/app-root/config/feast_configs/fs_banking.yaml`. In the tested release,
> the file is mounted at the path above, named after the Feast project, with no
> `.yaml` extension.

## Prerequisites

- [Step 2](../02-set-up-feature-store/README.md) is complete, including the
  materialization job.
- You have `admin` on the `feature-store-demo` project.

## Procedure

### 1. Create the workbench and connect the feature store

The red outlines in the screenshots show where to click.

1. In the RHOAI dashboard, open **Projects → Feature Store Demo**, select the
   **Workbenches** tab, and click **Create workbench**.

   ![Workbenches tab of the Feature Store Demo project with the Create workbench button highlighted](images/create-workbench-button.png)

2. Enter the name `feast-workbench`. For **Image selection**, choose a Jupyter
   CPU image with Python 3.12, for example **Jupyter | CPU | Python 3.12**, and
   select the version for your RHOAI release in **Version selection**.

   ![Create workbench form with the Name, Image selection, and Version selection fields highlighted](images/workbench-name-image.png)

3. Scroll down to **Connected feature stores** and click **Select feature
   stores**.

   ![Connected feature stores section with the Select feature stores button highlighted](images/select-feature-stores.png)

4. Select **driver_ranking** (project `feature-store-demo`) and click
   **Connect**.

   ![Connect feature stores dialog with the driver_ranking row and the Connect button highlighted](images/connect-feature-stores.png)

5. Check that **driver_ranking** is listed, then click **Create workbench**.
   Do not copy the path from the **Example code** box; use the path described
   in the [overview](#overview).

   ![Workbench form listing the connected driver_ranking feature store, with the Create workbench button highlighted](images/create-workbench.png)

6. Wait until the workbench has started, then click its name to open
   JupyterLab.

   ![feast-workbench in the Workbenches list with its name link highlighted](images/open-workbench.png)

### 2. Upload and run the notebook

1. In JupyterLab, click the **Upload** button and upload
   [Feature_Store_API_Walkthrough.ipynb](Feature_Store_API_Walkthrough.ipynb).
   Double-click the notebook to open it. The `feast-config` folder holds the
   client configuration of the connected feature store.

   ![JupyterLab file browser with the Upload button and the uploaded notebook highlighted](images/upload-notebook.png)

2. In the first code cell, set `FEAST_VERSION` to the Feast version of your
   feature store server. The default, `0.66.0`, is the version in RHOAI 3.6.
   To check it:

   ```bash
   oc exec -n feature-store-demo deploy/feast-demo -c online -- feast version
   ```

3. Click **Run → Run All Cells**.

   ![JupyterLab Run menu with Run All Cells highlighted](images/run-all-cells.png)

## Verification

The notebook prints the following results.

Section 2 shows the SDK version, the mounted configuration, and the
definitions read from the registry: the project `driver_ranking`, the entity
`driver`, and the feature views `driver_hourly_stats` and
`driver_hourly_stats_fresh`.

![Notebook output with the Feast SDK version, the mounted configuration, and the registry contents highlighted](images/notebook-connect-output.png)

Section 3 shows the latest feature values for drivers 1001, 1002, and 1003:

![Notebook output with the online features table highlighted](images/notebook-online-output.png)

Section 4 shows a training table with one row per driver and timestamp:

![Notebook output with the historical features training table highlighted](images/notebook-historical-output.png)

Section 5 shows `REST status: 200` and the same online values from the REST
API:

![Notebook output with REST status 200 and the REST results table highlighted](images/notebook-rest-output.png)

In the dashboard, **Develop & train → Feature store → Overview → View connected
workbenches** now lists `feast-workbench` in `feature-store-demo`:

![Connected workbenches dialog listing feast-workbench in the feature-store-demo project](images/connected-workbenches.png)

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `FileNotFoundError` for the config file | The feature store is not connected. Edit the workbench, select **driver_ranking** under **Connected feature stores**, and restart it. List the mounted files with `ls /opt/app-root/src/feast-config/`. |
| `driver_ranking` is not in the **Select feature stores** list | Check that the `FeatureStore` has the label `feature-store-ui: enabled` and is `Ready`. |
| Online values are `None` | The feature store pod may have restarted, which clears the demo data. Run the materialization job from [Step 2](../02-set-up-feature-store/README.md#4-load-the-latest-values-into-the-online-store) again with a new job name, such as `feast-demo-materialize-2`. |
| Errors that mention protobuf, gRPC, or unknown fields | The SDK and server versions differ. Install the server's version and restart the kernel. |
| The workbench stays in `Starting` | Look at the pod events: `oc get events -n feature-store-demo --sort-by='.lastTimestamp'`. |

`pip` can print warnings about `opentelemetry` package versions when it
installs Feast. They do not affect this notebook.

## Next steps

Continue with [Step 4: Monitor the feature store](../04-monitor-feature-store/README.md).
