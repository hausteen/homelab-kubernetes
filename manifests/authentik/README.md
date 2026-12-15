| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| authentik/preinstall1 | istio/install | istio mtls and auth policy, authentik encryption key |
| authentik/preinstall2 | authentik/preinstall1, cloudnativepg/install, longhorn/install | cnpg database |
| authentik/install | authentik/preinstall2 | authentik server |
| authentik/postinstall | authentik/install, istio/postinstall2 or nginxgatewayfabric/postinstall | httproute to authentik server |
