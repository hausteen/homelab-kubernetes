| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| externalsecretsoperator/install | nothing | external secrets operator service |
| externalsecretsoperator/postinstall | externalsecretsoperator/install, openbao/install, trustmanager/postinstall | cluster secret store to openbao |
