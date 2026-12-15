| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| nginxgatewayfabric/preinstall | nothing | gateway api crds |
| nginxgatewayfabric/install | nginxgatewayfabric/preinstall | nginxgatewayfabric control plane |
| nginxgatewayfabric/postinstall | metallb/postinstall, certmanager/postinstall1, nginxgatewayfabric/install | clusteringress-frontdoor gateway |
