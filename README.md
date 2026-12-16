# Infraveil Runtime

**Run your applications on your own Linux servers. See the code that handles a request, starts a process and responds when a release goes wrong.**

Infraveil connects deployments, application health, logs and traffic policy in one [operations workspace](https://portal.infraveil.com/dashboard). You choose the servers, network and storage. The launcher and workload agent run there, alongside your services. For a supported managed application, you describe how to start it, where to send traffic and what healthy looks like. Your application code needs no Infraveil SDK.

[Connect a server](https://infraveil.com/documentation) · [Browse the source](https://repo.infraveil.com/) · [Dashboard source](https://github.com/infraveil/infraveil-dashboard) · [Architecture](https://whitepaper.infraveil.com/architecture)

## Follow a 503 from the gateway to the process

Suppose a checkout API starts returning HTTP 503 just after a deploy. Did the request reach the application? Did the new process start? Did it stay healthy? You can follow each question into the [workload agent](payload_templates/professional_agent.py.j2).

| Question | Where to look in the source |
| --- | --- |
| Which service should have answered? | `_gateway_route_target` matches the request path to a configured service. `_gateway_security_decision` evaluates the applicable traffic rules, including rate limits and web application firewall rules. |
| Was the new release ready? | `_service_is_healthy` and `_health_monitor_loop` show how the agent checks a managed service. Compare the health result with application output and the release time. |
| What did the runtime do next? | `_record_runtime_failure` and `_recover_managed_runtime` show how failures and recovery attempts are handled. `_cached_payload_verified` checks cached release material before reuse. |
| Did customers recover? | Check the affected route again. An optional external HTTPS check can show the response seen outside the server. A running process alone cannot answer that question. |

The same workspace can give a connected AI assistant scoped access through the [Model Context Protocol (MCP)](https://infraveil.com/documentation). Inspect recent observations with read access. Control requests depend on the connection, workspace permissions and the approvals required for the action.

## What runs on the server

- **[Trust Console and installer](payload_templates/infraveil.py)** — Review the selected server and software during enrollment. The installer verifies the launcher before installation.
- **[Launcher](payload_templates/launcher.py.j2)** — Reconcile assigned agents, verify signed responses, start candidate versions and track whether they stay healthy. Follow `_promote_healthy_candidates` and `_rollback_candidate` to see how the launcher handles an agent update.
- **[Workload agent](payload_templates/professional_agent.py.j2)** — Prepare application releases, supervise processes, collect output, check health and apply policy on managed routes. For a compatible service already owned by systemd, the agent can observe health and journal output while systemd retains process ownership.
- **[Starter service](payload_templates/starter_server.js.j2)** — See a small Node.js application that the runtime can manage.
- **[Local ledger verifier](tools/verify-ledger.py)** — Check the integrity of retained audit entries with standard Python. The optional `--head` argument compares the last hash with an anchor you supply.

## Protected VM workloads

**The upcoming launcher release includes four Protected VM slots per workspace on both Normal and Teams, at no extra charge.** A protected workload runs in a guest with its own Linux kernel on a compatible server you control.

The workspace owner reviews setup for a specific server with a passkey. The updated launcher can then stage the approved setup package. The host owner verifies and installs it, provisions the guest and approves its resources and network access. Setup requires a supported Ubuntu 24.04 x86-64 host with KVM, QEMU, libvirt and AppArmor.

For an approved guest, quarantine cuts network access and freeze also pauses execution. Restoring access requires a separate decision on the host. A plan allowance alone never creates a guest.

## Inspect the published files

```sh
git clone https://repo.infraveil.com/runtime.git
cd runtime
```

The [public manifest](https://repo.infraveil.com/source-manifest.json) lists the size and SHA-256 of each of the seven published files, including this README and the [Apache 2.0 license](LICENSE). These are generic sources. The installer contains enrollment placeholders and the `.j2` files are templates. Use the [setup guide](https://infraveil.com/documentation) for installation and compare deployed software with the selected release and its installation receipts.

Gateway rules cover traffic routed through the managed gateway. Restart and recovery depend on the service configuration, a usable release and compatible application data. Selected operational data reaches the hosted control plane. See [what Infraveil can access](https://infraveil.com/transparency) and the [privacy notice](https://infraveil.com/privacy).
