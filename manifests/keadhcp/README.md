| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| keadhcp/install | cilium/postinstall1 or metallb/postinstall | kea dhcp service |

Kea does not strictly need reloader, but if you want the pod to pick up any changes to the configmap, then you do need it.
