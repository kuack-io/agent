# Kuack Agent

TypeScript + Vite browser agent library and standalone demo UI that connects to `kuack-node` over WebSocket and executes WASM/WASI workloads inside a WebWorker.

## Architecture and Key Paths

- `src/main.ts` - Agent lifecycle orchestration, status reporting, and UI/library entry point.
- `src/connection.ts` - WebSocket client, registration, heartbeat (including tab visibility throttling), and message dispatch.
- `src/runtime.ts` - WASM/WASI download and execution using `@bjorn3/browser_wasi_shim` and `@bytecodealliance/preview2-shim`.
- `src/worker.ts` - WebWorker running pod workloads off the main thread.
- `src/types.d.ts` - Shared TypeScript and WebGPU type declarations.
- `src/__tests__/` - Vitest unit test suites grouped by `connection/`, `main/`, `runtime/`, and `worker/`.
- `static/` - Demo UI static assets.

## Contracts and Constraints

- WebSocket protocol must stay in sync with `../node` (`pkg/http/agent_server.go`) and `../e2e`: message types `register`, `heartbeat`, `pod_spec`, `pod_status`, `pod_delete`, and `pod_logs`; auth token sent during `register`; duplicate `browserId` close code `4001`.
- The standalone Agent UI is for demos and development; production usage embeds the agent library in an existing frontend app.
- Host Agent and Node on the same domain to avoid CORS issues unless CORS is explicitly configured on `../node`.
- WASI `IOV_MAX = 1024`: `@bjorn3/browser_wasi_shim` limits iovecs to 1024, which caps total environment variables passed into WASI workloads.
- Changes to demo UI selectors or connection flows can break Playwright tests in `../e2e`.

## Development and Verification

- `make check` - Runs `format`, `lint`, `type-check`, and `test` (`vitest run --coverage`).
- `make dev` - Starts the Vite dev server (also used by `../devspace` hot reload).
- `make build` - Runs `tsc && vite build`.
- Commits follow Conventional Commits (`commitlint` and `gitleaks` via `.pre-commit-config.yaml`).

## Kuack Ecosystem

| Repo | Role | Local Hint |
| --- | --- | --- |
| [kuack](https://github.com/kuack-io/kuack) | Umbrella home repo and quickstart | `../kuack` |
| [node](https://github.com/kuack-io/node) | Virtual Kubelet provider (Go) | `../node` |
| [agent](https://github.com/kuack-io/agent) | Browser agent library and demo UI (TypeScript, this repo) | `.` |
| [registry](https://github.com/kuack-io/registry) | Standalone OCI-to-WASM registry gateway (Go, Redis) | `../registry` |
| [helm](https://github.com/kuack-io/helm) | Helm chart deploying `kuack-node` and `kuack-agent` | `../helm` |
| [checker](https://github.com/kuack-io/checker) | Dual-target example WASM workload (Rust) | `../checker` |
| [c2w-examples](https://github.com/kuack-io/c2w-examples) | Multi-arch `container2wasm` example images | `../c2w-examples` |
| [devspace](https://github.com/kuack-io/devspace) | Local DevSpace + Minikube dev environment | `../devspace` |
| [e2e](https://github.com/kuack-io/e2e) | Playwright + Cucumber BDD e2e test suite | `../e2e` |
| [docs](https://github.com/kuack-io/docs) | Docs-as-code source of truth (`public/`) | `../docs` |
| [.github](https://github.com/kuack-io/.github) | GitHub organization profile (`profile/README.md`) | `../.github` |
