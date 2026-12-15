| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| longhorn/install | nothing | longhorn service, storage classes |
| longhorn/postinstall | longhorn/install, istio/postinstall2 or nginxgatewayfabric/postinstall | httproute to longhorn service |
