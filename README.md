### Nishant JS

Backend & cloud-native infrastructure in **Go** and **Kubernetes**.
Active contributor to [Kyverno](https://github.com/kyverno/kyverno) (33 merged PRs) and [Meshery](https://github.com/meshery/meshery) (32 merged PRs).

#### Building

**[celguard](https://github.com/nishant-devv/celguard)** — Microsecond CEL policy firewall & secret redactor for MCP servers (`stdio` / HTTP+SSE) and AI coding agents. Single Go binary (`~58–79 µs`/call, zero LLM calls, zero sidecars).

#### Selected Upstream Work

| Area | Merged PRs |
| :--- | :--- |
| **CEL & Policy Engines** (`kyverno`) | Prevented `generateName` admission exclusion bypass ([#18843](https://github.com/kyverno/kyverno/pull/18843)) · Hoisted per-request CEL activation assembly ([#18492](https://github.com/kyverno/kyverno/pull/18492), [#18556](https://github.com/kyverno/kyverno/pull/18556)) · Cached compiled CEL providers across policy engines ([#18400](https://github.com/kyverno/kyverno/pull/18400), [#18277](https://github.com/kyverno/kyverno/pull/18277)) |
| **Concurrency & Lifecycle** (`meshery`) | Fixed broker races & NATS lifecycle leaks ([#24888](https://github.com/meshery/meshery/pull/24888), [meshkit#1241](https://github.com/meshery/meshkit/pull/1241), [meshsync#673](https://github.com/meshery/meshsync/pull/673)) · Eliminated planner fan-in mutex deadlocks ([#23085](https://github.com/meshery/meshery/pull/23085)) & panic channel starvation ([#24031](https://github.com/meshery/meshery/pull/24031)) · Added atomic `CompareAndDelete` on K8s FSM tracker ([#23632](https://github.com/meshery/meshery/pull/23632)) |
| **Control-Plane Perf** (`meshery`) | Eliminated GraphQL data-plane N+1 queries with request-scoped dataloaders ([#25039](https://github.com/meshery/meshery/pull/25039), [#25064](https://github.com/meshery/meshery/pull/25064)) · Cached compiled Rego queries ([meshkit#1280](https://github.com/meshery/meshkit/pull/1280)) & K8s discovery/REST clients ([meshkit#1258](https://github.com/meshery/meshkit/pull/1258)) · Removed redundant JSON round-trips in MeshSync ([meshsync#702](https://github.com/meshery/meshsync/pull/702)) |
| **K8s & OCI Tooling** (`kyverno`) | Preserved multi-arch OCI indexes without `linux/amd64` ([sdk#190](https://github.com/kyverno/sdk/pull/190)) · Added hermetic keyless image `envtest` suite ([#18892](https://github.com/kyverno/kyverno/pull/18892)) · Preserved static types & lazy short-circuiting in CEL `orValue` ([#18964](https://github.com/kyverno/kyverno/pull/18964)) |

[nishant.js.work@gmail.com](mailto:nishant.js.work@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nishant-js-8731b7356/)