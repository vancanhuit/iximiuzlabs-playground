# Build and operate a k0s cluster over Tailscale

**Owner:** Lab operator | **Frequency:** As needed
**Last updated:** 2026-11-28 | **Last run:** 2026-11-28

Use this runbook to deploy and operate the eight-node Kubernetes cluster across two iximiuz Labs playgrounds. Complete Steps 1 through 10 before adding optional services.

The hosts use default Tailscale settings, file-based auth-key enrollment, and ordinary OpenSSH for administration. Preserve the direct `tailscale-k0s` recovery context when configuring proxy access.

## Choose a workflow

| Task | Follow |
| --- | --- |
| Build a new cluster | [Prerequisites](#prerequisites), then [core deployment](#core-deployment) |
| Add identity-based Kubernetes API access | [Configure identity-based API access](#configure-identity-based-api-access) |
| Expose Hubble UI | [Expose Hubble UI through Tailscale with HTTPS](#expose-hubble-ui-through-tailscale-with-https) |
| Deploy the Echo Server example | [Deploy Echo Server through Gateway API](#deploy-echo-server-through-gateway-api) |
| Deploy monitoring | [Deploy monitoring through Gateway API](#deploy-monitoring-through-gateway-api) |
| Upgrade or diagnose the cluster | [Recurring operations](#recurring-operations) and [troubleshooting](#troubleshooting) |
| Remove services or the cluster | [Rollback and safe teardown](#rollback-and-safe-teardown) |

## Network layout

The two playgrounds share one tailnet. Their three controllers run etcd and the API server. Only the five workers appear in `kubectl get nodes`.

| Network | Lab configuration |
| --- | --- |
| Nodes | Ordinary OpenSSH, etcd and API traffic use each host's `100.64.0.0/10` address on `tailscale0` (MTU `1280`). Workers reach the controllers through the local API proxy at `127.0.0.1:7443`. |
| Pods | Cilium allocates a `/24` per worker from `10.244.0.0/16`. Cross-node traffic uses VXLAN over Tailscale with Cilium MTU `1230`. |
| Services | Cilium handles `10.96.0.0/12` with kube-proxy replacement. Keep Pod and Service ranges out of Tailscale subnet advertisements. |

Keep each host's canonical name, matching `ssh.address` and `privateAddress`, and `privateInterface: tailscale0`. Bind the API only to its Tailscale address and include all controller names and addresses in its certificate SANs. Workers need Internet egress for registries and Tailscale coordination.

[![Lab architecture](architecture/lab-architecture.svg)](architecture/lab-architecture.svg)

See the [bootstrap sequence](architecture/bootstrap-journey.svg), [packet paths](architecture/network-data-paths.svg), and [diagram catalog](../diagrams.md#kubernetes-and-secrets).

## Current versions

Versions deployed to the two existing playgrounds on **2026-11-28**. [Live verification](#latest-maintenance)

| Component | Target |
| --- | --- |
| k0s (includes Kubernetes) | `v1.37.2+k0s.1` |
| Cilium and Hubble | Cilium and Relay `1.20.5`, Hubble UI and backend `0.13.7` |
| Tailscale nodes, operator, ingress and API proxies | `1.104.7` |
| cert-manager | `v1.21.3` |
| ingress-nginx | chart `4.15.1`, controller `v1.15.1` (final release) |
| Envoy Gateway | `v1.10.0`, Envoy Proxy `v1.40.2`, bundled Gateway API CRDs `v1.6.1` |
| ExternalDNS | chart `1.24.0`, controller `v0.24.0` |
| Echo Server | `0.9.2` |
| kube-prometheus-stack | chart `94.2.0`, Prometheus Operator `v0.95.2`, Prometheus `v3.16.0`, Grafana `13.3.2`, Alertmanager `v0.35.1` |
| Sonobuoy | `v0.57.5` |

The playground manifests install Tailscale from its stable Debian channel on startup. The Cilium chart bundles Hubble UI 0.13.6, so the [Cilium values](cilium-values.yaml) pin both 0.13.7 images by digest. Local tools, including kubectl and k0sctl, are pinned in [mise.toml](../../mise.toml).

Hubble HTTPS still uses the retired ingress-nginx controller. Its published test matrix ends at Kubernetes 1.35. Verify that endpoint on a fresh playground before upgrading a shared cluster. [Upstream support matrix](https://github.com/kubernetes/ingress-nginx/blob/controller-v1.15.1/README.md#supported-versions-table)

## Prerequisites

Complete every prerequisite before changing the cluster:

- [ ] Start both playgrounds from the repository [deployment guide](../../README.md)
- [ ] Obtain administrator access to the Tailscale tailnet
- [ ] Connect the control host to the same tailnet
- [ ] Obtain SSH root access to all eight hosts
- [ ] Configure SOPS access for `secrets/lab.sops.yaml`
- [ ] Install `mise`, `uv`, Tailscale, and the repository tools
- [ ] Confirm that no accepted route overlaps the Pod or Service CIDR
- [ ] Schedule an outage and back up data before disruptive changes

The machine hostnames must match [`k0s.yaml`](k0s.yaml):

```text
control-plane-01  control-plane-02  control-plane-03
node-01           node-02           node-03  node-04  node-05
```

## Core deployment

Follow Steps 1 through 10 in order for a new deployment. For later changes, use the matching recurring operation and preserve the architecture requirements.

### Step 1: Prepare the control host

Run these commands from the repository root.

```bash
mise install
ansible-lint \
  ansible/tailscale.yml \
  ansible/roles/tailscale_enrollment
ansible-playbook \
  -i ansible/inventories/kubernetes.ini \
  ansible/tailscale.yml --syntax-check
uv sync --locked
uv run --locked python -m unittest \
  scripts/test_update_k0s_tailscale_ips.py -v
```

### Step 2: Configure the tailnet policy

Create a policy from [`tailnet-policy.hujson`](tailnet-policy.hujson). Replace `tailscale_login` with the login from `tailscale status`.

The example retains this personal lab's wildcard grant. That grant allows every source to reach every destination. It also makes the narrower API grant redundant for network authorization.

Before inviting another member, replace the wildcard with reviewed grants for:

- Administrator access
- Cluster ports between the eight user-owned Kubernetes node addresses
- The `tag:k8s` API endpoint

An empty tag-owner list restricts assignment to administrator auth keys or scoped operator credentials. The Service approvers cover the four named API and application Services rather than every Service.

The shared policy retains `tag:lab` and Tailscale SSH rules for Incus. Kubernetes hosts use no tags and ordinary OpenSSH; their access depends on network grants and SSH keys.

**Expected result:** The Tailscale policy editor accepts the policy without warnings.

**If it fails:** Validate the login, tags, and HuJSON syntax. Do not weaken the policy to bypass validation.

### Step 3: Enroll every playground machine

Enroll the eight hosts using the two current playground run IDs.

```bash
ansible-playbook \
  -i ansible/inventories/kubernetes.ini \
  ansible/tailscale.yml \
  -e kubernetes_01_play_id=playground_run_id_1 \
  -e kubernetes_02_play_id=playground_run_id_2
```

The role decrypts only `tailscale.access_token`, which must belong to a tailnet administrator. It creates a reusable, preauthorized one-hour auth key and transfers it using protected files. After enrolling disconnected nodes, it removes the files and revokes the key.

For the Kubernetes inventory, the role runs `tailscale up --auth-key=file:/run/tailscale-auth-key` with no other options. Incus retains tagged enrollment and Tailscale SSH. If enrollment is interrupted, revoke the temporary key and remove `/run/tailscale-auth-key` from all eight hosts before retrying.

Verify root OpenSSH access over each node's Tailscale address. If a resumed host rejects the playground key, connect once with `labctl ssh RUN_ID --machine HOST --user root -- hostname`. Verify the hostname, then test `ssh -i ~/.ssh/iximiuz_labs_user root@HOST hostname`. Make the same key available to k0sctl through your SSH agent or the host's `ssh.keyPath` in a private config copy.

If this tailnet previously contained machines with the same hostnames, remove those stale device records before enrollment. Duplicate names receive suffixed MagicDNS names such as `node-01-1`, and the address updater intentionally rejects duplicate hostnames. Delete only records confirmed offline and belonging to destroyed playground sessions; never remove a live or unrelated device to make validation pass. Allow MagicDNS to converge before reusing canonical names.

Never put auth-key values in command arguments, logs, or tracked plaintext files. Do not enable `--accept-routes` or other non-default node options.

**Expected result:** `tailscale status` shows eight online, user-owned devices with their canonical hostnames.

**If it fails:** Check API access, key revocation, device approval, `labctl` access, node time, and Tailscale connectivity.

### Step 4: Verify the Tailscale underlay

Confirm peer discovery and SSH access from the control host:

```bash
tailscale status
tailscale ping control-plane-01
tailscale ping control-plane-02
tailscale ping control-plane-03
tailscale ping node-01
ssh root@control-plane-01 hostname
ssh root@node-01 hostname
```

Inspect one controller and one worker:

```bash
ssh root@control-plane-01 \
  'tailscale status; tailscale netcheck; ip -br addr show tailscale0'
ssh root@node-01 \
  'tailscale status; tailscale netcheck; ip -br addr show tailscale0'
```

Check cluster routes on the control host and every node:

```bash
(
  set -euo pipefail
  hosts=(control-plane-01 control-plane-02 control-plane-03 \
    node-01 node-02 node-03 node-04 node-05)
  ip route get 10.244.0.1
  ip route get 10.96.0.1
  for host in "${hosts[@]}"; do
    ssh root@"$host" \
      'ip route get 10.244.0.1; ip route get 10.96.0.1'
  done
)
```

Before Cilium installation, neither address may use another virtual private network (VPN) or subnet router.

Verify every host path between the two playgrounds is direct before
bootstrapping k0s:

```bash
(
  set -euo pipefail
  left=(control-plane-01 node-01 node-02 node-03)
  right=(control-plane-02 control-plane-03 node-04 node-05)
  for source in "${left[@]}"; do
    for target in "${right[@]}"; do
      ssh root@"$source" \
        tailscale ping --timeout=20s --until-direct=true "$target"
    done
  done
)
```

Tailscale uses its default UDP listener and discovers external mappings through Session Traversal Utilities for NAT (STUN) and NAT traversal. Keep that default on every host. Allow discovery to converge and repeat the full probe before diagnosing failed paths. Investigate playground NAT and placement without adding port overrides or custom Tailscale firewall rules.

**Expected result:** Every peer responds, hostnames are unique, `tailscale0` has a `100.x` address, and every cross-playground probe reports a public `IP:port` endpoint rather than DERP.

**If it fails:** Stop the deployment. Resolve missing peers, duplicate hostnames, relayed paths, or route overlap first.

### Step 5: Populate Tailscale addresses

Discover tailnet-specific addresses and preview the change:

```bash
uv run scripts/update_k0s_tailscale_ips.py --dry-run
uv run scripts/update_k0s_tailscale_ips.py
git diff -- docs/k0s/k0s.yaml
```

The updater requires every configured hostname to be online. It rejects duplicate names, reused addresses, and addresses outside `100.64.0.0/10`.

The updater changes only these values:

- Each host's `ssh.address`
- Each host's `privateAddress`
- Controller IPs in the API certificate SAN list

**Expected result:** The diff changes only the listed address fields.

**If it fails:** Restore connectivity or correct duplicate identities. Do not manually bypass updater validation.

### Step 6: Validate and bootstrap k0s

Inspect the generated configuration before applying it:

```bash
k0sctl apply --config docs/k0s/k0s.yaml --dry-run
```

Each controller's `spec.api.address` must use its Tailscale IP. Join validation must not use an iximiuz Labs `172.16.0.x` address.

Apply the validated configuration:

```bash
k0sctl apply --config docs/k0s/k0s.yaml
```

`spec.options.wait.enabled` remains `false`. Workers stay `NotReady` until Cilium starts because k0s uses a custom Container Network Interface (CNI).

Validate the control plane and etcd membership:

```bash
(
  set -euo pipefail
  for attempt in {1..24}; do
    members=$(ssh root@control-plane-01 k0s etcd member-list)
    nodes=$(ssh root@control-plane-01 \
      'k0s kubectl get nodes --no-headers' 2>/dev/null || true)
    [[ $(jq '.members | length' <<<"$members") -eq 3 ]] &&
      [[ $(wc -l <<<"$nodes") -eq 5 ]] && break
    sleep 5
  done
  [[ $(jq '.members | length' <<<"$members") -eq 3 ]]
  [[ $(wc -l <<<"$nodes") -eq 5 ]]
)
ssh root@control-plane-01 k0s status
ssh root@control-plane-02 k0s status
ssh root@control-plane-03 k0s status
ssh root@control-plane-01 k0s etcd member-list
ssh root@control-plane-01 k0s kubectl get nodes -o wide
```

**Expected result:** etcd lists three controller Tailscale addresses. Kubernetes lists five `NotReady` workers with `100.x` InternalIP values.

**If it fails:** Check `api.onlyBindToAddress: true`. Inspect the selected API address, then reconcile with `k0sctl`:

```bash
ssh root@control-plane-01 \
  "journalctl -u k0scontroller --no-pager | grep 'using api address'"
k0sctl apply --config docs/k0s/k0s.yaml --dry-run
k0sctl apply --config docs/k0s/k0s.yaml
```

### Step 7: Configure recovery API access

Create a protected admin kubeconfig. Back up an existing file, then replace the
old `tailscale-k0s` cluster, context, and dedicated user before merging so
`kubectl` cannot retain stale credentials from an earlier playground:

```bash
(
  set -euo pipefail
  mkdir -p ~/.kube
  if [[ -f ~/.kube/config ]]; then
    cp --backup=numbered --preserve=mode,timestamps \
      ~/.kube/config ~/.kube/config.pre-k0s
  fi

  tmp_kubeconfig=$(mktemp)
  base_kubeconfig=$(mktemp)
  merged_kubeconfig=$(mktemp)
  trap 'rm -f "$tmp_kubeconfig" "$base_kubeconfig" \
    "$merged_kubeconfig"' EXIT
  chmod 600 "$tmp_kubeconfig" "$base_kubeconfig" "$merged_kubeconfig"
  k0sctl kubeconfig --config docs/k0s/k0s.yaml \
    --cluster tailscale-k0s --user tailscale-k0s-admin >"$tmp_kubeconfig"

  if [[ -f ~/.kube/config ]]; then
    cp ~/.kube/config "$base_kubeconfig"
    KUBECONFIG="$base_kubeconfig" kubectl config delete-context \
      tailscale-k0s >/dev/null 2>&1 || true
    KUBECONFIG="$base_kubeconfig" kubectl config delete-cluster \
      tailscale-k0s >/dev/null 2>&1 || true
    KUBECONFIG="$base_kubeconfig" kubectl config delete-user \
      tailscale-k0s-admin >/dev/null 2>&1 || true
    KUBECONFIG="$base_kubeconfig:$tmp_kubeconfig" \
      kubectl config view --flatten >"$merged_kubeconfig"
  else
    cp "$tmp_kubeconfig" "$merged_kubeconfig"
  fi

  KUBECONFIG="$merged_kubeconfig" kubectl config get-contexts \
    tailscale-k0s >/dev/null
  install -m 600 "$merged_kubeconfig" ~/.kube/config
)

kubectl config use-context tailscale-k0s
kubectl config current-context
kubectl get --raw=/readyz
```

This kubeconfig contains a privileged client certificate. It connects directly to the first controller, so protect it as a recovery credential.

The design has no external virtual IP. Every controller address appears in the certificate SAN list. During recovery, an administrator can point the kubeconfig at another controller.

Do not set `spec.api.externalAddress` with k0s node-local load balancing. k0s does not support that combination.

**Expected result:** The context is `tailscale-k0s`, and `/readyz` returns `ok`.

**If it fails:** Confirm controller health, certificate SAN entries, Tailscale routes, and file permissions.

### Step 8: Install Cilium

Install Cilium with the checked-in values:

```bash
cilium install \
  --version 1.20.5 \
  --values docs/k0s/cilium-values.yaml
cilium status --wait
```

These settings bind Cilium to the Tailscale underlay:

- `k8sServiceHost: 127.0.0.1` and port `7443` use the worker-local API proxy
- `nodePort.directRoutingDevice: tailscale0` selects the node underlay
- `devices: [eth0, tailscale0]` selects the stable lab interfaces
- `routingMode: tunnel` and `tunnelProtocol: vxlan` tunnel Pod traffic
- `MTU: 1230` fits VXLAN within Tailscale's `1280` byte maximum transmission unit (MTU)
- `socketLB.hostNamespaceOnly: true` supports Tailscale operator proxy Pods

The configuration omits optional Layer 7 routing and encryption features. Tailscale encrypts the node underlay.

Hubble Relay may warn that its server listener lacks Transport Layer Security (TLS). The `ClusterIP` Service limits Relay access to the Hubble user interface (UI). Configure server TLS and client authentication before external exposure.

Do not raise the Pod MTU without measurements across every node pair. Encapsulation errors can stall large requests while health checks pass.

**Expected result:** `cilium status --wait` reports healthy agents and operators.

**If it fails:** Check the API proxy, selected devices, MTU, image pulls, and Cilium Pod logs.

### Step 9: Verify cluster networking

Check node readiness and system workloads:

```bash
kubectl get nodes -o wide
kubectl -n kube-system get pods -o wide
kubectl -n kube-system get daemonset kube-proxy
cilium status --wait
```

Run focused connectivity tests after bootstrap, network changes, and Cilium upgrades:

```bash
(
  set -euo pipefail
  context=tailscale-k0s
  trap 'cilium connectivity test --context "$context" --cleanup' EXIT

  cilium connectivity test \
    --context "$context" \
    --hubble=false \
    --ip-families ipv4 \
    --test '^no-policies/' \
    --test '^client-egress/' \
    --flow-validation disabled \
    --junit-file /tmp/cilium-connectivity-junit.xml \
    --timeout 15m
)
```

The selectors test Pod traffic, ClusterIP and NodePort Services, Domain Name System (DNS), and client egress. They omit the `dns-only` Layer 7 test because this cluster has no Envoy proxy. `cilium status --wait` verifies Relay deployment health separately. The traffic suite disables Hubble because flow validation is disabled; traffic test failures remain fatal.

Always run cleanup after a failed or interrupted test. The tested configuration executes 70 actions.

Inspect the effective MTU and peer path:

```bash
ssh root@node-01 ip -d link show tailscale0
ssh root@node-01 ip -d link show cilium_vxlan
kubectl -n kube-system exec daemonset/cilium -- \
  cilium-dbg shell -- db/show mtu
ssh root@node-01 tailscale ping node-02
```

Confirm the cross-playground worker paths remain direct with repeated probes:

```bash
(
  set -euo pipefail
  left=(node-01 node-02 node-03)
  right=(node-04 node-05)
  for attempt in 1 2 3; do
    for source in "${left[@]}"; do
      for target in "${right[@]}"; do
        ssh root@"$source" \
          tailscale ping --timeout=10s --until-direct=true "$target"
      done
    done
  done
)
```

Every response must report a public `IP:port` endpoint. Treat any DERP response
or failure to establish a direct connection as a failed underlay check.

**Expected result:** Five workers are `Ready`, system Pods run, and kube-proxy is absent. With `tailscale0` at `1280` and the Cilium Helm MTU at `1230`, Cilium reports `DeviceMTU 1230` and IPv4 `RouteMTU 1180` for VXLAN.

**If it fails:** Run cleanup, retain the JUnit file, and use the troubleshooting table before changing configuration.

### Step 10: Run Kubernetes conformance tests

Use `quick` after bootstrap. Before a Kubernetes or Cilium upgrade, set `mode=non-disruptive-conformance` (about two hours). Reserve `certified-conformance` for an empty, backed-up cluster with an outage window.

```bash
(
  set -euo pipefail
  mode=quick
  mise install sonobuoy@0.57.5
  sonobuoy=(mise exec sonobuoy@0.57.5 -- sonobuoy)
  cleanup=(delete --wait)
  if [[ $mode != quick ]]; then cleanup+=(--all); fi
  trap '"${sonobuoy[@]}" --context tailscale-k0s "${cleanup[@]}"' EXIT

  "${sonobuoy[@]}" --context tailscale-k0s run --mode "$mode" --wait
  results=$("${sonobuoy[@]}" --context tailscale-k0s retrieve /tmp)
  sha256sum "$results"
  "${sonobuoy[@]}" results "$results"
)
```

Retain the archive. Check for zero failed e2e tests and five passing log plugins. A quick run checks the harness. Use the certified profile for certification results. See the [last live results](#latest-maintenance).

## Optional services

Install only the services your environment needs. Complete the core deployment first.

The procedures are cumulative. Identity-based API access installs the Tailscale
operator. Hubble HTTPS adds the shared ingress ProxyGroup, cert-manager, and
ingress-nginx. Echo adds Envoy Gateway, Gateway API support, and ExternalDNS.
Monitoring reuses all of those shared components. Follow that order, stopping
after the last service you need.

### Configure identity-based API access

Use the direct kubeconfig for bootstrap and recovery. Install the Tailscale Kubernetes Operator when shared access needs Tailscale identity and Kubernetes role-based access control (RBAC).

The tailnet policy must include `tag:k8s-operator`, `tag:k8s`, grants, and the Service approver. Enable Hypertext Transfer Protocol Secure (HTTPS) on the [Tailscale DNS settings page](https://login.tailscale.com/admin/dns).

Create an Open Authorization (OAuth) client with `tag:k8s-operator` and these write scopes:

- General / Services
- Devices / Core
- Keys / Auth Keys

Store the values in the encrypted secrets file:

```yaml
tailscale:
  access_token: tailscale_api_access_token
  oauth:
    client_id: tailscale_operator_oauth_client_id
    client_secret: tailscale_operator_oauth_client_secret
  kubernetes_user: tailscale_login
```

Edit secrets only with `sops secrets/lab.sops.yaml`. Disable shell tracing before handling credentials.

Create the namespace:

```bash
kubectl --context tailscale-k0s create namespace tailscale \
  --dry-run=client -o yaml | \
  kubectl --context tailscale-k0s apply -f -
```

Create the OAuth Secret without exposing credentials in command arguments:

```bash
(
  set -e
  if [[ $- == *x* ]]; then
    printf 'Disable shell tracing before handling OAuth credentials.\n' >&2
    exit 1
  fi
  oauth_dir=$(mktemp -d)
  chmod 700 "$oauth_dir"
  trap 'rm -rf "$oauth_dir"' EXIT
  umask 077
  sops decrypt --extract \
    '["tailscale"]["oauth"]["client_id"]' \
    secrets/lab.sops.yaml >"$oauth_dir/client_id"
  sops decrypt --extract \
    '["tailscale"]["oauth"]["client_secret"]' \
    secrets/lab.sops.yaml >"$oauth_dir/client_secret"

  kubectl --context tailscale-k0s -n tailscale \
    create secret generic operator-oauth \
    --from-file=client_id="$oauth_dir/client_id" \
    --from-file=client_secret="$oauth_dir/client_secret" \
    --dry-run=client -o yaml | \
    kubectl --context tailscale-k0s apply -f -
)
```

Kubernetes Secrets need API-server encryption for encryption at rest. Use an external secret controller when the environment provides one.

Install the operator:

```bash
helm upgrade --install tailscale-operator \
  tailscale-operator \
  --repo https://pkgs.tailscale.com/helmcharts \
  --version 1.104.7 \
  --namespace tailscale \
  --kube-context tailscale-k0s \
  --set-string apiServerProxyConfig.allowImpersonation=true \
  --wait
kubectl --context tailscale-k0s -n tailscale \
  rollout status deployment/operator --timeout=5m
```

Apply the two-replica API proxy. Its ProxyClass pins the API proxy image, which the operator versions separately from ingress proxies.

```bash
kubectl --context tailscale-k0s apply -f docs/k0s/api-proxygroup.yaml

kubectl --context tailscale-k0s wait proxygroup/lab-k0s \
  --for=condition=ProxyGroupReady=true \
  --timeout=5m
```

The URL follows `https://lab-k0s.tailnet_dns_name.ts.net`.

The proxy authenticates the tailnet caller, then impersonates that identity at the API server. Tailnet grants control access to port 443. Kubernetes RBAC decides which resources the caller can use. Keep `apiServerProxyConfig.allowImpersonation=true` on every operator upgrade. [Identity and RBAC diagram](architecture/api-impersonation.svg)

In the Tailscale Services console, verify that both backends for `svc:lab-k0s` are approved under the exact Service approver in the checked-in policy. If a backend is pending, confirm it belongs to the API ProxyGroup before approving it.

Grant the owner administrator access without printing the identity:

```bash
(
  set -euo pipefail
  kubernetes_user=$(sops decrypt --extract \
    '["tailscale"]["kubernetes_user"]' secrets/lab.sops.yaml)
  trap 'unset kubernetes_user' EXIT

  kubectl --context tailscale-k0s create clusterrolebinding \
    tailscale-lab-k0s-admin \
    --clusterrole=cluster-admin \
    --user="$kubernetes_user" \
    --dry-run=client -o yaml | \
    kubectl --context tailscale-k0s apply -f -
)
```

Create separate `view` or namespace-scoped bindings for guests. Never add a guest login to the owner binding.

Configure the client and verify its identity:

```bash
proxy_url=$(kubectl --context tailscale-k0s get proxygroup lab-k0s \
  -o jsonpath='{.status.url}')
tailscale configure kubeconfig "$proxy_url"
proxy_context=$(kubectl config get-contexts -o name | \
  grep '^lab-k0s\..*\.ts\.net$')
kubectl --context "$proxy_context" auth whoami
kubectl --context "$proxy_context" get nodes
```

Keep the direct `tailscale-k0s` context. It remains the recovery path when cluster DNS, Cilium, or ProxyGroup fails.

**Expected result:** `ProxyGroupReady` is true. Two proxy Pods run on different workers, and `kubectl auth whoami` reports the Tailscale login.

**If it fails:** Check operator logs, Service approval, OAuth scopes, tailnet HTTPS, RBAC bindings, and Pod placement.

### Expose Hubble UI through Tailscale with HTTPS

Hubble Relay and Hubble UI are enabled by [`cilium-values.yaml`](cilium-values.yaml). Install cert-manager and ingress-nginx to terminate browser-trusted TLS without changing Cilium's Helm-owned `hubble-ui` ClusterIP Service:

[![Private Hubble UI HTTPS architecture](architecture/hubble-private-https.svg)](architecture/hubble-private-https.svg)

The DNS-only Cloudflare record points to the private Tailscale Service. Both replicas of `ProxyGroup/lab-ingress` advertise it. The `hubble-ui-tailscale` LoadBalancer selects ingress-nginx, which terminates TLS and routes to Cilium's `hubble-ui` Service. Keep the chart's own external Service disabled.

```bash
helm upgrade --install cert-manager \
  oci://quay.io/jetstack/charts/cert-manager \
  --version v1.21.3 \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true \
  --kube-context tailscale-k0s \
  --wait

helm upgrade --install ingress-nginx \
  ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --version 4.15.1 \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.enabled=false \
  --kube-context tailscale-k0s \
  --wait
```

Create the Cloudflare API token Secret without exposing the credential in command arguments. The token needs `Zone - DNS - Edit` and `Zone - Zone - Read` for `canhdinh.com`:

```bash
(
  set -e
  if [[ $- == *x* ]]; then
    printf 'Disable shell tracing before handling Cloudflare credentials.\n' >&2
    exit 1
  fi
  token_file=$(mktemp)
  trap 'rm -f "$token_file"' EXIT
  umask 077
  sops decrypt --extract \
    '["cloudflare"]["cert_manager_api_token"]' \
    secrets/lab.sops.yaml >"$token_file"

  kubectl --context tailscale-k0s -n kube-system \
    create secret generic cloudflare-api-token \
    --from-file=api-token="$token_file" \
    --dry-run=client -o yaml | \
    kubectl --context tailscale-k0s apply -f -
)
```

Render the ACME email from SOPS, apply the issuer, certificate, ingress, and Tailscale Service, then wait for issuance:

[![Cloudflare DNS-01 certificate sequence](architecture/hubble-dns01.svg)](architecture/hubble-dns01.svg)

```bash
(
  set -euo pipefail
  ACME_EMAIL=$(sops decrypt --extract \
    '["acme"]["email"]' secrets/lab.sops.yaml)
  export ACME_EMAIL
  trap 'unset ACME_EMAIL' EXIT
  envsubst <docs/k0s/hubble-ui-tls.yaml | \
    kubectl --context tailscale-k0s apply -f -
)

kubectl --context tailscale-k0s apply \
  -f docs/k0s/ingress-proxygroup.yaml
kubectl --context tailscale-k0s wait proxygroup/lab-ingress \
  --for=condition=ProxyGroupReady=true \
  --timeout=5m

kubectl --context tailscale-k0s apply \
  -f docs/k0s/hubble-ui-tailscale.yaml
kubectl --context tailscale-k0s -n kube-system \
  wait certificate/hubble-ui --for=condition=Ready=True \
  --timeout=5m
kubectl --context tailscale-k0s -n ingress-nginx \
  wait service/hubble-ui-tailscale \
  --for=jsonpath='{.status.conditions[?(@.type=="TailscaleIngressSvcConfigured")].message}'='2/2 proxy backends ready and advertising' \
  --timeout=5m
```

In the Cloudflare `canhdinh.com` zone, create or update the single `A` record for `hubble-ui.playground.canhdinh.com`. Set it to **DNS only** with TTL **Auto**. Use the `100.x` address printed below. ExternalDNS manages the Gateway routes separately.

```bash
kubectl --context tailscale-k0s -n ingress-nginx get service hubble-ui-tailscale \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}{"\n"}'
```

Wait until the DNS answer matches that address. cert-manager uses temporary DNS-01 TXT records to obtain and renew the certificate.

Verify certificate identity, redirect behavior, and private HTTPS access from a tailnet client:

```bash
dig +short hubble-ui.playground.canhdinh.com A
tailscale ping hubble-ui
curl --fail --show-error \
  --head http://hubble-ui.playground.canhdinh.com/
curl --fail --show-error \
  --head https://hubble-ui.playground.canhdinh.com/
openssl s_client \
  -connect hubble-ui.playground.canhdinh.com:443 \
  -servername hubble-ui.playground.canhdinh.com </dev/null 2>/dev/null | \
  openssl x509 -noout -issuer -subject -dates
```

**Expected result:** DNS returns the Service's `100.x` address, HTTP redirects to HTTPS, the certificate subject covers `hubble-ui.playground.canhdinh.com`, and HTTPS returns the Hubble UI only from a policy-authorized tailnet client. cert-manager renews the certificate and ingress-nginx reloads the updated Secret automatically.

**Client IP limitation:** This deployment exposes ingress-nginx through a Tailscale Layer 3 `LoadBalancer` Service. The selected ProxyGroup Pod forwards the connection to ingress-nginx, so ingress-nginx sees that proxy Pod IP rather than the tailnet client's `100.x` address. Setting `externalTrafficPolicy: Local`, `use-forwarded-headers`, or `proxy-real-ip-cidr` cannot recover an address that the Tailscale proxy did not pass in a trusted header or PROXY protocol record. Do not trust arbitrary incoming forwarding headers or enable PROXY protocol unless every connection comes from a trusted sender that emits it.

**If it fails:** Inspect `Certificate`, `Order`, and `Challenge` events; verify the Cloudflare token permissions and public TXT propagation; check ingress-nginx, the `hubble-ui` endpoints, the Tailscale Service and operator logs, the tailnet grant for `tag:k8s` on TCP ports `80` and `443`, and that the application `A` record remains DNS-only.

### Deploy Echo Server through Gateway API

Deploy Envoy Gateway as the Gateway API implementation, expose its managed Envoy Service through the Tailscale operator, and let ExternalDNS maintain the DNS-only Cloudflare record for `echo.playground.canhdinh.com`. The application address remains private: Cloudflare is authoritative for DNS and ACME DNS-01 only, while tailnet policy controls access to the Envoy gateway.

[![Echo Server private Gateway API architecture](architecture/echo-gateway-api.svg)](architecture/echo-gateway-api.svg)

The `tailscale` GatewayClass references the lab's EnvoyProxy. Envoy Gateway creates the data-plane Deployment and LoadBalancer Service. The Tailscale operator attaches that Service to `lab-ingress` and advertises `svc:gateway-envoy`. Edit the checked-in Gateway, HTTPRoute, and EnvoyProxy to change routing.

Install the pinned Envoy Gateway release. Its chart installs the Gateway API and Envoy Gateway CRDs before starting the controller:

```bash
helm upgrade --install envoy-gateway \
  oci://docker.io/envoyproxy/gateway-helm \
  --version v1.10.0 \
  --namespace envoy-gateway-system \
  --create-namespace \
  --kube-context tailscale-k0s \
  --wait

kubectl --context tailscale-k0s apply \
  -f docs/k0s/envoy-gateway-tailscale.yaml
kubectl --context tailscale-k0s wait gatewayclass/tailscale \
  --for=condition=Accepted=True --timeout=2m
```

Enable cert-manager's Gateway API controller after the CRDs exist, then create the application and controller namespaces:

```bash
helm upgrade cert-manager \
  oci://quay.io/jetstack/charts/cert-manager \
  --version v1.21.3 \
  --namespace cert-manager \
  --set crds.enabled=true \
  --set config.gatewayAPI.enabled=true \
  --kube-context tailscale-k0s \
  --wait

for namespace in echo external-dns; do
  kubectl --context tailscale-k0s create namespace "$namespace" \
    --dry-run=client -o yaml | \
    kubectl --context tailscale-k0s apply -f -
done
```

Create separate least-privilege Cloudflare Secrets for cert-manager and ExternalDNS. Both tokens need `Zone - DNS - Edit` and `Zone - Zone - Read` for `canhdinh.com`. Store the ClusterIssuer token in cert-manager's cluster resource namespace so application workloads cannot mount it:

```bash
(
  set -euo pipefail
  if [[ $- == *x* ]]; then
    printf 'Disable shell tracing before handling Cloudflare credentials.\n' >&2
    exit 1
  fi
  cert_token_file=$(mktemp)
  dns_token_file=$(mktemp)
  trap 'rm -f "$cert_token_file" "$dns_token_file"' EXIT
  umask 077
  sops decrypt --extract \
    '["cloudflare"]["cert_manager_api_token"]' \
    secrets/lab.sops.yaml >"$cert_token_file"
  sops decrypt --extract \
    '["cloudflare"]["external_dns_api_token"]' \
    secrets/lab.sops.yaml >"$dns_token_file"

  kubectl --context tailscale-k0s -n cert-manager \
    create secret generic cloudflare-api-token \
    --from-file=api-token="$cert_token_file" \
    --dry-run=client -o yaml | \
    kubectl --context tailscale-k0s apply -f -
  kubectl --context tailscale-k0s -n external-dns \
    create secret generic cloudflare-api-token \
    --from-file=api-token="$dns_token_file" \
    --dry-run=client -o yaml | \
    kubectl --context tailscale-k0s apply -f -
)
```

Render the shared ClusterIssuer's ACME contact without writing it to the repository:

```bash
(
  set -euo pipefail
  ACME_EMAIL=$(sops decrypt --extract \
    '["acme"]["email"]' secrets/lab.sops.yaml)
  export ACME_EMAIL
  trap 'unset ACME_EMAIL' EXIT
  envsubst <docs/k0s/cert-manager-cloudflare.yaml | \
    kubectl --context tailscale-k0s apply -f -
)

kubectl --context tailscale-k0s wait \
  clusterissuer/letsencrypt-cloudflare \
  --for=condition=Ready=True --timeout=2m
```

Install ExternalDNS with a `sync` policy, a route and Gateway label filter, a unique TXT owner ID, and an exact Cloudflare zone ID filter. The controller deletes only records it owns when their source routes disappear. On a clean rebuild, its first sync removes records left by the previous cluster. Recursive resolvers can cache that absence until the zone's negative TTL expires, even after the new routes recreate the records.

```bash
helm upgrade --install external-dns \
  external-dns \
  --repo https://kubernetes-sigs.github.io/external-dns \
  --version 1.24.0 \
  --namespace external-dns \
  --values docs/k0s/external-dns-values.yaml \
  --kube-context tailscale-k0s \
  --wait
```

Deploy Echo Server `0.9.2`, then wait for the workload, route, certificate, and Tailscale-backed Gateway address:

```bash
kubectl --context tailscale-k0s apply \
  -f docs/k0s/echo-server.yaml

kubectl --context tailscale-k0s -n echo \
  rollout status deployment/echo-server --timeout=5m
kubectl --context tailscale-k0s -n echo \
  wait gateway/echo --for=condition=Programmed=True --timeout=5m
kubectl --context tailscale-k0s -n echo \
  wait certificate/echo-playground-canhdinh-com-tls \
  --for=condition=Ready=True --timeout=5m
kubectl --context tailscale-k0s -n echo \
  wait httproute/echo \
  --for=jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}'=True \
  --timeout=5m
kubectl --context tailscale-k0s -n envoy-gateway-system \
  wait service \
  -l gateway.envoyproxy.io/owning-gateway-name=echo \
  --for=jsonpath='{.status.conditions[?(@.type=="TailscaleIngressSvcConfigured")].message}'='2/2 proxy backends ready and advertising' \
  --timeout=5m

echo_ip=$(kubectl --context tailscale-k0s -n echo \
  get gateway echo -o jsonpath='{.status.addresses[0].value}')
[[ -n $echo_ip ]]
for attempt in {1..24}; do
  [[ $(dig +short echo.playground.canhdinh.com A) == "$echo_ip" ]] && break
  sleep 5
done
[[ $(dig +short echo.playground.canhdinh.com A) == "$echo_ip" ]]
```

Verify from a policy-authorized tailnet client:

```bash
dig +short echo.playground.canhdinh.com A
tailscale ping gateway-envoy
curl --fail --show-error \
  'https://echo.playground.canhdinh.com/?echo_body=gateway-api'
openssl s_client \
  -connect echo.playground.canhdinh.com:443 \
  -servername echo.playground.canhdinh.com </dev/null 2>/dev/null | \
  openssl x509 -noout -issuer -subject -dates
```

**Expected result:** ExternalDNS creates a DNS-only `A` record containing the Gateway's private `100.x` Tailscale address, cert-manager obtains an ECDSA certificate through Cloudflare DNS-01, the `HTTPRoute` is accepted, and HTTPS returns `"gateway-api"` from Echo Server. Cloudflare never proxies application traffic.

Envoy sees the Tailscale proxy Pod as its TCP peer. Keep `externalTrafficPolicy: Cluster` so either proxy can reach the backend. Treat client-supplied forwarding headers as untrusted. The proxy does not emit PROXY protocol. [Tailscale source-address tracking](https://github.com/tailscale/tailscale/issues/11024)

**If it fails:** Check Gateway and `HTTPRoute` conditions first, then inspect the Envoy Gateway, Tailscale operator, ExternalDNS, and cert-manager logs. Confirm both Cloudflare tokens are limited to the expected zone, the Gateway address is present, the DNS record is not proxied, and tailnet grants permit clients to reach `gateway-envoy` on TCP `443`.

### Deploy monitoring through Gateway API

Install kube-prometheus-stack to collect cluster and node metrics. It runs Prometheus, Alertmanager, Grafana, Prometheus Operator, kube-state-metrics, and node-exporter.

One Gateway owns three HTTPS listeners and one private Tailscale Service address. Its dedicated `GatewayClass` and `EnvoyProxy` give the generated LoadBalancer Service the unique Tailscale hostname `monitoring-gateway`, because one ProxyGroup cannot attach two Services with the same Tailscale hostname. The tailnet policy must auto-approve the exact `svc:monitoring-gateway` identity for `tag:k8s`.

Separate routes send each application hostname to its chart-managed ClusterIP Service. cert-manager issues one certificate per listener. ExternalDNS creates the three DNS-only Cloudflare records from the accepted routes.

The [monitoring Gateway API diagram](architecture/monitoring-gateway-api.svg) separates private HTTPS requests, backend selection, controller ownership, and DNS/certificate automation.

[![Private Kubernetes monitoring through Gateway API](architecture/monitoring-gateway-api.svg)](architecture/monitoring-gateway-api.svg)

This cluster has no StorageClass. The checked-in values therefore use ephemeral storage and bound Prometheus retention to three days or 8 GB. Prometheus and Alertmanager history, silences, and Grafana database changes are lost when their Pods are recreated or moved. Add a tested StorageClass and explicit persistence values before treating this as durable production monitoring.

Grafana loads Prometheus's alert and recording rules as read-only data-source-managed rules. Use **Alerting > Alert rules** to inspect rule health and active instances, and select the provisioned Alertmanager data source to inspect active alerts and silences. Alertmanager uses the chart's default null receiver, so no email, chat, paging, or webhook notification leaves the cluster. Grafana does not duplicate or forward these rules.

The k0s controllers do not run as Kubernetes Pods, and kube-proxy is disabled. The values disable the kube-controller-manager, scheduler, etcd, and kube-proxy scrape targets so the deployment does not create permanently failing targets or alerts for components this topology cannot discover.

Install the pinned chart and wait for its controllers and workloads:

```bash
helm upgrade --install monitoring \
  kube-prometheus-stack \
  --repo https://prometheus-community.github.io/helm-charts \
  --version 94.2.0 \
  --namespace monitoring \
  --create-namespace \
  --values docs/k0s/kube-prometheus-stack-values.yaml \
  --kube-context tailscale-k0s \
  --wait \
  --timeout 10m

kubectl --context tailscale-k0s -n monitoring \
  rollout status deployment/monitoring-kube-prometheus-operator --timeout=5m
kubectl --context tailscale-k0s -n monitoring \
  rollout status deployment/monitoring-grafana --timeout=5m
kubectl --context tailscale-k0s -n monitoring \
  rollout status statefulset/prometheus-monitoring-kube-prometheus-prometheus --timeout=5m
kubectl --context tailscale-k0s -n monitoring \
  rollout status statefulset/alertmanager-monitoring-kube-prometheus-alertmanager --timeout=5m
```

Apply the Gateway and routes, then wait for the data plane, certificates, routes, and Tailscale-backed address:

```bash
kubectl --context tailscale-k0s apply \
  -f docs/k0s/monitoring-gateway.yaml

kubectl --context tailscale-k0s wait gatewayclass/monitoring-tailscale \
  --for=condition=Accepted=True --timeout=2m
kubectl --context tailscale-k0s -n monitoring \
  wait gateway/monitoring --for=condition=Programmed=True --timeout=5m
kubectl --context tailscale-k0s -n monitoring \
  wait certificate --all --for=condition=Ready=True --timeout=5m
kubectl --context tailscale-k0s -n monitoring \
  wait httproute --all \
  --for=jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}'=True \
  --timeout=5m
kubectl --context tailscale-k0s -n envoy-gateway-system \
  wait service \
  -l gateway.envoyproxy.io/owning-gateway-name=monitoring \
  --for=jsonpath='{.status.conditions[?(@.type=="TailscaleIngressSvcConfigured")].message}'='2/2 proxy backends ready and advertising' \
  --timeout=5m

monitoring_ip=$(kubectl --context tailscale-k0s -n monitoring \
  get gateway monitoring -o jsonpath='{.status.addresses[0].value}')
[[ -n $monitoring_ip ]]
for attempt in {1..24}; do
  records=$(for name in prometheus alertmanager grafana; do
    dig +short "$name.playground.canhdinh.com" A
  done | sort -u)
  [[ $records == "$monitoring_ip" ]] && break
  sleep 5
done
[[ $records == "$monitoring_ip" ]]
```

In the Tailscale Services console, confirm both backends for `svc:monitoring-gateway` belong to `lab-ingress` and are approved, even when Kubernetes reports the Service ready. The exact Service approver is in [tailnet-policy.hujson](tailnet-policy.hujson).

Create or reconcile the API-managed Kubernetes command-center dashboard from the checked-in definition. A temporary curl configuration keeps the generated password out of command arguments, shell history, and tracked files:

```bash
(
  set -euo pipefail
  payload=$(mktemp)
  curl_config=$(mktemp)
  trap 'rm -f "$payload" "$curl_config"' EXIT
  chmod 600 "$payload" "$curl_config"

  kubectl --context tailscale-k0s -n monitoring get secret monitoring-grafana -o json |
    jq -er '"user = " + (("admin:" + (.data["admin-password"] | @base64d)) | @json)' >"$curl_config"

  jq '{
    dashboard: .,
    overwrite: true,
    message: "Reconcile Kubernetes cluster command center"
  }' docs/k0s/grafana-kubernetes-dashboard.json >"$payload"

  curl --fail-with-body --silent --show-error \
    --config "$curl_config" \
    --header 'Content-Type: application/json' \
    --data-binary @"$payload" \
    https://grafana.playground.canhdinh.com/api/dashboards/db
)
```

Open `https://grafana.playground.canhdinh.com/d/kubernetes-command-center/kubernetes-cluster-command-center`. The dashboard shows node readiness, Pod health, CPU and memory capacity, restarts, alerts, namespace resource usage, network throughput, API request rate, and unavailable workloads. Use its namespace and node variables to narrow an investigation. The dashboard links to the chart-provisioned drill-down dashboards.

The API-created dashboard is stored in Grafana's local database and is therefore ephemeral in this cluster. Re-run the reconciliation command after a Grafana Pod replacement until persistent storage or file provisioning is configured.

Verify all three private endpoints from a policy-authorized tailnet client:

```bash
dig +short prometheus.playground.canhdinh.com A
dig +short alertmanager.playground.canhdinh.com A
dig +short grafana.playground.canhdinh.com A
tailscale ping monitoring-gateway
curl --fail --show-error \
  https://prometheus.playground.canhdinh.com/-/ready
curl --fail --show-error \
  https://alertmanager.playground.canhdinh.com/-/ready
curl --fail --show-error --head \
  https://grafana.playground.canhdinh.com/login
```

**Expected result:** The Gateway is programmed with a private `100.x` address, every route is accepted, all three certificates are Ready, Prometheus and Alertmanager return readiness responses, and Grafana returns its login page. All three DNS names resolve to the same DNS-only Tailscale Service address. Cloudflare never proxies application traffic.

**If it fails:** Inspect Gateway listener and route parent conditions first. Then check Prometheus Operator, Envoy Gateway, Tailscale operator, cert-manager, and ExternalDNS logs. Confirm the chart Services and endpoints exist, certificates reference the listener Secrets, records are DNS-only, and tailnet grants permit clients to reach `monitoring-gateway` on TCP `443`.

## Verification

Complete every core check before recording a successful cluster deployment:

- [ ] `kubectl get nodes -o wide` shows five `Ready` workers with Tailscale InternalIP values
- [ ] `k0s etcd member-list` shows three controller Tailscale addresses
- [ ] Cilium, CoreDNS, Hubble, node-local load balancing, and konnectivity Pods run
- [ ] The kube-proxy DaemonSet does not exist
- [ ] Focused Cilium connectivity tests pass and cleanup completes
- [ ] `tailscale0` reports MTU `1280` and Cilium reports `DeviceMTU 1230`
- [ ] The selected Sonobuoy profile reports zero e2e failures

Complete only the checks for optional services you installed:

- [ ] Both API paths return `ok` when the ProxyGroup is installed
- [ ] `hubble-ui.playground.canhdinh.com` presents a valid certificate and reaches Hubble UI only from the tailnet
- [ ] The Echo Gateway and route are accepted, its Certificate is ready, and private HTTPS returns the expected body
- [ ] The monitoring Gateway and three routes are accepted, all Certificates are ready, and Prometheus, Alertmanager, and Grafana respond through private HTTPS
- [ ] `ProxyGroup/lab-ingress` has two Ready replicas, and the Hubble UI, Echo, and monitoring Services report `2/2 proxy backends ready and advertising`

For identity-based access, check both API paths and the authenticated identity.

```bash
kubectl --context tailscale-k0s get --raw=/readyz
proxy_url=$(kubectl --context tailscale-k0s get proxygroup lab-k0s -o jsonpath='{.status.url}')
kubectl --context "${proxy_url#https://}" get --raw=/readyz
kubectl --context "${proxy_url#https://}" auth whoami
```

Inspect the installed ProxyGroups and their advertised Services. Each installed application Service should report two ready backends.

```bash
kubectl --context tailscale-k0s get proxygroup
kubectl --context tailscale-k0s -n tailscale get pods -o wide
kubectl --context tailscale-k0s get svc -A -o json | jq -r '
  .items[] | select(.spec.loadBalancerClass == "tailscale") |
  [.metadata.namespace, .metadata.name, (.status.loadBalancer.ingress[0].ip // "pending"),
   ([.status.conditions[]? | select(.type == "TailscaleIngressSvcConfigured") | .message][0] // "pending")] |
  @tsv'
```

### Verify monitoring health

Check scrape health and the loaded rule set through Prometheus:

```bash
curl --fail --silent --show-error \
  https://prometheus.playground.canhdinh.com/api/v1/targets | \
  jq '{active: (.data.activeTargets | length), up: ([.data.activeTargets[] | select(.health == "up")] | length), down: ([.data.activeTargets[] | select(.health != "up")] | length)}'

curl --fail --silent --show-error \
  https://prometheus.playground.canhdinh.com/api/v1/rules | \
  jq '{groups: (.data.groups | length), alertRules: ([.data.groups[].rules[] | select(.type == "alerting")] | length), recordingRules: ([.data.groups[].rules[] | select(.type == "recording")] | length), firing: [.data.groups[].rules[] | select(.type == "alerting" and .state == "firing") | .name]}'
```

**Expected result:** Every active target is up, and Prometheus returns its loaded rule groups. Grafana displays the rules as read-only data-source-managed rules because its Prometheus data source has `manageAlerts: true`.

**If it fails:** Inspect the affected target's ServiceMonitor, endpoints, TLS settings, and authentication. Check Prometheus Operator logs for rejected configuration. Reconcile the Grafana dashboard after any Pod replacement that loses its ephemeral database.

## Recurring operations

### Upgrade an existing cluster

1. Confirm both playground run IDs and the direct `tailscale-k0s` context. Check etcd quorum and node readiness. Use `k0sctl backup --config docs/k0s/k0s.yaml --output "$backup_dir/etcd.tar.gz"` with a private off-cluster backup directory outside the repository. The archive includes cluster keys. Export workload data separately. Prometheus, Alertmanager, and Grafana use ephemeral storage. Verify those backups before restarting nodes or upgrading monitoring.
2. Run the pre-upgrade Sonobuoy profile in Step 10. On one host at a time, run `apt-get update && apt-get install --only-upgrade tailscale` and check `tailscale version --daemon`. If the daemon still reports the old version, run `systemctl restart tailscaled`. Confirm both versions, the original Tailscale IP, SSH access, and a direct peer path before updating the next host.
3. Check the address preview in Step 5. For a controller address change, follow [node address recovery](#reconcile-a-node-address-change) first. Review `k0sctl apply --config docs/k0s/k0s.yaml --dry-run` before applying the target version. Upgrade one Kubernetes minor at a time. Check all three etcd members and five Ready workers.
4. Upgrade Cilium below. For installed add-ons, follow their Helm steps in deployment order. Use the Gateway-enabled cert-manager settings once Gateway API is installed. Before upgrading the existing Envoy Gateway or monitoring release, update its CRDs from the same pinned chart (below). Review server-side apply conflicts before proceeding.
5. Reapply the two EnvoyProxy manifests so existing data planes pick up the Gateway release's Envoy image. Restore monitoring data as needed. Run the [verification checks](#verification), including private HTTPS and Grafana history, before discarding backups.

For an existing release, review its bundle with `kubectl diff --server-side -f -` on the direct context. If Helm owns the changed schema, compare it with the previous chart and confirm the new CRD still serves every stored version. Review `diff --server-side --force-conflicts` before using the same flag on apply. Apply each bundle immediately before upgrading its controller. Fresh installations get these CRDs from Helm.

```bash
set -o pipefail
helm show crds oci://docker.io/envoyproxy/gateway-helm --version v1.10.0 | \
  kubectl --context tailscale-k0s apply --server-side -f -

helm show crds kube-prometheus-stack \
  --repo https://prometheus-community.github.io/helm-charts --version 94.2.0 | \
  kubectl --context tailscale-k0s apply --server-side -f -
```

The monitoring chart crosses two major versions. Chart 93 updates the Prometheus Operator CRDs and RBAC. Chart 94 restarts Alertmanager with its service-account token mount disabled. [Monitoring upgrade notes](https://github.com/prometheus-community/helm-charts/blob/kube-prometheus-stack-94.2.0/charts/kube-prometheus-stack/UPGRADE.md)

### Upgrade Cilium within the 1.20 release

Render and inspect the target chart with the complete checked-in values before changing the cluster:

```bash
helm template cilium cilium \
  --repo https://helm.cilium.io \
  --version 1.20.5 \
  --namespace kube-system \
  --values docs/k0s/cilium-values.yaml >/dev/null

helm upgrade cilium cilium \
  --repo https://helm.cilium.io \
  --version 1.20.5 \
  --namespace kube-system \
  --kube-context tailscale-k0s \
  --values docs/k0s/cilium-values.yaml \
  --dry-run=server
```

Apply the reviewed release and wait for the rollout:

```bash
helm upgrade cilium cilium \
  --repo https://helm.cilium.io \
  --version 1.20.5 \
  --namespace kube-system \
  --kube-context tailscale-k0s \
  --values docs/k0s/cilium-values.yaml \
  --rollback-on-failure \
  --timeout 20m

cilium status --context tailscale-k0s --wait
```

Keep `upgradeCompatibility: "1.20"` set to the cluster's initial Cilium release series. Run the focused connectivity tests from Step 9 after every upgrade. That procedure runs traffic checks without Hubble flow validation and removes generated resources even when the test fails or is interrupted.

### Reconcile a node address change

Preview address changes before writing anything:

```bash
uv run scripts/update_k0s_tailscale_ips.py --dry-run
```

If any controller address changes, stop. Back up etcd and follow the k0s
controller replacement procedure because controller addresses are part of etcd
membership and API certificates. For worker-only changes, write and apply the
reviewed configuration:

```bash
uv run scripts/update_k0s_tailscale_ips.py
git diff -- docs/k0s/k0s.yaml
k0sctl apply --config docs/k0s/k0s.yaml --dry-run
k0sctl apply --config docs/k0s/k0s.yaml
```

### Diagnose degraded connectivity

Repeat the direct-path probes in Step 4. Run `tailscale netcheck` on the affected hosts. Investigate UDP reachability, NAT mappings and playground placement if a pair stays on DERP.

### Inspect Hubble UI certificate renewal

Check the certificate condition and renewal schedule without reading the private key:

```bash
kubectl --context tailscale-k0s -n kube-system \
  get certificate hubble-ui
kubectl --context tailscale-k0s -n kube-system \
  get certificate hubble-ui -o jsonpath='{range .status.conditions[*]}\
{.type}{"="}{.status}{": "}{.message}{"\n"}{end}\
{"notAfter="}{.status.notAfter}{"\n"}\
{"renewalTime="}{.status.renewalTime}{"\n"}'
kubectl --context tailscale-k0s -n kube-system \
  get orders.acme.cert-manager.io,challenges.acme.cert-manager.io
```

`Ready=True` is the steady state. No active `Order` or `Challenge` is required between issuance and renewal. During renewal, cert-manager creates a temporary `_acme-challenge.hubble-ui.playground.canhdinh.com` TXT record, validates it through public DNS, replaces `hubble-ui-tls`, and removes the TXT record. ingress-nginx watches the Secret and reloads the keypair without changing the Tailscale Service address.

Compare the live Issuer email to the encrypted source without printing either value:

```bash
(
  set -euo pipefail
  expected_file=$(mktemp)
  live_file=$(mktemp)
  trap 'rm -f "$expected_file" "$live_file"' EXIT
  umask 077
  sops decrypt --extract '["acme"]["email"]' \
    secrets/lab.sops.yaml >"$expected_file"
  kubectl --context tailscale-k0s -n kube-system \
    get issuer letsencrypt-cloudflare \
    -o jsonpath='{.spec.acme.email}' >"$live_file"
  cmp --silent "$expected_file" "$live_file"
)
```

An exit status of zero confirms that `acme.email` in `secrets/lab.sops.yaml` remains the source of truth.

## Troubleshooting

Use observed symptoms to select the narrowest corrective action:

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Only the first controller starts | k0s selected a playground address | Set `api.onlyBindToAddress: true`, inspect the dry run, and reconcile |
| Workers remain `NotReady` after Cilium installation | Cilium cannot reach the API or attach devices | Check Cilium status, logs, `k8sServiceHost`, and `devices` |
| Large requests stall | MTU exceeds the encapsulated path | Restore MTU `1230` and measure every node pair |
| `ProxyGroupReady` remains false | Tailscale Service approval is missing | Add the exact auto-approver or approve only the two backends |
| Tailscale paths use DERP | Direct UDP connectivity is unavailable | Check `tailscale netcheck`, firewall rules, and NAT behavior |
| Cluster routes use another VPN | Accepted subnet routes overlap cluster CIDR ranges | Remove the route or choose unused Pod and Service ranges |
| Canonical hostnames resolve to stale addresses or fresh devices receive `-1` suffixes | Destroyed playground devices remain registered in the tailnet | Remove only the confirmed offline records, restore the fresh devices' canonical names, and wait for MagicDNS convergence |
| `tailscale ping` prints `pong` but exits nonzero | No direct peer path was established | Inspect `tailscale netcheck`, UDP reachability, NAT mappings, and playground placement without overriding default ports; do not bootstrap until `--until-direct=true` succeeds |
| Sonobuoy reports failures | Cluster behavior or the test environment failed | Preserve the archive and inspect each failed test |
| `Certificate/hubble-ui` remains `Ready=False` | Cloudflare token permissions, ACME account, or DNS propagation failed | Inspect the related `Order` and `Challenge`; confirm `Zone - DNS - Edit` and `Zone - Zone - Read` for `canhdinh.com` without printing the token |
| HTTPS presents the ingress default certificate | `hubble-ui-tls` is missing, invalid, or not loaded by ingress-nginx | Check the Certificate condition, Secret type, Ingress TLS reference, and ingress-nginx events and logs |
| Hubble hostname resolves but TCP 443 fails | The DNS record points to a stale Tailscale Service IP or tailnet policy denies access | Compare the DNS-only `A` record with the Service external IP and verify the TCP 443 grant |
| HTTPS returns `503 Service Temporarily Unavailable` | The Ingress cannot reach Cilium's `hubble-ui` Service endpoints | Check the Ingress backend, `hubble-ui` endpoints, Hubble UI Pod readiness, and ingress-nginx logs |
| ingress-nginx reports a Tailscale proxy Pod IP as the client | The Layer 3 Tailscale LoadBalancer proxy is the TCP peer seen by ingress-nginx | This is expected; retain tailnet grants as the access boundary and do not trust client-supplied forwarding headers |
| Echo Gateway remains unprogrammed | Envoy could not provision its data plane or the Tailscale LoadBalancer | Inspect Gateway conditions, Envoy Gateway Pods, the generated Service, and Tailscale operator logs |
| Echo `HTTPRoute` is not accepted | Its hostname, parent reference, listener, or namespace policy does not match | Inspect `status.parents` and keep the route in the `echo` namespace unless the Gateway policy is intentionally broadened |
| Echo DNS resolves to a stale address | ExternalDNS is unhealthy or cannot update the Cloudflare zone | Compare the Gateway address with the DNS-only `A` record; inspect ExternalDNS logs, token scope, zone filter, and TXT ownership record |
| A rebuilt application works with `curl --resolve` but its hostname returns no address | A recursive resolver cached the record's temporary absence during ExternalDNS reconciliation | Query the authoritative nameservers and another recursive resolver, then wait for the negative TTL to expire or reconnect the affected DNS client |
| Echo Certificate remains `Ready=False` | The ClusterIssuer, cert-manager namespace token, or DNS-01 propagation failed | Inspect the ClusterIssuer, Certificate, Order, and Challenge without printing the token |
| Echo reports a Tailscale proxy Pod IP as the client | The selected ingress ProxyGroup replica is the TCP peer seen by Envoy | This is expected; do not trust client-supplied forwarding headers or enable PROXY protocol without a trusted sender |
| `_acme-challenge` TXT remains after issuance | Challenge cleanup failed or another ACME flow owns the record | Inspect active Challenges before deleting anything; let cert-manager reconcile first |

## Rollback and safe teardown

Do not attempt an in-place rollback after partial bootstrap without checking etcd state. `k0sctl apply` can reconcile a partial installation when controller identities remain valid.

To roll back only Hubble UI HTTPS while preserving Cilium and the cluster, remove resources in dependency order:

```bash
kubectl --context tailscale-k0s -n ingress-nginx \
  delete service hubble-ui-tailscale
kubectl --context tailscale-k0s -n kube-system \
  delete ingress/hubble-ui certificate/hubble-ui \
  issuer/letsencrypt-cloudflare
kubectl --context tailscale-k0s -n kube-system \
  delete secret cloudflare-api-token
helm --kube-context tailscale-k0s -n ingress-nginx \
  uninstall ingress-nginx
```

Delete the DNS-only `hubble-ui.playground.canhdinh.com` `A` record after the Tailscale Service is gone. Do not delete `_acme-challenge` TXT records manually until active cert-manager Challenges have been inspected. Preserve cert-manager while Echo or any other certificate consumer remains. If no `Certificate`, `Issuer`, or `ClusterIssuer` resources remain and permanent removal is intended, uninstall cert-manager separately. Helm intentionally retains cert-manager custom resource definitions to prevent accidental data loss; remove them only after confirming no certificate resources remain anywhere in the cluster.

To remove Echo Server while preserving shared Gateway API, DNS, and certificate controllers, delete the route and Gateway first. Wait for ExternalDNS to remove its owned Cloudflare records before removing the namespace:

```bash
kubectl --context tailscale-k0s -n echo \
  delete httproute/echo gateway/echo

timeout 130 bash -c '
  until [[ -z $(dig +short echo.playground.canhdinh.com A) ]] &&
        [[ -z $(dig +short a-echo.playground.canhdinh.com TXT) ]]; do
    sleep 5
  done
'

kubectl --context tailscale-k0s delete namespace echo
```

The Tailscale operator removes the Envoy Tailscale Service advertisement after the Gateway disappears; `ProxyGroup/lab-ingress` remains for Hubble UI and other consumers. If the DNS record remains after two ExternalDNS reconciliation intervals, inspect the controller logs and remove only `echo.playground.canhdinh.com` plus its ExternalDNS ownership TXT record after confirming their owner ID is `lab-k0s-gateway`. Do not uninstall shared controllers merely to remove Echo Server.

To remove monitoring while preserving the shared Gateway API, DNS, and certificate controllers, remove its routes and Gateway first. Wait for ExternalDNS to remove the three owned Cloudflare records, then remove monitoring's dedicated GatewayClass and EnvoyProxy before uninstalling the chart:

```bash
kubectl --context tailscale-k0s -n monitoring delete \
  httproute/prometheus httproute/alertmanager httproute/grafana \
  gateway/monitoring

timeout 130 bash -c '
  until
    [[ -z $(dig +short prometheus.playground.canhdinh.com A) ]] &&
    [[ -z $(dig +short alertmanager.playground.canhdinh.com A) ]] &&
    [[ -z $(dig +short grafana.playground.canhdinh.com A) ]] &&
    [[ -z $(dig +short a-prometheus.playground.canhdinh.com TXT) ]] &&
    [[ -z $(dig +short a-alertmanager.playground.canhdinh.com TXT) ]] &&
    [[ -z $(dig +short a-grafana.playground.canhdinh.com TXT) ]]; do
    sleep 5
  done
'

kubectl --context tailscale-k0s delete \
  gatewayclass monitoring-tailscale
kubectl --context tailscale-k0s -n envoy-gateway-system delete \
  envoyproxy.gateway.envoyproxy.io monitoring-proxy
helm --kube-context tailscale-k0s -n monitoring uninstall monitoring
kubectl --context tailscale-k0s delete namespace monitoring
```

The monitoring chart installs Prometheus Operator CRDs that Helm retains during uninstall. Remove those cluster-scoped CRDs only after confirming no other Prometheus Operator release or custom resource uses them.

Remove the shared components only when no other Gateways, routes, certificates, or managed DNS records depend on them:

```bash
kubectl --context tailscale-k0s delete \
  -f docs/k0s/envoy-gateway-tailscale.yaml
helm --kube-context tailscale-k0s -n external-dns \
  uninstall external-dns --ignore-not-found
kubectl --context tailscale-k0s delete namespace external-dns \
  --ignore-not-found
kubectl --context tailscale-k0s delete \
  clusterissuer letsencrypt-cloudflare
kubectl --context tailscale-k0s -n cert-manager \
  delete secret cloudflare-api-token
helm --kube-context tailscale-k0s -n envoy-gateway-system \
  uninstall envoy-gateway --ignore-not-found
kubectl --context tailscale-k0s delete namespace envoy-gateway-system \
  --ignore-not-found
helm --kube-context tailscale-k0s -n ingress-nginx \
  uninstall ingress-nginx --ignore-not-found
kubectl --context tailscale-k0s delete namespace ingress-nginx \
  --ignore-not-found
helm --kube-context tailscale-k0s -n cert-manager \
  uninstall cert-manager --ignore-not-found
kubectl --context tailscale-k0s delete namespace cert-manager \
  --ignore-not-found
```

The Envoy Gateway and cert-manager Helm releases retain custom resource definitions (CRDs). Remove retained CRDs only after confirming no resources or other installations depend on them.

Before destroying playgrounds, export workload data and an etcd backup. Then complete these actions:

1. Remove Kubernetes workloads and the ProxyGroup while the cluster can reconcile deletion.
2. Remove operator-created Tailscale devices and Services.
3. Destroy the two confirmed playground runs through iximiuz Labs.
4. Remove only the now-offline host identities whose addresses match the recorded cluster configuration.
5. Revoke every remaining enrollment key and API token.
6. Remove obsolete direct kubeconfig credentials from administrator machines.

After deleting the application resources above, remove API access while the cluster and operator can still reconcile deletions:

```bash
kubectl --context tailscale-k0s delete proxygroup \
  lab-ingress lab-k0s
kubectl --context tailscale-k0s delete clusterrolebinding \
  tailscale-lab-k0s-admin
kubectl --context tailscale-k0s -n tailscale \
  wait --for=delete pod \
  -l tailscale.com/parent-resource=lab-ingress --timeout=5m
kubectl --context tailscale-k0s -n tailscale \
  wait --for=delete pod \
  -l tailscale.com/parent-resource=lab-k0s --timeout=5m
kubectl --context tailscale-k0s delete proxyclass lab-k0s-api

helm --kube-context tailscale-k0s -n tailscale \
  uninstall tailscale-operator
kubectl --context tailscale-k0s delete namespace tailscale
```

Confirm `tailscale status` no longer lists the proxy devices or Service
addresses. Then destroy the two confirmed iximiuz Labs run IDs. After both runs
report `DESTROYED` or `TERMINATED`, select the eight offline Tailscale host
identities by canonical hostname, absence of tags, and the addresses currently
recorded in `k0s.yaml`, plus the single offline operator identity. The block
refuses to delete online, mismatched, or additional devices:

```bash
(
  set -euo pipefail
  auth_header=$(mktemp)
  response=$(mktemp)
  selected=$(mktemp)
  trap 'rm -f "$auth_header" "$response" "$selected"' EXIT
  sops decrypt --extract '["tailscale"]["access_token"]' secrets/lab.sops.yaml |
    jq -Rer '"Authorization: Bearer " + .' >"$auth_header"
  api=https://api.tailscale.com/api/v2

  labctl playground destroy kubernetes_01_run_id
  labctl playground destroy kubernetes_02_run_id
  for attempt in {1..24}; do
    sessions=$(labctl playground list --all --output json)
    jq -e --arg first kubernetes_01_run_id \
      --arg second kubernetes_02_run_id \
      '[.[] | select(.id == $first or .id == $second) |
        {id, state: .status.stateEvents[-1].state}] |
       length == 2 and
       all(.state == "DESTROYED" or .state == "TERMINATED")' \
      <<<"$sessions" >/dev/null && break
    sleep 5
  done
  jq -e --arg first kubernetes_01_run_id \
    --arg second kubernetes_02_run_id \
    '[.[] | select(.id == $first or .id == $second) |
      {id, state: .status.stateEvents[-1].state}] |
     length == 2 and
     all(.state == "DESTROYED" or .state == "TERMINATED")' \
    <<<"$sessions" >/dev/null

  curl --fail-with-body --silent --show-error \
    --header "@$auth_header" \
    "$api/tailnet/-/devices" >"$response"
  expected_addresses=$(uv run --locked python -c '
import json
from pathlib import Path
from ruamel.yaml import YAML
hosts = YAML(typ="safe").load(
    Path("docs/k0s/k0s.yaml").read_text()
)["spec"]["hosts"]
print(json.dumps(sorted(host["privateAddress"] for host in hosts)))
')
  jq -e --argjson expected "$expected_addresses" '
    [.devices[] | select(
      (.hostname | test("^(control-plane-0[1-3]|node-0[1-5])$")) and
      ((.tags // []) == []) and
      (.connectedToControl == false)
    ) | {id, hostname, addresses, tags}] as $hosts |
    [.devices[] | select(
      (.hostname == "tailscale-operator") and
      (.tags == ["tag:k8s-operator"]) and
      (.connectedToControl == false)
    ) | {id, hostname, addresses, tags}] as $operators |
    if ($hosts | length) == 8 and
       ([$hosts[].addresses[0]] | sort) == $expected and
       ($operators | length) == 1
    then $hosts + $operators
    else error("expected eight matching offline hosts and one offline operator") end
  ' <"$response" >"$selected"
  jq . "$selected"
  printf 'Delete these nine offline Tailscale devices? [y/N] '
  read -r confirm
  [[ $confirm == y ]]

  while IFS= read -r device_id; do
    curl --fail-with-body --silent --show-error \
      --request DELETE \
      --header "@$auth_header" \
      "$api/device/$device_id" >/dev/null
  done < <(jq -r '.[].id' "$selected")

  labctl playground remove --force kubernetes_01_playground_name
  labctl playground remove --force kubernetes_02_playground_name
)
```

Do not delete the control host or unrelated tailnet devices.

Verify that the custom playground catalog contains neither Kubernetes playground and that the application DNS records no longer exist before starting a clean rebuild.

Destroying a playground removes its local k0s state. Restore from the etcd backup only into a compatible, isolated recovery cluster.

## Latest maintenance

On **2026-11-28**, both existing playgrounds were upgraded in place to the [current versions](#current-versions). The direct recovery context and the identity-based API proxy were verified after the rollout.

| Check | Observed result |
| --- | --- |
| Cluster | Three active k0s controllers, three etcd members, five Ready workers on Kubernetes 1.37.2, and 47 healthy Pods. |
| Node network | Tailscale client and daemon 1.104.7 on all eight original node addresses. All 16 cross-playground host pairs and 18 repeated worker probes reached their peers directly. |
| Pod network | All 70 focused Cilium connectivity actions passed. Test resources were cleaned up. |
| Private access | Both API paths and all five private HTTPS endpoints passed. Hubble, Echo, and monitoring each advertised two ready proxy backends. |
| Monitoring | Prometheus, Alertmanager, and Grafana data restored from pre-drain checkpoints. All 32 scrape targets were healthy, the historical query returned 32 series, and the Grafana dashboard contained 17 panels. |

Sonobuoy was stopped at the operator's request before upgrading k0s. This release has no conformance result. After verification, both playground runs returned to their original stopped state with disks preserved.

## Supporting references

- [iximiuz Labs playgrounds](https://labs.iximiuz.com/docs/playgrounds)
- [k0sctl configuration](https://github.com/k0sproject/k0sctl#configuration-file)
- [k0s networking](https://docs.k0sproject.io/stable/networking/)
- [k0s node-local load balancing](https://docs.k0sproject.io/stable/nllb/)
- [Cilium 1.20 Helm reference](https://docs.cilium.io/en/v1.20/helm-reference/)
- [Cilium 1.20 kube-proxy replacement](https://docs.cilium.io/en/v1.20/network/kubernetes/kubeproxy-free/)
- [Cilium 1.20 routing](https://docs.cilium.io/en/v1.20/network/concepts/routing/)
- [Cilium 1.20 cluster-pool IP address management](https://docs.cilium.io/en/v1.20/network/concepts/ipam/cluster-pool/)
- [Tailscale auth keys](https://tailscale.com/docs/features/access-control/auth-keys)
- [Tailscale grants](https://tailscale.com/docs/features/access-control/grants)
- [Tailscale SSH](https://tailscale.com/docs/features/tailscale-ssh)
- [Tailscale connection types](https://tailscale.com/docs/reference/connection-types)
- [Install the Tailscale Kubernetes Operator](https://tailscale.com/docs/kubernetes-operator/install-operator)
- [Kubernetes API access over Tailscale](https://tailscale.com/docs/kubernetes-operator/api-server-access/setup-api-over-tailscale)
- [Tailscale and Cilium compatibility](https://tailscale.com/docs/kubernetes-operator/reference/compatibility)
- [Tailscale Layer 3 workload exposure](https://tailscale.com/docs/kubernetes-operator/ingress/expose-workload-to-tailnet-l3)
- [Tailscale custom domains with Gateway API](https://tailscale.com/docs/solutions/kubernetes-operator-byod-gateway-api)
- [Envoy Gateway Helm installation](https://gateway.envoyproxy.io/docs/install/install-helm/)
- [ExternalDNS Gateway sources](https://kubernetes-sigs.github.io/external-dns/latest/docs/sources/gateway/)
- [ExternalDNS Cloudflare provider](https://kubernetes-sigs.github.io/external-dns/latest/docs/tutorials/cloudflare/)
- [cert-manager installation with Helm](https://cert-manager.io/docs/installation/helm/)
- [cert-manager Cloudflare DNS-01](https://cert-manager.io/docs/configuration/acme/dns01/cloudflare/)
- [cert-manager Gateway certificates](https://cert-manager.io/docs/usage/gateway/)
- [ingress-nginx installation](https://kubernetes.github.io/ingress-nginx/deploy/)
- [kube-prometheus-stack chart](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
