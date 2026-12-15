Working on Go, Kubernetes, and CEL policy engines.

**Building**
- [celguard](https://github.com/nishant-devv/celguard): CEL policy firewall and secret redactor for MCP servers (`stdio` / HTTP) in Go (~60µs/call).

**Upstream** (65+ merged PRs)
- **[Kyverno](https://github.com/kyverno/kyverno)** (33 PRs): fixed `generateName` admission exclusion bypass ([#18843](https://github.com/kyverno/kyverno/pull/18843)), hoisted per-request CEL activation assembly ([#18492](https://github.com/kyverno/kyverno/pull/18492), [#18556](https://github.com/kyverno/kyverno/pull/18556)), cached compiled CEL providers ([#18400](https://github.com/kyverno/kyverno/pull/18400), [#18277](https://github.com/kyverno/kyverno/pull/18277)), preserved multi-arch OCI indexes without `linux/amd64` ([sdk#190](https://github.com/kyverno/sdk/pull/190)).
- **[Meshery](https://github.com/meshery/meshery)** (32 PRs): fixed NATS/broker races and leaks ([#24888](https://github.com/meshery/meshery/pull/24888), [meshkit#1241](https://github.com/meshery/meshkit/pull/1241), [meshsync#673](https://github.com/meshery/meshsync/pull/673)), eliminated GraphQL N+1 queries via dataloaders ([#25039](https://github.com/meshery/meshery/pull/25039), [#25064](https://github.com/meshery/meshery/pull/25064)), fixed planner mutex deadlocks ([#23085](https://github.com/meshery/meshery/pull/23085)), cached compiled Rego queries ([meshkit#1280](https://github.com/meshery/meshkit/pull/1280)) and K8s discovery clients ([meshkit#1258](https://github.com/meshery/meshkit/pull/1258)).

[LinkedIn](https://www.linkedin.com/in/nishant-js-8731b7356/) / [nishant.js.work@gmail.com](mailto:nishant.js.work@gmail.com)
