| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| istio/preinstall | nothing | gateway api crds |
| istio/install | istio/preinstall | istio service mesh |
| istio/postinstall1 | istio/install | istio waypoint and strict mtls in defaule namespace |
| istio/postinstall2 | istio/install, metallb/postinstall, certmanager/postinstall1 | clusteringress-frontdoor gateway |
