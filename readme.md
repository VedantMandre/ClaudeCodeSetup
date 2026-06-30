.github/
├── copilot-instructions.md          # always-on, LEAN. Global non-negotiables only:
│                                     #   gates own pass/fail · reversibility (every changeSet
│                                     #   has rollback) · separation of duties · repo layout ·
│                                     #   supported schemas · role placeholders · safety.
│                                     #   NO per-domain rule blocks — those moved out.
│
├── instructions/                    # path-scoped — attaches by file glob
│   └── changelog.instructions.md    # applyTo: "**/changelog/**"
│                                     #   pk_/fk_ naming · <sql> tags not XML cols · audit cols ·
│                                     #   UTC defaults · ON DELETE RESTRICT · changeSet id format
│                                     #   (no procedures.instructions.md — see why below)
│
├── agents/                          # personas only — flat, role in the name
│   ├── liquibase-orchestrator.agent.md        # handoffs: [the 5 below]; drop the manual list
│   ├── liquibase-changeset-author.agent.md
│   ├── postgres-procedure-author.agent.md     # PG16 conventions live HERE (persona-scoped):
│   │                                          #   plpgsql · ON CONFLICT/EXCLUDED · anti-join ·
│   │                                          #   GET DIAGNOSTICS · grants/rollback
│   │                                          #   tools: ["search","read","edit","execute"]
│   ├── confluence-doc-author.agent.md
│   ├── liquibase-dev-validator.agent.md       # checklist + risk review → calls validation skill
│   └── liquibase-prod-validator.agent.md      # release SQL → calls the SAME validation skill
│
├── prompts/                         # human /slash entry points only (thin: invoke, don't restate)
│   ├── new-changeset.prompt.md
│   └── validate-pending.prompt.md
│
├── skills/                          # shared, model-invoked procedures + bundled assets
│   ├── liquibase-validation/
│   │   ├── SKILL.md                 # canonical check steps both validators are told to run
│   │   └── validate.sh              # the deterministic check — ALSO called by CI (below)
│   ├── changeset-scaffold/
│   │   ├── SKILL.md
│   │   └── changeset-template.xml   # scaffold template travels WITH the skill
│   └── git-merge-conflict/
│       └── SKILL.md
│
├── workflows/                       # ← THE REAL GATE. Skills don't enforce; CI does.
│   └── liquibase-validate.yml       #   runs skills/liquibase-validation/validate.sh,
│                                     #   blocks merge on non-zero exit = the actual pass/fail
│
└── templates/                       # boilerplate referenced by agents via relative path
    └── confluence-ddl-dml-template.md   # consumed by confluence-doc-author

docs/                                # repo root, NOT under .github/ — non-runtime
├── ARCHITECTURE.md                  # routing/overview narrative (out of agents/)
└── agent-specs/                     # the meta-prompts that generated each agent

AGENTS.md                            # repo root — OPTIONAL; mirror of the non-negotiables
                                     #   for GPT-5.3-Codex / third-party agents
