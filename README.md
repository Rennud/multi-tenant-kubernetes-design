# Multi-Tenant Kubernetes Service — Design

# Section 1 — Tenancy model and isolation

## 1.1 What the service is

Each customer gets their own Kubernetes cluster. They use it through a
kubeconfig and `kubectl`; they never touch the underlying machines, etcd, or
the OS. We own everything below the Kubernetes API surface.

The interesting design question is *where do the control planes physically
live?* The obvious answer is dedicated VMs per tenant. I picked the more
interesting one: hosted control planes in a shared hub.

---

## 1.2 The design

Per OpenStack site, one **management hub cluster**. Tenant control planes run
as pods in the hub, one namespace per tenant, with per-tenant etcd. Workers
run as dedicated VMs in the tenant's own OpenStack project.

| Layer | Boundary |
|---|---|
| Tenant API | Per-tenant subdomain. Resolves to a hub-side floating IP / LB that **passes TCP through to the tenant's apiserver** — the LB does not terminate TLS. |
| Control plane | Pods in hub, namespace `tenant-<id>`, per-tenant etcd. |
| Workers | Dedicated VMs in tenant's OpenStack project. |
| Tenant network | Per-tenant Neutron network + router. |
| Hub → worker reach | Konnectivity reverse tunnel (agent on workers dials hub). |

CAPI runs in the hub. Kamaji (or equivalent) manages the hosted control
planes; CAPO + CABPT provision the worker VMs as Talos nodes. Per-tenant
OpenStack credentials are scoped to the tenant's project only.

---

## 1.3 Baseline shipped to every cluster

Principle: ship what the cluster needs to work; leave opinionated choices
(ingress, service mesh, observability) to the customer.

- **Cilium CNI** (kube-proxy replacement).
- **OpenStack CCM** 
- **Cinder CSI** 
- **metrics-server** 
- **cert-manager**
- **Pod Security Admission** at `restricted` baseline. Built-in, zero ops cost,
  blocks the things that matter (privileged, hostPath, host network). PSA is a
  guardrail *for the tenant against themselves*, not a cross-tenant boundary —
  the real isolation is that the tenant's workers are their own VMs in their
  own OpenStack project (see 1.4). If a richer, enforced policy story is needed
  later, Kyverno is a roadmap item.

**Customer credentials:** kubeconfig only (OIDC, short-lived JWTs via
`kubelogin`). No talosconfig, no OpenStack credentials, no hub access.

**Network policy guardrails (platform-owned):** a tenant reaches only its own CP (apiserver via its endpoint + outbound Konnectivity tunnel) — never the hub's management plane (CAPI/Kamaji) or another tenant. Enforced both in-cluster (egress) and in the hub (namespace isolation). Only CCM/CSI reach OpenStack APIs, scoped to the tenant's project.

**Sensible customer defaults:** within-namespace allow, cross-namespace deny.
Customer can tighten or relax.

---

## 1.4 Why hosted control planes, not cluster-per-tenant

Cluster-per-tenant (dedicated VMs, CACPPT) is the obvious choice. I picked
against it.

**Wins:**
- Cheaper. Most tenant control planes are idle; pods sharing a hub beat N × 3
  control plane VMs.
- Operationally simpler for a small team. One well-instrumented hub per site
  beats N independent control planes growing linearly.
- Faster provisioning.
- Declarative tenant control plane (`TenantControlPlane` CRD).
- Workers, storage, and network are still per-tenant. Only the control plane
  *runtime* is shared.

**Losses:**
- Hub is a large blast radius. Hub down = all tenants on that site lose
  control plane access (workloads keep running, no new deployments).
- Logical isolation, not physical. Per-tenant etcd + NetworkPolicy +
  OpenStack project boundary is strong, but not VMs.
- Konnectivity reverse tunnel adds networking complexity. The team needs to
  be comfortable with it.

**Why I'm OK with the trade-offs:** the blast radius is real but mitigable
(HA hub, etcd backup + restore drill, hub upgrade discipline). The logical
isolation is strong enough for almost all regulated customers; the ones who
truly need physical isolation probably need a different product (dedicated
cloud, self-managed). The networking complexity is a one-time team
investment.

No premium "dedicated CP" tier. Maintaining two architectures is real tax on
a small team. If demand for stricter isolation grows, dedicated-CP becomes a
roadmap item — not a launch decision.

---

## 1.5 Failure semantics

