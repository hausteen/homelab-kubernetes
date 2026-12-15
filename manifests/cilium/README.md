| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| cilium/install | fluxoperator/postinstall | cilium service |
| cilium/postinstall1 | cilium/install | layer 2 announcements, loadbalancer ip pools |
| cilium/postinstall2 | cilium/install, istio/postinstall2 or nginxgatewayfabric/postinstall | httproute to hubble |
