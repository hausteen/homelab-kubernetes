| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| coredns/preinstall | nothing | corefile, zonefile, kubedns corefile |
| coredns/install | coredns/preinstall, cilium/postinstall1 or metallb/postinstall | coredns service |
