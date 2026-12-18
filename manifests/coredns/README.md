| Folder (Path) | Depends On (Path) | What It Gives You |
| ------------- | ----------------- | ----------------- |
| coredns/preinstall | nothing | corefile, zonefile, kubedns corefile |
| coredns/install | coredns/preinstall, cilium/postinstall1 or metallb/postinstall | coredns service |


Here's how the dns queries and forwarding work since its a little tricky:
In Talos Linux:
  - I have the host dns caching server enabled. This allows the host processes to use it to send all the dns queries. It allows for encrypted dns connections as well. The dns servers are defined in the talos machineconfig patches.
  - I have forwardKubeDNSToHost enabled. This allows kubedns to send its queries to this host dns caching server (to share the same cache). You also get the benefits of the encrypted dns connections too.
  - Docs: https://docs.siderolabs.com/talos/v1.14/networking/host-dns#forwarding-kube-dns-to-host-dns
In Kubernetes:
  - kubedns
    - I overwrite its default configmap with my custom configmap (corefile). My version points to my custom domain and points everything else at the host dns caching server. /etc/resolv.conf will actually point to the 169.254.116.108 that talos set up for us (due to forwardKubeDNSToHost = true) so that we dont have routing loops.
  - my coredns service
    - It authoritatively answers queries for my custom domain. It points to the host dns caching server for everything else.
    - The pod's dnsPolicy = default. its a critical setting. leave at 'default'. it tells kubelet to use the host's /etc/resolv.conf file (which points to the 169 address just like kubedns does). That way my service can resolve any other query.
    - Docs: https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-dns-policy
The biggest win is that its a piece of cake to point any talos cluster at any upstream dns server I want, whether my dns service or internet upstreams. I just simply configure it in my machineconfig patches when i build the cluster.
