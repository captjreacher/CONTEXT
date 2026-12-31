# Agent Context — MGRNZ Ecosystem

Start here, then read the [ecosystem map](ecosystem/ecosystem-context.md), [routing guidance](ecosystem/router-prompt.md), applicable standards and the target repository. Do not infer runtime adoption, authorization or current production state from architecture diagrams.

## Ownership
- HOST: constitutional Control Plane, provider-neutral governance and contracts. Read the [constitution and operating model](https://github.com/captjreacher/HOST-kernel/blob/main/docs/constitution/ecosystem-constitution.md).
- CONTEXT: shared vocabulary, knowledge and evidence references, not an execution queue or a copy of operational data.
- Roadmap: planning and priorities; access only with authorization.
- MGRNZ and product repositories: execution; products own their domain logic and release responsibilities. Cockpit is the operator surface, not a privileged runtime. Execution adapters are optional and must be verified.

The agent launchpad direction is a governed task handoff and result-review surface. A task or skill never grants permissions. The exact production runtime/integration status belongs in the owning repository and authorized operational evidence.

## Agent behaviour
Establish task intent, scope, environment, actor, applicable authority, affected ownership and risk before action. Reversible intake can establish scope; implementation links approved work. Read current HOST governance and target repository rules; stricter existing release and domain controls remain binding. Do not invent Objective IDs, self-authorize access or treat a draft/merge/CI pass as deployment. Use authorized least-privilege identity, versioned context/skill references, bounded tools, budget and duration, and truthful result/evidence. Do not copy secrets or private assets into this public knowledge repo. 

## Deployment
Read [deployment airway](ecosystem/deployment-airway.md), [staging implementation](ecosystem/staging-implementation.md), [repository boundaries](standards/repo-boundaries.md), [staging-only policy](standards/staging-only-policy.md) and [deployment events](blueprints/events/deployment-events-v1.md). New builds/one-shot apps remain staging-only at the approved staging target; use existing templates if applicable. Production promotion requires the separate binding repository/owner approvals, not this context. Do not change live-site deployment models, DNS, credentials, tenant access, commercial, migration or production operations without exact authority. 
