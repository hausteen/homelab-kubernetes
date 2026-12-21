| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| victoriametricsk8sstack/preinstall | nothing | victoriametrics operator |
| victoriametricsk8sstack/install1 | victoriametricsk8sstack/preinstall, longhorn/install | logs/metrics/traces databases |
| victoriametricsk8sstack/install2 | victoriametricsk8sstack/install1, longhorn/install | logs/metrics/traces agents |
| victoriametricsk8sstack/postinstall | victoriametricsk8sstack/install2, istio/postinstall2 or nginxgatewayfabric/postinstall | httproutes, metrics scrape configs |
