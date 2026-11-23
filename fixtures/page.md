---
title: Running stateful workloads
content_type: concept
weight: 20
---

# Stateful workloads

In this page, we are going to learn about stateful apps. Under the hood, a Stateful Set
gives each Pod a stable identity, i.e. a name that survives restarts. It's simply a
controller, and it works out of the box on-premise, in the cloud, and on any Cloud Native
platform that runs kubernetes.

## Before You Begin

Please read the overview of Persistent Volumes. In order to follow along, you need a
cluster and the kubectl tool. The new StatefulSet feature is currently in beta.

kube-scheduler places each Pod on a node. The apiserver stores the result, and the
volume object records which node holds it. A "headless Service" is a Service with no
cluster IP. Click "Create" when you are done.

The YAML file specifies the replica count. The replica count will be read by the
controller. Set the "replicas" field to 3, and run the Pods in the kube-system namespace.
Open the web.yaml file in the /manifests/stateful directory. Set the value of
`podManagementPolicy` to "Parallel". The `StatefulSet` keeps one PersistentVolumeClaim
per Pod. Events have an associated "stage." Run "kubectl apply" to create it. Read the
behaviour notes [here](#notes) or in the <a href="/docs/">docs</a>.

{{< note >}}
**Note:** Ordered deletion is coming soon.
{{< /note >}}

### Create the [StatefulSet](/docs/concepts/workloads/controllers/statefulset/)

```shell
$ kubectl apply -f web.yaml
```

```yaml
apiVersion: apps/v1 # earlier versions use apps/v1beta2
kind: StatefulSet  
metadata:
  name: foo
```

1. Apply the manifest.
2. Watch the Pods start.

**Check the result**

Name | Value
:--- | :----
replicas | 3

#### Notes

The controller starts Pods in order. It waits for each one. Then it starts the next. It
never skips one. It stops on a failure. It reports the failure in an event. You can
read the event with kubectl.
