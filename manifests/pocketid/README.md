| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| pocketid/preinstall1 | istio/install | istio mtls and auth policy, pocket-id encryption key |
| pocketid/preinstall2 | pocketid/preinstall1, cloudnativepg/install, longhorn/install | cnpg database |
| pocketid/install | pocketid/preinstall2 | pocket-id server |
| pocketid/postinstall | pocketid/install, istio/postinstall2 or nginxgatewayfabric/postinstall | httproute to pocket-id server |
