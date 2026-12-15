| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| kiali/install | nothing | kiali operator |
| kiali/postinstall | kiali/install, istio/postinstall2 or nginxgatewayfabric/postinstall | kiali instance, httproute to kiali |
