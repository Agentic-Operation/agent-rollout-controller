# agent-rollout-controller

Rollout/deploy controller for Spec-444: validate, per-environment deploy with `environments[]` override merge, model_bindings resolution via model-authority (C19), lifecycle hooks, §6.3 inventory record, rollback, and card environment-instance sync to Agent-Registry. API contract canonical in agent-bootstrap-management/api/openapi/bootstrap-api.yaml.\n\nRun: `python src/rollout_controller.py --port 8091`

Spec repos: agent-profile-management (Spec-443) · agent-bootstrap-management (Spec-444) · agent-discovery-card (Spec-445) · docs: agent-standard-docs · conformance: agent-conformance
License: Apache-2.0

## Trust model alignment

Trust in Agentic Operations is a contextual, time-bounded, evidence-dependent and revocable decision — not a permanent property of an agent. This controller implements the **Intervention and Containment** aspect of the [Agentic Operations Trust Model](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md): per-environment deploy, the §6.3 inventory record and rollback are the platform containment mechanisms — when trust conditions fail, deployment rollback and environment-instance revocation must be as available as deploy itself. Containment is reachable during execution, not only after evaluation. Binding invariant: **Fail Closed Under Uncertainty** — an unverifiable or failing rollout degrades to a defined safe state, never to "continue".

Org-level definition: the [trust model section of the organization profile](https://github.com/Agentic-Operation#the-agentic-operations-trust-model) · [AO-TM-001](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md).