The governing principle for a hub outage: **steady state is preserved, change
is frozen.** The control plane is the only thing that makes decisions, so
anything already running keeps running (kubelet holds pod state locally,
Cilium keeps forwarding), but anything that requires a control-plane decision
does not happen — and that explicitly includes *rescheduling*.

| Failure | Effect |
|---|---|
| Tenant kube-apiserver pod restart | Brief blip, auto-recovers. |
| Tenant etcd issue | One tenant; restore from per-tenant backup. |
| Hub node down | Pods reschedule, normal K8s behaviour. |
| Hub control plane down | All tenants on that site lose control plane. Running workloads keep running, but **change is frozen**: no new deployments, no scaling, no endpoint updates, and crucially **no rescheduling** — if a worker node dies during the outage, its pods are *not* replaced until the hub returns, because the scheduler and controller-manager that would react are themselves down. **Top operational scenario to drill.** |
| OpenStack site failure | Tenants on that site fully down. |

---

# Section 2 — Provisioning and self-service

## 2.1 Customer choices

Five fields:

- Cluster name
- Region
- Worker flavor
- Number of workers
- Optional autoscaling min/max

No Kubernetes version, no CNI, no OS choices. The platform makes those.

---

## 2.2 Flow

1. Customer signs in to portal via OIDC.
2. Fills the form, clicks Create.
3. Backend validates: authorization, quota fit, name uniqueness, capacity.
4. Backend commits the desired state to Git: a Kamaji `TenantControlPlane`
   plus CAPI / CAPO / Talos resources for workers, under
   `tenants/<tenant-id>/clusters/<cluster-name>.yaml` (or similar layout).
   Per-tenant OpenStack credentials are **referenced**, not stored in Git —
   they exist as a Secret created out-of-band in the tenant namespace. Any
   secret material that must live in Git is SOPS-encrypted, with the
   decryption key held in a KMS (Barbican on OpenStack; Azure KV is the
   equivalent I've operated).
5. ArgoCD (or Flux) running in the regional hub watches the repo, applies the
   change to the hub. Hub controllers (CAPI, Kamaji, CAPO) reconcile:
   control plane pods come up; Talos workers boot; ClusterResourceSets ship
   the baseline.
6. Portal received event from hub when provisioning is done, surfaces `provisioning` → `ready`.
7. Customer fetches kubeconfig from the portal.

**Why GitOps for customer provisioning, not just platform config:** single
audit trail (Git) for all changes, easy rollback, and disaster recovery is
"point ArgoCD at the repo on a fresh hub and everything re-applies." Worth
the cost of backend Git plumbing.

---

## 2.3 Portal stack

- React frontend
- Go backend (REST API)
- PostgreSQL

Two systems of record: portal DB owns *who and what* (tenants, users,
quotas, billing). Hub etcd owns *how* (CAPI / Kamaji resources). Portal
translates intent into desired state; controllers reconcile. The portal never
treats its DB as the truth of cluster *state* — it reads live status back from
the hub and reconciles against its own intent, so drift between the two is
detected rather than assumed away.

---

## 2.4 Authentication

OIDC. Portal and tenant cluster API trust the same issuer; `kubectl` uses
`kubelogin`.

**Open question for the team:** federate against the customer's own IdP, run
one ourselves, or hybrid?

---

## 2.5 Kubeconfig

OIDC means the kubeconfig has no static credentials. Download from portal
is safe; auth happens at `kubectl` runtime via the `kubelogin` exec plugin,
which runs the OIDC flow and injects a short-lived ID token as a Bearer
credential.

---

## 2.6 Shared responsibility

**Customer manages workloads. Platform manages everything else.**

| Layer | Owner |
|---|---|
| Hardware, OpenStack, Talos OS, hub cluster, tenant control plane, etcd, worker VMs, CNI/CSI/CCM/cert-manager, platform policies, audit logs | Platform |
| Workloads, namespaces, in-cluster RBAC, app config, secrets, PVC contents | Customer |

Workers are single-site per cluster. Multi-site customers run multiple
clusters.

---

# Section 3 — Lifecycle

## 3.1 Node upgrades (Talos workers)

**Single mode: replace-node via CAPI `MachineDeployment` rolling update**
(`maxSurge: 1`, `maxUnavailable: 0`, cordon and drain). For every upgrade,
minor or major.

Why one mode, not two:

- **Predictable failure handling.** If a new node won't come up, the rolling
  update halts and the old node stays. No half-upgraded nodes in weird
  intermediate states.
- **Matches Talos's immutable philosophy.** Lean into the cattle model.
- **Operationally simpler.** Same playbook every time. Maintaining two
  upgrade paths is real tax on a small team.
- **The cost penalty (extra VMs during surge) is bounded.** In-place
  upgrades become a roadmap item when we have data showing the cost
  matters, not at launch.

**PodDisruptionBudgets.** A tenant PDB can legitimately block a drain — and
with `maxUnavailable: 0` a too-strict PDB stalls the rolling replace
indefinitely. The PDB encodes the tenant's stated availability intent, and
the upgrade is platform-driven, so the two are in genuine tension. The
platform does **not** silently force-delete tenant pods. Handling, in two
layers: (1) a guardrail policy caps what PDBs a tenant can author so they
can't make a node permanently un-drainable (a clean future Kyverno use case);
(2) for whatever still blocks, the drain has a timeout, after which we alert
and escalate to the tenant rather than override. Surface and escalate, don't
override.

All upgrades validated on a canary tenant cluster before fleet rollout.
Fleet rollout is staged: canary → small batch → larger batch → rest.

At scale, this only works if automation, monitoring, and alerting are
mature — with hundreds of clusters in the blast radius, a bad upgrade you
don't catch fast is a serious incident. That operational discipline is a
prerequisite, not a nice-to-have.

---

## 3.2 Control plane upgrades

Tenant control planes are Kamaji-managed pods in the hub. Upgrade is
declarative: bump the Kubernetes version on the `TenantControlPlane` CRD,
Kamaji rolls the control plane pods (apiserver, controller-manager,
scheduler) with standard pod rollout strategies.

**Ordering is not free — version skew forces it.** kubelet on the workers may
trail the apiserver but must never lead it, so the control plane is upgraded
first, then the workers, one minor version at a time, never skipping a minor.
This is why CP and worker upgrades are sequenced, not independent.

Hub Kubernetes upgrades are a separate, more careful operation — the hub is
the most critical thing on each site. Treated like a regional event: HA
roll, etcd backup taken first, restore tested before and after.

---

# Section 4 — Networking and service exposure

## 4.1 Cluster networking (shared baseline)

Already covered in Section 1: **Cilium CNI** with kube-proxy replacement and
eBPF dataplane. Two-layer network policy: platform-owned guardrails
(non-editable) + sensible customer defaults (allow within-namespace, deny
cross-namespace).

## 4.2 DNS

**Platform manages the cluster API endpoint only.**

- Default: `api.<tenant>.k8s.platform.example`. Resolves to a hub-side
  floating IP / LB that passes traffic through to the tenant's API
  Service in the hub.
- Customers can bring their own domain

**Customer-facing workload DNS is the customer's job.** Their ingress, their
LoadBalancer Services, their floating IPs, their DNS. Platform never sits in
the customer's application data path — only the Kubernetes control plane API
runs through us.

## 4.3 Certificates

Platform issues and rotates the cluster API endpoint cert (via cert-manager
+ Let's Encrypt) so the customer's `kubectl` just works. **TLS for the kube
API terminates at the tenant's apiserver, not at the hub LB** — the LB is L4
passthrough. Internal platform certs (Kamaji, Talos, etcd) are managed by
their respective components and never visible to the customer.

Everything inside the customer's cluster is theirs — they have cert-manager
shipped, they install their own ClusterIssuers as needed.


## 4.4 Hub external reachability

**Only the tenant Kubernetes API endpoints are reachable from outside** — one
DNS name per tenant, resolving to a hub-side floating IP / LB. The LB does
**L4 / SNI passthrough**: no TLS termination, no auth. TLS terminates at the
tenant's apiserver, which validates the OIDC token, then RBAC applies.

Two modes:
- **Public** — endpoint reachable from anywhere; auth is the gate.
- **Public + whitelist** — same, plus a source-CIDR allow-list enforced at OpenStack security group, 
restricting the endpoint to the customer's networks.

Everything else stays private to the OpenStack network: the hub admin plane
(CAPI, Kamaji, controllers), OpenStack APIs, etcd, Talos APIs, and all
customer workload data paths.

---

# Section 5 — Security and trust boundaries

Many boundaries are already covered in earlier sections (OpenStack project
per tenant, per-tenant etcd, hub NetworkPolicy, tenant ↔ admin plane,
network policy layers, PSA, customer credentials). This section focuses on
what isn't covered there.

## 5.1 Cross-tenant automation — the spicy one

Platform automation (CAPI, Kamaji, CAPO controllers) has admin reach into
every tenant cluster it manages — that reach is intrinsic to the job, so
RBAC scoping on the controllers contains little by itself: their legitimate
scope already approaches full reach. This is the highest-value trust boundary
in the design, and the honest answer is that **no single mechanism contains
it — containment is defense-in-depth across four layers**, mapped to two
distinct threats (a *compromised* controller vs. a *buggy* one):

1. **Credential scoping at the OpenStack project level.** Per-tenant
   OpenStack application credentials mean a compromised worker-provisioner
   for tenant A holds a credential that can only authenticate against tenant
   A's project — the cloud bounds the blast radius, not k8s RBAC. (Contains
   compromise.)
2. **Sharding.** One hub per site already shards the fleet at the site
   boundary; within a site, hubs can be split into cells of N tenants so one
   hub is never the whole fleet. Tenants are assigned to a shard by a thin
   placement layer that only knows shard capacity — it holds no tenant
   credentials and has no path into any cluster, so it is fleet-wide in
   *awareness* but near-zero in *blast radius*. (Contains compromise.)
3. **Blast-radius-aware rollout.** Every automated change is staged one one cluster → small batch → larger batch → fleet, so a bad reconcile hits one
   tenant and halts before reaching the fleet. (Contains bugs.)

## 5.2 Audit logs

Tenant cluster audit logs collected centrally to a platform-owned store.
Default: platform-only access. Per-tenant access can be exposed on request
(compliance, incident response).

---

# Section 6 — Trade-offs

## 6.1 The choices I made and what they cost

**Hosted control planes (Kamaji) as the only architecture.**
Costs: larger blast radius if a hub fails, logical not physical control
plane isolation, and Konnectivity adds real networking complexity to operate.

**Replace-node as the only upgrade mode.**
Costs: more expensive per upgrade (extra VMs during the rolling surge) and
slower than in-place.

**No premium "dedicated CP" tier.**
Costs: customers with strict physical-isolation requirements aren't a fit
for this product.

**More setup for customers; some will want a more opinionated product.**
Costs: Customer brings their own DNS, ingress, secrets, and optionally their own
domain.

**Pod Security Admission, not Kyverno.**
Costs: less expressive, and PSA is advisory once the tenant controls their
own namespace labels — acceptable because the real cross-tenant boundary is
the OpenStack project, not the pod.

## 6.2 Where the design breaks

- **Thousands of clusters per site.** The hub gets large; hub sharding and
  tiering become necessary.
- **Customers with the strictest compliance requirements** (air-gapped or
  contractually requiring physical CP isolation). Probably not the right
  product for them.
- **Hub outage.** All tenants on a site lose control plane access until
  restored — and rescheduling is frozen, so a node death during the outage
  is unrecovered until the hub returns. HA + etcd backup drills help, but the
  failure mode is real.
- **Operational maturity** - The hub stack — Kamaji, Konnectivity, CAPI/CAPO, is powerful but
  comparatively niche and less battle-tested than a plain managed cluster,
  and people who can run it are scarce. 

## 6.3 Open questions for the team

- **Customer identity model.** Federate against the customer's IdP, run
  our own, or hybrid?
- **Hub external reachability.** I'd adopt the existing Cilium BGP pattern
  but want to learn the operational specifics.
- **Upgrade SLA windows.** Specifics depend on customer contracts and
  incident history.
- **Bootstrap credential rotation cadence** for the things that can't be
  short-lived (Talos PKI, etc).
- **The most interesting one — hosted control planes vs dedicated CP VMs.**
  I went with hosted control planes deliberately, knowing dedicated VMs are
  the more conventional choice and probably look more aligned with a
  sovereign-cloud isolation story.
- **Multi-site HA for a single tenant**. Today a cluster is single-site;
  multi-site customers run multiple clusters. True site-survivable HA is
  one cluster on multiple sites. 
- **Contribution**. The whole stack is open source — Talos,
  Cilium, Kamaji, CAPI/CAPO. When we hit bugs or missing features, do we
  carry local patches/forks, or invest in upstreaming fixes and features? For
  a sovereign-cloud product built on niche components, an explicit
  contribute-upstream stance reduces long-term maintenance drift and buys
  influence over the tools we depend on. Worth a deliberate team position
  rather than case-by-case.
