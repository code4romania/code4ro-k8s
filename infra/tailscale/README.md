# Tailscale

The [Tailscale Kubernetes operator](https://tailscale.com/kb/1236/kubernetes-operator) is deployed by
the `tailscale` Argo CD app (`infra/argo-apps/tailscale.yaml`). It serves the internal UIs (Argo CD,
Grafana, Terrakube) as Tailscale ingresses, and it proxies the Kubernetes API so you can run
`kubectl` from your laptop without going through the bastion.

## kubectl over Tailscale

The operator runs its API server proxy in **auth mode** (`apiServerProxyConfig.mode: "true"`). The
proxy is the tailnet device `tailscale-operator.serval-mark.ts.net`, tagged `tag:k8s-operator`. It
checks who you are on the tailnet and calls the Kubernetes API as you, using impersonation. Your
laptop holds no Kubernetes credentials.

Access is controlled in two places:

| Where | What |
|-------|------|
| Tailnet policy (Tailscale admin console) | `group:k8s` lists who may use the proxy, and a grant maps it to the Kubernetes group `tailnet-cluster-admins` |
| `rbac.yaml` (this folder) | Binds the Kubernetes group `tailnet-cluster-admins` to `cluster-admin` |

### Tailnet policy

The tailnet policy is not in this repo. The relevant part:

```json
"groups": {
  "group:k8s": ["<github-username>@github"]
},
"grants": [
  {
    "src": ["group:k8s"],
    "dst": ["tag:k8s-operator"],
    "ip": ["tcp:443"],
    "app": {
      "tailscale.com/cap/kubernetes": [
        { "impersonate": { "groups": ["tailnet-cluster-admins"] } }
      ]
    }
  }
]
```

### Giving someone access

Tailscale can't read GitHub teams: group sync only works with Okta, Microsoft Entra ID and Google
Workspace. `group:k8s` is therefore a hand-kept copy of the GitHub team `k8s`.

- **Add:** add them to the GitHub team `k8s` **and** to `group:k8s` in the tailnet policy. Copy their
  exact login from the Users page in the Tailscale admin console.
- **Remove:** remove them from both.

### Laptop setup

Once you're in `group:k8s` and connected to the tailnet:

```bash
tailscale configure kubeconfig tailscale-operator
kubectl auth whoami   # should show <you>@github and group tailnet-cluster-admins
kubectl get nodes
```

### When the proxy is down

The proxy runs inside the operator pod. If the operator is down, use the bastion.

## Resolving tailnet hostnames inside the cluster

See `coredns-custom.yaml` and [infra/terrakube/README.md](../terrakube/README.md).
