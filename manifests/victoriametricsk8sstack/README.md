| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| victoriametricsk8sstack/preinstall | nothing | victoriametrics operator |
| victoriametricsk8sstack/install | victoriametricsk8sstack/preinstall, longhorn/install | logs/metrics/traces databases and agents |
| victoriametricsk8sstack/postinstall | victoriametricsk8sstack/install, istio/postinstall2 or nginxgatewayfabric/postinstall | httproutes, metrics scrape configs |
