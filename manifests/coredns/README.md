| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| coredns/preinstall | nothing | corefile, zonefile, kubedns corefile |
| coredns/install | coredns/preinstall, metallb/postinstall | coredns service |
