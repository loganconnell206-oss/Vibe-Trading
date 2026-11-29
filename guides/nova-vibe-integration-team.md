# Nova + Vibe-Trading Integration Team

This guide describes the `nova_vibe_integration_team` Swarm preset.

## What the team does

The preset contains six specialist agents:

1. **Nova Architecture Auditor** — audits Nova's Worker/API design and reports missing source details.
2. **Vibe-Trading Platform Engineer** — maps the trading platform's actual API, runtime and supported features.
3. **Runtime and Deployment Engineer** — checks whether the proposed host can run each component and recommends a deployment layout.
4. **Trading Safety and Security Auditor** — reviews credential boundaries, paper/live separation and order safeguards.
5. **Principal Integration Architect** — designs the interface and implementation phases.
6. **Integration Team Lead** — reconciles the reports and produces the recommended next engineering action.

The workflow is staged: repository audits first; runtime and security reviews next; architecture and test plan after that; then a final synthesis.

## Run the team

From a machine where Vibe-Trading is installed and configured with a supported model provider, run:

```bash
vibe-trading --swarm-run nova_vibe_integration_team '{"nova_worker_context":"PASTE A NON-SECRET DESCRIPTION OR SOURCE EXCERPT OF THE CURRENT NOVA WORKER: routes, request/response format, authentication method, storage, model-provider configuration and current deployment.","deployment_target":"Nova remains a Cloudflare Worker; Vibe-Trading runs as a separate Python 3.11+ service; both are accessed from Quest 3 and iPhone browsers."}'
```

The `nova_worker_context` value is required because the Nova repository currently contains only a README; the Swarm cannot audit Worker implementation that is not in the repository. Use source excerpts or a precise summary. Remove API keys, passwords, session cookies, tokens, account identifiers and private user data before supplying it.

## Safety and scope

- This preset is an analysis and planning team. It does not deploy services or edit application source.
- No broker account or API secret is required for this architecture review.
- The team is instructed to keep the first integration paper/simulation-only.
- Live order placement is explicitly outside the initial integration scope.
- The reports are written to the run's agent/task artifact folders. Review those outputs before making implementation changes.

The model provider configured in Vibe-Trading is used for the agent work; the preset does not supply free model access or run independently in the background.
