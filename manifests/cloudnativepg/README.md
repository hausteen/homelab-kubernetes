| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| cloudnativepg/install | nothing | cnpg service |



I don't want to lose this work. Here's how to have flux cd do proper health checks against a cnpg db/cluster.
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: <>
  namespace: flux-system
spec:
  dependsOn:
  - name: <>
    namespace: flux-system
  sourceRef:
    kind: GitRepository
    name: flux-system
    namespace: flux-system
  interval: 10m
  timeout: 10m
  prune: true
  wait: false # flux doesn't know how to monitor a cnpg cluster correctly by default. solution is to use a manual health check and expression
  healthChecks:
  - apiVersion: postgresql.cnpg.io/v1
    kind: Cluster
    name: <>
    namespace: <>
  healthCheckExprs:
  - apiVersion: postgresql.cnpg.io/v1
    kind: Cluster
    current: has(status.conditions) && status.conditions.exists(c, c.type == 'Ready' && c.status == 'True' && c.reason == 'ClusterIsReady')
  path: <>
...
