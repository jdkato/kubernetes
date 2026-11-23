---
title: Running Stateful Workloads
content_type: concept
weight: 20
---

This page teaches you about stateful apps. Internally, a StatefulSet gives each Pod a
stable identity, that is, a name that survives restarts. It's a controller, and it works
by default on-premises, in the cloud, and on any cloud native platform that runs
Kubernetes.

## Before you begin

Read the overview of PersistentVolumes. To follow along, you need a cluster and the
`kubectl` tool. In version 1.9, the StatefulSet feature is in Beta.

The kube-scheduler places each Pod on a node. The API server stores the result, and the
Volume object records which node holds it. A _headless Service_ is a Service with no
cluster IP. Click **Create** to finish.

The YAML file specifies the replica count. The controller reads the replica count. Set
the `replicas` field to 3, and run the Pods in the `kube-system` namespace.

Open the `web.yaml` file in the `/manifests/stateful` directory. Set the value of
`podManagementPolicy` to Parallel. The StatefulSet keeps one PersistentVolumeClaim per
Pod. Events have an associated "stage".

Run `kubectl apply` to create it. Read the [behavior notes](#notes) or the
[docs](/docs/).

{{< alert color="info" title="Note" >}}
Ordered deletion is in Beta.
{{< /alert >}}

### Create the StatefulSet

Read the [StatefulSet concept](/docs/concepts/workloads/controllers/statefulset/).

```shell
kubectl apply -f web.yaml
```

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
```

1. Apply the manifest.
1. Watch the Pods start.

### Check the result

{{< table caption="Replica settings" >}}
Name | Value
:--- | :----
replicas | 3
{{< /table >}}

### Notes

The controller starts Pods in order. It waits for each one, then starts the next. It
never skips one. It stops on a failure and reports the failure in an event.
