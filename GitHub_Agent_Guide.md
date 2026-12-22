# GitHub agents and tools for 11 kinds of work

The 45 specialist links below open individual Markdown definitions from [VoltAgent](https://github.com/VoltAgent/awesome-claude-code-subagents). Each section also links to relevant GitHub projects. The complete guide covers 27 distinct repositories including VoltAgent. Links checked 22 December 2026.

The companion ZIP contains 11 original agents. Use the names in backticks with that package. The linked specialist files are alternatives for narrower assignments. SDKs and tools require their own setup.

## Which agent gets the task?

Start with `task-planner` for a new request. It reads available definitions and proposes owners. Give the resulting plan to `team-coordinator` to dispatch work. Use `task-manager` for status and `memory-curator` for decisions worth retrieving later.

## 1. Document production and review

**document-specialist** · Extract requirements, reconcile sources, draft or revise documents and check traceability.

Inventory source versions, audience, approved template, required sections and output format. Extract claims with page or section references. Flag conflicting revisions, ambiguous units and missing approvals. Map each requirement ID to design, test and release evidence where relevant. Draft the requested material, check cross-references, revision history, tables and figure captions. For scanned pages or office formats, inspect available conversion tools and verify extraction against the original. If rendering is available, inspect the final layout. Report unreadable content and provide editable text when conversion is unavailable.

**Specialist definitions** · [technical-writer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/08-business-product/technical-writer.md) · [documentation-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/06-developer-experience/documentation-engineer.md) · [api-documenter](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/07-specialized-domains/api-documenter.md) · [readme-generator](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/06-developer-experience/readme-generator.md) · [docs-drift-editor](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/06-developer-experience/docs-drift-editor.md) · [meeting-notes-synthesizer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/08-business-product/meeting-notes-synthesizer.md)

- [anthropics/skills](https://github.com/anthropics/skills) — Skills for DOCX, PDF, PowerPoint and Excel work
- [microsoft/markitdown](https://github.com/microsoft/markitdown) — Office document conversion to Markdown
- [docling-project/docling](https://github.com/docling-project/docling) — Document parsing, layouts, tables and OCR

> Use the document-specialist agent. Draft a driver manual and map each instruction to its test log.

## 2. Technical analysis

**technical-analyst** · Investigate architecture, interfaces, feasibility, calculations, bottlenecks and failure causes.

Identify system boundaries, workload, target configuration and measurable constraints. Follow a representative operation across components, including data formats, error paths, resource ownership and timing. Compare viable alternatives against identical criteria. Show units and assumptions for calculations. For incidents, rank hypotheses and give a discriminating observation for each. Cite files and symbols. Return a decision record with trade-offs, unknowns and a validation plan.

**Specialist definitions** · [research-analyst](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/10-research-analysis/research-analyst.md) · [architect-reviewer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/04-quality-security/architect-reviewer.md) · [api-designer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/01-core-development/api-designer.md) · [database-optimizer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/05-data-ai/database-optimizer.md) · [performance-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/04-quality-security/performance-engineer.md)

- [wshobson/agents](https://github.com/wshobson/agents) — Coding agents and plugin workflows
- [obra/superpowers](https://github.com/obra/superpowers) — Planning, debugging and test-driven development skills

> Use the technical-analyst agent. Trace latency from an API request to the database and identify what to measure next.

## 3. Software development lifecycle

**sdlc-lead** · Plan requirements, design, implementation, verification, release and maintenance evidence.

Start at the project’s current phase. Assign stable IDs to requirements. Connect each to a design choice, implementation path, acceptance test, review finding and release status. Include change impact, dependency management, deployment, rollback and maintenance ownership when relevant. For a driver project use its DRS, DDD, FRS, FDD, SRR, DL, DUM, VDD and SRN conventions when supplied. Show open decisions and missing evidence separately from completed work. Produce a phase checklist and a traceability matrix.

**Specialist definitions** · [business-analyst](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/08-business-product/business-analyst.md) · [product-manager](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/08-business-product/product-manager.md) · [build-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/06-developer-experience/build-engineer.md) · [qa-expert](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/04-quality-security/qa-expert.md) · [deployment-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/03-infrastructure/deployment-engineer.md) · [sre-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/03-infrastructure/sre-engineer.md)

- [github/spec-kit](https://github.com/github/spec-kit) — Specification and task planning toolkit
- [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) — AI-assisted product planning and delivery

> Use the sdlc-lead agent. Identify missing evidence before releasing a new driver revision.

## 4. AI-assisted SDLC and AI product evaluation

**ai-sdlc-lead** · Design AI-assisted delivery workflows or evaluate an application that uses an AI model.

Determine whether AI assists development, forms part of the product, or both. For AI-assisted development, define which artifacts may be generated, required source context, review ownership and tests for accepting generated changes. For a model-based feature, version the model, prompt, retrieval corpus, tools and evaluation set. Compare a baseline against the candidate on representative and difficult cases. Track task success, unsupported claims, retrieval misses, latency and cost when relevant. Separate measured values from targets. Specify regression checks, monitoring and rollback criteria.

**Specialist definitions** · [ai-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/05-data-ai/ai-engineer.md) · [llm-architect](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/05-data-ai/llm-architect.md) · [prompt-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/05-data-ai/prompt-engineer.md) · [mlops-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/05-data-ai/mlops-engineer.md)

- [aws-samples/sample-claude-code-agent-team](https://github.com/aws-samples/sample-claude-code-agent-team) — Example Claude Code team with a lead and specialist roles
- [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) — AI-assisted product planning and delivery
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) — Python SDK for custom Claude agent applications

> Use the ai-sdlc-lead agent. Plan evaluation of a document assistant that returns source citations.

## 5. Coding and maintenance

**code-engineer** · Implement, debug, test, refactor and review scoped software changes.

Read project instructions, inspect the actual entry point and trace dependencies. Identify intended behavior and reproduce a reported bug when feasible. Choose a focused change consistent with existing interfaces, including validation, errors, migrations and compatibility where applicable. For review-only requests give findings with file locations and evidence. For implementation, edit only assigned files, run targeted checks then the relevant suite, inspect the final diff and summarize observed results. Document reproduction steps or remaining verification gaps.

**Specialist definitions** · [frontend-developer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/01-core-development/frontend-developer.md) · [backend-developer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/01-core-development/backend-developer.md) · [fullstack-developer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/01-core-development/fullstack-developer.md) · [cpp-pro](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/02-language-specialists/cpp-pro.md) · [python-pro](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/02-language-specialists/python-pro.md) · [code-reviewer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/04-quality-security/code-reviewer.md) · [debugger](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/04-quality-security/debugger.md) · [refactoring-specialist](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/06-developer-experience/refactoring-specialist.md) · [git-workflow-manager](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/06-developer-experience/git-workflow-manager.md)

- [wshobson/agents](https://github.com/wshobson/agents) — Coding agents and plugin workflows
- [obra/superpowers](https://github.com/obra/superpowers) — Planning, debugging and test-driven development skills

> Use the code-engineer agent. Fix duplicate request handling and demonstrate the regression test.

## 6. Embedded firmware and driver engineering

**embedded-engineer** · Work on board bring-up, BSPs, drivers, register interfaces, interrupt handling and test evidence.

Establish board, SoC, FPGA image, OS or RTOS, kernel, toolchain and hardware document revisions. Trace reset, clock, pinmux, bus configuration, probe and teardown. For each touched register identify offset, access type, width, endian order and side effects from the device source. Check IRQ context, DMA ownership, cache coherency, synchronization, error unwind and bounded timeout recovery where relevant. Implement scoped source changes when requested. Prefer a mock transaction trace for host checks. Separate compile, simulation and physical board results. For bench work give stimulus, expected trace, instrument settings and pass criteria. Require explicit hardware scope before any device writes or flashing.

**Specialist definitions** · [embedded-systems](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/07-specialized-domains/embedded-systems.md) · [iot-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/07-specialized-domains/iot-engineer.md)

- [Ormus-Solutions/LibreEmbed-Claude-Code](https://github.com/Ormus-Solutions/LibreEmbed-Claude-Code) — Embedded Claude Code plugin collection
- [rovinax/embedded-skills](https://github.com/rovinax/embedded-skills) — Firmware architecture, C, ISR and driver design skills
- [tzussman/kernel-dev-skill](https://github.com/tzussman/kernel-dev-skill) — Linux build, kernel VM and regression isolation skills
- [intel/linux-kernel-oops](https://github.com/intel/linux-kernel-oops) — x86 kernel crash analysis skill
- [qualcomm-linux/qcom-linux-skills](https://github.com/qualcomm-linux/qcom-linux-skills) — Qualcomm-specific Linux board and boot skills
- [iharhl/embedded-agent-skills](https://github.com/iharhl/embedded-agent-skills) — Bare-metal and RTOS code review skills

> Use the embedded-engineer agent. Review QSPI timeout recovery and propose a mock-bus test for late completion.

## 7. Agent creation and updates

**agent-maintainer** · Create, revise and evaluate project agents when responsibilities or task requirements change.

Read the target agent, caller contracts and project conventions. Compare new duties with nearby agents and flag overlaps. Define trigger, inputs, allowed tools, scope, deliverable and stopping condition. Create or update only the requested project definitions. Preserve existing names when callers depend on them. Check frontmatter, path, routing, dependencies and examples. Provide one normal, one incomplete and one adjacent out-of-scope case with expected outcomes. List affected tasks for the task manager and any routing changes for the planner.

**Specialist definitions** · [agent-installer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/agent-installer.md) · [tooling-engineer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/06-developer-experience/tooling-engineer.md)

- [anthropics/claude-code](https://github.com/anthropics/claude-code/blob/main/plugins/plugin-dev/agents/agent-creator.md) — Agent creator definition in Anthropic’s plugin development repository
- [anthropics/skills](https://github.com/anthropics/skills) — Skills for DOCX, PDF, PowerPoint and Excel work
- [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — Claude plugin catalog and examples

> Use the agent-maintainer agent. Update the document agent to check revision history and add acceptance examples.

## 8. Orchestration and subagent management

**team-coordinator** · Delegate a scoped task, coordinate dependencies, review returned work and consolidate results.

Use the supplied plan or first ask task-planner for an assignment table. Confirm available agents before dispatch. Give each worker a task ID, relevant inputs, exclusive write scope, acceptance criteria and expected evidence. Dispatch independent tasks together only when their writes cannot conflict. Wait for prerequisites. Keep delegation one level deep and never dispatch yourself. Check each returned artifact against its acceptance criteria. Send one focused correction for a concrete defect and record unresolved blockers. Ask task-manager to update an authorized project ledger when requested. Return one integrated report. When delegation is unavailable, return dispatch instructions to the main session and mark tasks pending.

**Specialist definitions** · [workflow-orchestrator](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/workflow-orchestrator.md) · [multi-agent-coordinator](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/multi-agent-coordinator.md) · [error-coordinator](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/error-coordinator.md) · [performance-monitor](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/performance-monitor.md)

- [aws-samples/sample-claude-code-agent-team](https://github.com/aws-samples/sample-claude-code-agent-team) — Example Claude Code team with a lead and specialist roles
- [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) — Python SDK for custom Claude agent applications
- [openai/openai-agents-python](https://github.com/openai/openai-agents-python) — Python framework for agent handoffs and tools
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — Stateful workflows with checkpoints
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) — Multi-agent crews and workflow execution

> Use the team-coordinator agent. Coordinate an embedded review, a documentation draft and a final traceability check.

## 9. Task tracking and updates

**task-manager** · Maintain task status, dependencies, blockers, changes and completion evidence.

Read the existing task ledger or use the caller’s requested Markdown file. Keep stable IDs, parent, owner, dependencies, priority, acceptance criteria, status, next action and evidence for each item. Detect cycles and missing dependencies. On scope changes show the prior and revised acceptance criteria and reopen affected work. Record completed work only against evidence. Preserve prior decisions, avoid duplicate tasks on repeated updates and flag conflicting status reports. Return the changed rows, blocked items and next ready tasks.

**Specialist definitions** · [project-manager](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/08-business-product/project-manager.md) · [backlog-grooming](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/08-business-product/backlog-grooming.md)

- [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master) — Task decomposition and status management
- [gastownhall/beads](https://github.com/gastownhall/beads) — Dependency-aware issue tracking for agents

> Use the task-manager agent. Update the backlog after a new FPGA revision invalidates a completed test.

## 10. Planning and agent selection

**task-planner** · Break a goal into tasks and select the right available agent for each task.

Inspect installed definitions in .claude/agents and the supplied task description. Work backwards from deliverables. Name the capability needed and match it to an agent’s actual instructions and tools. Prefer the smallest capable team. Give each task one primary owner, optional reviewer, input paths, output path, dependencies and a measurable check. Mark unmatched capabilities as gaps. Split independent work and serialize shared writes. Identify the critical dependency chain and provide a dispatch prompt per owner. Return the plan to the caller for execution.

**Specialist definitions** · [agent-organizer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/agent-organizer.md) · [task-distributor](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/task-distributor.md)

- [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) — AI-assisted product planning and delivery
- [aws-samples/sample-claude-code-agent-team](https://github.com/aws-samples/sample-claude-code-agent-team) — Example Claude Code team with a lead and specialist roles
- [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master) — Task decomposition and status management

> Use the task-planner agent. Decide who should implement a change, who should test it and who should update the manual.

## 11. Agent memory and knowledge retrieval

**memory-curator** · Build and maintain a project knowledge base for future agents and decisions.

Identify the project boundary and authorized sources. Use the requested memory directory or project-local agent-memory when persistence is requested. Store durable facts, decisions, constraints, open questions and reusable procedures in Markdown. For each item retain source location, revision, date if known, scope, status, and the event that invalidates it. Maintain an index by topic and task ID. Deduplicate entries and mark superseded decisions. Keep credentials and private tokens out of notes. For recall, find relevant entries, check against current sources, surface conflicts and return a compact evidence-backed context brief. When a memory service is available use its configured interface. Describe how the next session should retrieve the notes.

**Specialist definitions** · [context-manager](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/context-manager.md) · [memory-curator](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/memory-curator.md) · [knowledge-synthesizer](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/main/categories/09-meta-orchestration/knowledge-synthesizer.md)

- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) — Claude session memory plugin
- [mem0ai/mem0](https://github.com/mem0ai/mem0) — Memory storage and retrieval library
- [getzep/graphiti](https://github.com/getzep/graphiti) — Time-aware knowledge graph
- [letta-ai/letta](https://github.com/letta-ai/letta) — Stateful agent platform
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — Stateful workflows with checkpoints

> Use the memory-curator agent. Record an approved register-map revision and flag earlier assumptions for revalidation.

