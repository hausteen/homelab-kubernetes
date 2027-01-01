| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| grafana/install | longhorn/install, istio/postinstall2 or nginxgatewayfabric/postinstall | grafana service, httproute to grafana |

# Here's how to set up the IDP oidc connection for this:
# This is a public client, so there is no secret.
# client id = grafana
# pkce = true
# callback url = https://<YOUR_GRAFANA_URL>/login/generic_oauth
# the users' groups that grafana is expecting are = GrafanaAdmin, GrafanaEditor, GrafanaViewer
