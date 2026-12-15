# Driver Team to SRN Skill Guide

Each numbered arrow links to a handoff below. Under each handoff, the named skills describe a piece of engineering work you can perform. Read the inputs first, follow the numbered steps, then use the stated output in the next task. The running example is a Linux PCIe driver for an FPGA data-capture card.

The diagram uses your team's document labels. Confirm the exact scope of each document against your team's templates. This guide uses DL for test evidence or defect records and DUM for user-facing driver documentation.

## Workflow

```mermaid
flowchart TD
    team["Driver Team"] -->|01| drs["DRS"]
    drs -->|02| ddd["DDD"]
    drs -->|03| frs["FRS"]
    ddd -->|04| frs
    frs -->|05| fdd["FDD"]
    ddd -->|06| code["Code"]
    fdd -->|07| code

    drs -. 08 .-> srr["SRR"]
    ddd -. 09 .-> srr
    frs -. 10 .-> srr
    fdd -. 11 .-> srr
    code -. 12 .-> srr

    code -->|13| testing["Testing"]
    testing -->|14| dl["DL"]
    testing -->|15| dum["DUM"]
    testing -->|16| cmo["CMO Release"]
    cmo -->|17| bundle["VDD and Bundle Preparation"]
    bundle -->|18| srn["Release Notes (SRN)"]
```

Solid arrows show workflow handoffs. Dotted arrows show what is brought to SRR for review.

## Requirements and design

### 01. Driver Team → DRS

**Skill sequence** — Requirements elicitation → Hardware interface analysis → Acceptance criteria writing.

#### 01.1 Requirements elicitation

Discover what the application and board teams expect from the driver.

**Problem it resolves** — “Capture sometimes hangs” leaves the trigger, acceptable wait, and recovery undefined.

**Inputs** — Work order, customer use case, system requirements, and a description of the observed hang.

**How to apply the skill**

1. Walk through one capture with the application engineer.
2. Mark when waiting starts and what ends it.
3. Ask what the caller should see when no completion arrives.
4. Record who decides any open timing limit.

**Output** — A decision record with trigger, outcome, timing owner, and unresolved questions.

**Use in this task** — The DRS author uses the agreed start event to write a timeout requirement that QA can measure.

#### 01.2 Hardware interface analysis

Extract the hardware facts on which software behavior depends.

**Problem it resolves** — Two FPGA revisions may expose different completion or reset behavior.

**Inputs** — Revision-tagged register map, interrupt description, board IDs, and FPGA owner's change notes.

**How to apply the skill**

1. Identify the target revision.
2. Trace start, completion, and acknowledgement.
3. Record access widths, side effects, and reset behavior.
4. Ask the owner about unspecified behavior.

**Output** — A revision-specific interface table and a list of hardware assumptions requiring confirmation.

**Use in this task** — The team uses the table to decide whether software can distinguish a late completion from a new capture.

#### 01.3 Acceptance criteria writing

Turn an agreed need into an observable requirement.

**Problem it resolves** — “Recover quickly” allows several incompatible tests to pass.

**Inputs** — Elicitation decisions, hardware constraints, agreed timeout threshold and tolerance, and expected caller status.

**How to apply the skill**

1. Assign a requirement ID.
2. State the precondition and trigger.
3. Specify the observable result and measurement window.
4. Describe what the next operation must do.

**Output** — A DRS entry such as DRS-014 with a measurable timing rule and post-timeout state.

**Use in this task** — The designer can allocate recovery to a component and the tester can derive a timeout-and-retry case.

### 02. DRS → DDD

**Skill sequence** — Driver architecture design → Resource lifecycle modeling.

#### 02.1 Driver architecture design

Divide driver responsibilities into components and define their interfaces.

**Problem it resolves** — If multiple components change capture state independently, recovery ownership is unclear.

**Inputs** — DRS entries, hardware interface table, application API needs, and existing driver structure.

**How to apply the skill**

1. Trace a request from application to FPGA and back.
2. Assign each action to a component.
3. Define the data and errors that cross each boundary.

**Output** — A DDD component diagram and a requirement-to-component mapping.

**Use in this task** — Allocate DRS-014 to the capture controller and give the hardware interface responsibility for reporting completion.

#### 02.2 Resource lifecycle modeling

Describe when the driver acquires, publishes, stops using, and releases each resource.

**Problem it resolves** — A failed initialization or device removal can leave a callback referring to released state.

**Inputs** — Component diagram, probe and removal events, register mappings, interrupt resources, and pending operations.

**How to apply the skill**

1. List acquisitions in dependency order.
2. Identify the first external user of each resource.
3. Walk normal removal and each partial initialization case.
4. Specify when users must be quiesced.

**Output** — A lifecycle table with owner, acquisition point, active users, and cleanup condition.

**Use in this task** — The implementation team uses the table to decide when it can release capture state during removal.

### 03. DRS → FRS

**Skill sequence** — Functional decomposition → Behavior specification.

#### 03.1 Functional decomposition

Break a driver requirement into caller-visible operations.

**Problem it resolves** — A requirement covering a whole capture session can hide missing operations or outcomes.

**Inputs** — DRS IDs, application use cases, and supported operating modes.

**How to apply the skill**

1. Follow one user scenario.
2. Identify requests and observable results.
3. Give each operation a functional ID.
4. Map it to the originating requirement.

**Output** — An FRS function list covering operations such as start, query status, read result, and stop.

**Use in this task** — The application team can identify which operation reports a timeout and what to call afterward.

#### 03.2 Behavior specification

Describe exactly what each operation does in each relevant state.

**Problem it resolves** — Two developers might disagree on whether a second start request waits, replaces the first request, or returns busy.

**Inputs** — Function list, valid states, supported inputs, and agreed caller expectations.

**How to apply the skill**

1. For each starting state, choose an input.
2. Write the expected result and next state.
3. Document error cases.
4. Have the caller walk through the table.

**Output** — An FRS decision table with precondition, request, result, and next state.

**Use in this task** — QA turns the idle, busy, and unavailable rows into independent test cases.

### 04. DDD → FRS

**Skill sequence** — Interface reconciliation → State-transition analysis.

#### 04.1 Interface reconciliation

Align the FRS promises with the component and state boundaries in the DDD.

**Problem it resolves** — The FRS might promise simultaneous captures when the design owns a single capture engine.

**Inputs** — DDD component contracts, concurrency constraints, FRS behavior table, and hardware capacity.

**How to apply the skill**

1. Match each FRS operation to its owner.
2. Compare allowed states and parallelism.
3. Locate conflicts.
4. Record the agreed change in the affected document.

**Output** — A cross-reference with resolved mismatches or an open design decision.

**Use in this task** — If the card permits one active capture, the FRS explicitly states what a second caller observes.

#### 04.2 State-transition analysis

Check that a complete sequence of valid operations has a defined outcome.

**Problem it resolves** — Individual function descriptions can look correct while the sequence timeout, retry, late completion is ambiguous.

**Inputs** — Reconciled interfaces, state diagram, event sources, and recovery rules.

**How to apply the skill**

1. Choose an initial state.
2. Apply events in order.
3. Record the next state and caller-visible effect.
4. Raise any transition with no defined owner or result.

**Output** — A transition table linked to the FRS and its design constraints.

**Use in this task** — The FDD author uses the table to design a retry that cannot inherit the previous request's completion.

### 05. FRS → FDD

**Skill sequence** — Sequence design → Concurrency design.

#### 05.1 Sequence design

Translate a visible operation into ordered interactions between the driver, FPGA, and caller.

**Problem it resolves** — The FRS specifies the result but leaves the internal order of actions open.

**Inputs** — FRS decision table, DDD owners, hardware sequence, and error rules.

**How to apply the skill**

1. Draw the normal request.
2. Add interrupt, timeout, and removal branches.
3. Identify who signals the waiter and who releases each resource.

**Output** — An FDD sequence diagram and pseudocode for normal and exceptional paths.

**Use in this task** — The implementer follows the sequence to arm capture, wait, and return the agreed result.

#### 05.2 Concurrency design

Coordinate events that may arrive on different execution paths.

**Problem it resolves** — Timeout and interrupt completion can both try to finish the same request.

**Inputs** — Sequence diagram, process and interrupt contexts, shared fields, and late-event behavior of the FPGA.

**How to apply the skill**

1. List writers of each field.
2. Choose how terminal transitions are serialized.
3. Define how stale events are identified or drained.
4. Walk both event orderings.

**Output** — A synchronization design specifying ownership, permitted transitions, and conditions for rearming.

**Use in this task** — The programmer uses the design to ensure one terminal result per capture, including when completion and timeout overlap.

## Implementation

### 06. DDD → Code

**Skill sequence** — Kernel module integration → Resource management in C.

#### 06.1 Kernel module integration

Translate the architecture into buildable C source and connect it to the kernel build.

**Problem it resolves** — A component diagram alone cannot establish that the intended kernel can load the driver.

**Inputs** — DDD boundaries, target kernel configuration and headers, compiler settings, and supported PCI IDs.

**How to apply the skill**

1. Organize C sources by responsibility.
2. Define internal interfaces.
3. Integrate driver registration and build files.
4. Build for the target kernel and record the revision.

**Output** — A versioned module, build recipe, and build log associated with the source revision.

**Use in this task** — The bring-up engineer uses this build to check that the expected device binds to the driver.

#### 06.2 Resource management in C

Implement probe, removal, and error cleanup according to the lifecycle model.

**Problem it resolves** — Partially initialized devices may expose unusable interfaces or retain resources after failure.

**Inputs** — DDD lifecycle table, ownership rules, target kernel interfaces, and failure cases.

**How to apply the skill**

1. Acquire dependencies in order.
2. Expose the interface once ready.
3. Handle each acquisition failure.
4. On removal stop new work and quiesce existing users before releasing state.

**Output** — Probe and removal code with defined cleanup for every successful acquisition.

**Use in this task** — During review, an engineer follows a failure after interrupt setup and checks that pending callbacks cannot outlive their data.

### 07. FDD → Code

**Skill sequence** — Register-level programming → User interface implementation → Concurrent state-machine implementation.

#### 07.1 Register-level programming

Implement hardware operations through the driver's hardware-access layer.

**Problem it resolves** — An incorrect width, side effect, or acknowledgement sequence can prevent capture completion.

**Inputs** — Revision-specific register map, FDD hardware sequence, mapped BAR, and access conventions.

**How to apply the skill**

1. Match each operation to the specified register and width.
2. Implement access using the kernel's MMIO helpers.
3. Follow documented ordering and acknowledgement rules.
4. Verify on the supported target.

**Output** — Hardware access functions linked to the design and register-map revision.

**Use in this task** — The capture routine uses these functions to issue the start operation and interpret the reported completion.

#### 07.2 User interface implementation

Expose the functional contract to the application through the chosen driver API.

**Problem it resolves** — Inconsistent buffer layouts, validation, or return conventions make an application misinterpret driver results.

**Inputs** — FRS contract, FDD data structures, supported ABI, and sample application expectations.

**How to apply the skill**

1. Define the shared request layout.
2. Validate the request.
3. Dispatch to the capture controller.
4. Translate outcomes into the documented user-visible result.

**Output** — A versioned interface definition, driver dispatch implementation, and matching caller example.

**Use in this task** — The test application invokes the same request as a real client and checks busy, success, and timeout outcomes.

#### 07.3 Concurrent state-machine implementation

Encode the FDD's transition and lifetime rules in the execution paths that share a request.

**Problem it resolves** — A late interrupt could complete the wrong operation or cause duplicate completion.

**Inputs** — FDD transition table, synchronization rules, hardware late-event policy, and cleanup sequence.

**How to apply the skill**

1. Implement the state transitions.
2. Guard shared updates consistently.
3. Route completion and timeout through the agreed ownership rule.
4. Exercise both event orders.

**Output** — C implementation and focused test evidence for contested transitions.

**Use in this task** — The engineer demonstrates that a completed or timed-out request reaches one terminal state before resources are reused.

## SRR reviews

### 08. DRS → SRR

**Skill sequence** — Requirements quality review → Feasibility assessment.

#### 08.1 Requirements quality review

Assess whether a DRS entry is clear enough to design and test.

**Problem it resolves** — “Return promptly” leaves the tester without a measurable pass condition.

**Inputs** — DRS revision, source requirement, agreed timing decision, and proposed verification method.

**How to apply the skill**

1. Read the entry independently.
2. Identify trigger, threshold, tolerance, and outcome.
3. Compare them with the source decision.
4. Propose exact wording for gaps.

**Output** — A finding tied to the DRS ID, with a proposed correction or clarification owner.

**Use in this task** — At SRR, QA uses the finding to resolve where timing is measured before accepting the criterion.

#### 08.2 Feasibility assessment

Determine whether supported hardware and software can meet the proposed requirement.

**Problem it resolves** — A common recovery guarantee may rely on behavior available on only one FPGA revision.

**Inputs** — Supported-revision list, interface analysis, measured evidence where available, and open assumptions.

**How to apply the skill**

1. Identify each dependency.
2. Check it against each claimed revision.
3. Record evidence or uncertainty.
4. Obtain the responsible owner's decision.

**Output** — A feasibility record listing supported configurations, unresolved dependencies, and decisions.

**Use in this task** — The review can narrow the stated support range or assign work to verify an unconfirmed revision.

### 09. DDD → SRR

**Skill sequence** — Architecture walkthrough → Design trade-off analysis.

#### 09.1 Architecture walkthrough

Evaluate whether the design assigns every operation and failure path to an owner.

**Problem it resolves** — A design can specify who starts work while leaving cancellation or shutdown unowned.

**Inputs** — DDD diagrams, resource lifecycle table, DRS mapping, and removal scenarios.

**How to apply the skill**

1. Walk a successful capture.
2. Repeat with removal during capture.
3. Name the component responsible at each step.
4. Record missing or overlapping responsibilities.

**Output** — Annotated architecture diagram and ownership findings keyed to DDD sections.

**Use in this task** — The design owner corrects a missing quiesce step before the removal path is implemented.

#### 09.2 Design trade-off analysis

Explain why the selected architecture satisfies project constraints.

**Problem it resolves** — Reviewers cannot evaluate a design choice without its assumptions and consequences.

**Inputs** — Candidate designs, timing needs, hardware capabilities, complexity limits, and measured or estimated costs.

**How to apply the skill**

1. Compare feasible choices against the same criteria.
2. Distinguish measurements from estimates.
3. Record the decision and the condition that would reopen it.

**Output** — A design decision record with rationale, limitations, and review outcome.

**Use in this task** — For completion notification, the team can justify a supported interrupt or polling design against its timing needs.

### 10. FRS → SRR

**Skill sequence** — Requirements coverage analysis → Caller scenario validation.

#### 10.1 Requirements coverage analysis

Find requirements and functional cases without corresponding evidence in the FRS.

**Problem it resolves** — A normal capture may be specified while retry after timeout is missing.

**Inputs** — DRS and FRS baselines, requirement IDs, and operation/state table.

**How to apply the skill**

1. Map each DRS outcome to an FRS row.
2. Inspect unmapped outcomes.
3. Check that each row has an observable result.
4. Assign gaps to an owner.

**Output** — A coverage matrix and specific missing or ambiguous functional cases.

**Use in this task** — The reviewer identifies that DRS-014 needs both a timeout result and defined retry behavior.

#### 10.2 Caller scenario validation

Verify that application engineers and testers interpret the FRS consistently.

**Problem it resolves** — A status can be technically defined while its recovery action remains unclear to the caller.

**Inputs** — FRS decisions, sample client workflow, and representative failure conditions.

**How to apply the skill**

1. Give a caller the initial state and request.
2. Ask for the expected result and next action.
3. Compare with the FRS.
4. Reconcile disagreements.

**Output** — Reviewed scenarios with agreed observable outcomes and follow-up actions.

**Use in this task** — QA uses the accepted busy and unavailable scenarios when writing integration tests.

### 11. FDD → SRR

**Skill sequence** — Execution-context review → Concurrency walkthrough.

#### 11.1 Execution-context review

Check whether each detailed design step can execute in the context assigned to it.

**Problem it resolves** — A design might assign a blocking operation to a context that cannot sleep.

**Inputs** — FDD sequences, callback contexts, lock assumptions, and operations that may wait.

**How to apply the skill**

1. Label each step with its execution context.
2. Inspect waits and lock dependencies.
3. Trace deferred work and shutdown.
4. Record necessary changes.

**Output** — A context-annotated sequence and findings linked to the affected design steps.

**Use in this task** — The FDD owner can move a waiting step into an appropriate context and update the shutdown sequence.

#### 11.2 Concurrency walkthrough

Evaluate the low-level design under competing event orders.

**Problem it resolves** — A success-only walkthrough misses double completion or reuse while a callback is pending.

**Inputs** — FDD state table, timer and interrupt lifetimes, synchronization rules, and rearm conditions.

**How to apply the skill**

1. Trace interrupt first.
2. Trace timeout first.
3. Introduce removal or retry between events.
4. Verify each path has one terminal owner and safe cleanup.

**Output** — Reviewed event traces with outcomes and unresolved timing windows.

**Use in this task** — The implementer receives concrete event orders to handle and QA receives scenarios to exercise.

### 12. Code → SRR

**Skill sequence** — Source code review → Finding closure verification.

#### 12.1 Source code review

Verify that a particular code revision implements the reviewed design.

**Problem it resolves** — A change can compile while returning the wrong status or skipping cleanup on one branch.

**Inputs** — Base and candidate revisions, FDD references, coding conventions, and build diagnostics.

**How to apply the skill**

1. Read the diff by behavior.
2. Trace normal and error paths against the FDD.
3. Inspect register access and lifetimes.
4. Record findings against the affected lines.

**Output** — Review comments linked to a commit, design item, and expected correction.

**Use in this task** — For DRS-014, the reviewer traces the timeout return path from the state transition to the application interface.

#### 12.2 Finding closure verification

Establish which review issues are resolved in the candidate sent to testing.

**Problem it resolves** — A resolved comment may refer to a different revision from the built candidate.

**Inputs** — Finding IDs, corrective commits, build logs, focused checks, and candidate revision.

**How to apply the skill**

1. Locate the change for each finding.
2. Inspect the correction.
3. Rerun the relevant check on that revision.
4. Record closed or open status.

**Output** — A revision-specific review record and remaining issue list.

**Use in this task** — Testing receives the candidate hash and can tell which timeout correction the build contains.

## Testing and test outputs

### 13. Code → Testing

**Skill sequence** — Test design → Board bring-up and configuration capture → Test execution and log correlation.

#### 13.1 Test design

Translate documented behavior into repeatable cases with explicit pass criteria.

**Problem it resolves** — A successful first capture says little about failure recovery or repeated use.

**Inputs** — DRS acceptance criteria, FRS behavior table, FDD edge cases, and supported boards.

**How to apply the skill**

1. Select the behavior.
2. Choose initial conditions and stimulus.
3. Define observable results and tolerances.
4. Add a subsequent operation that checks recovery.

**Output** — Test cases with IDs, procedure, expected results, and requirement links.

**Use in this task** — TC-014 exercises a missing completion, checks the timeout result, then starts a fresh capture.

#### 13.2 Board bring-up and configuration capture

Establish which hardware and software a test actually exercised.

**Problem it resolves** — A failure caused by an unmatched FPGA image can look like a driver regression.

**Inputs** — Board ID, FPGA image ID, target kernel, driver build, supported configurations, and setup instructions.

**How to apply the skill**

1. Identify the board and loaded image.
2. Verify PCI discovery and driver binding.
3. Record kernel and module versions.
4. Run a basic status check.

**Output** — A configuration record linked to the test run, including discovery and binding evidence.

**Use in this task** — A tester can repeat TC-014 on the same hardware and distinguish a setup mismatch from a behavior change.

#### 13.3 Test execution and log correlation

Compare observed device and application behavior with the expected sequence.

**Problem it resolves** — An application-level timeout alone cannot show which stage failed.

**Inputs** — Test case, identified configuration, application output, driver logs, and available time references.

**How to apply the skill**

1. Run the case from its stated starting state.
2. Capture caller results and driver events.
3. Align events by request ID or timestamps.
4. Classify the result and retain evidence.

**Output** — A run record with observed values, pass/fail decision, logs, and any timing uncertainty.

**Use in this task** — The engineer checks whether the timeout was reported for the correct request and whether the next capture succeeded.

### 14. Testing → DL

**Skill sequence** — Defect reporting → Defect triage and retest.

#### 14.1 Defect reporting

Turn a failed run into a report another engineer can investigate.

**Problem it resolves** — “Capture failed once” provides neither a starting state nor a way to reproduce the issue.

**Inputs** — Failed test ID, build and hardware identities, steps, expected behavior, logs, and occurrence count.

**How to apply the skill**

1. Reconstruct the shortest observed sequence.
2. Repeat where feasible.
3. Record frequency and evidence.
4. Describe impact without guessing the cause.

**Output** — A DL entry with reproduction steps, expected and actual results, and links to the run.

**Use in this task** — The assignee can reproduce a retry returning busy after timeout and find the original log segment.

#### 14.2 Defect triage and retest

Determine impact, assign ownership, and establish whether the fix addresses the recorded failure.

**Problem it resolves** — An isolated pass on a different configuration can mask an unresolved intermittent issue.

**Inputs** — DL entry, affected configurations, impact, fix revision, and original reproduction procedure.

**How to apply the skill**

1. Classify impact.
2. Assign a component owner.
3. Repeat the original case on the fixed candidate.
4. Run adjacent regressions.
5. Record remaining uncertainty.

**Output** — Updated defect status with fix identity, retest evidence, and residual risk or limitations.

**Use in this task** — The release reviewer can distinguish a verified fix from an issue still awaiting a repeatable test.

### 15. Testing → DUM

**Skill sequence** — Procedure writing → Troubleshooting documentation.

#### 15.1 Procedure writing

Convert a verified engineering run into instructions an operator can follow.

**Problem it resolves** — Lab notes often assume the reader already knows the correct device, image, and setup.

**Inputs** — Passing test procedure, supported environment, released utility names, and expected output.

**How to apply the skill**

1. Identify prerequisites.
2. Write installation and detection steps in use order.
3. Add one minimal capture example.
4. Verify instructions on a clean supported setup.

**Output** — A DUM procedure with expected results at each point where a user must make a decision.

**Use in this task** — A new operator can identify the card and complete a first capture without the test engineer's lab notes.

#### 15.2 Troubleshooting documentation

Turn verified failure observations into user actions.

**Problem it resolves** — The same visible symptom may require different actions for an absent device and a timed-out operation.

**Inputs** — Known symptoms, diagnostic outputs, confirmed recovery steps, and escalation information.

**How to apply the skill**

1. Start from the symptom.
2. Choose an observable check.
3. Branch on its result.
4. Give the verified action and the evidence to retain if it fails.

**Output** — A DUM troubleshooting entry linking symptoms to checks, actions, and escalation details.

**Use in this task** — For a timeout, the user can follow the documented recovery rule and collect the run details support needs.

### 16. Testing → CMO Release

**Skill sequence** — Configuration baseline verification → Release readiness assessment.

#### 16.1 Configuration baseline verification

Identify exactly which candidate the test evidence covers.

**Problem it resolves** — A rebuild from the same source revision can differ because its configuration or inputs changed.

**Inputs** — Candidate binary and digest, source revision, build configuration, kernel target, FPGA revision, and test run identifiers.

**How to apply the skill**

1. Identify the candidate.
2. Compare binary identity and configuration with the test record.
3. Reconcile discrepancies.
4. List the verified scope.

**Output** — A baseline record connecting the candidate, environment, and evidence.

**Use in this task** — CMO can identify the actual tested module to release and flag a rebuilt module that needs evidence.

#### 16.2 Release readiness assessment

Summarize what passed, what remains open, and what decision the release owner must make.

**Problem it resolves** — A pass count can hide an untested board revision or a defect affecting recovery.

**Inputs** — Baseline record, required test coverage, DL status, known limitations, and project decision criteria.

**How to apply the skill**

1. Match required scope to completed runs.
2. List missing coverage and open issues.
3. Describe user impact.
4. Record the authorized decision and conditions.

**Output** — A release handoff containing the test summary, exclusions, outstanding issues, and decision.

**Use in this task** — The release owner can accept the candidate for the evidenced configurations or request a specific retest.

## Packaging and release notes

### 17. CMO Release → VDD and Bundle Preparation

**Skill sequence** — Release packaging and manifest creation → Installation verification.

#### 17.1 Release packaging and manifest creation

Assemble the exact files that belong to the selected release.

**Problem it resolves** — An old utility or manual can accidentally accompany a newly tested module.

**Inputs** — Approved baseline, artifact list, dependencies, target versions, and distribution layout.

**How to apply the skill**

1. Select the approved files.
2. Arrange them in the bundle.
3. Record identities, versions, and digests.
4. Reconcile every entry with the approved baseline.

**Output** — A release archive, machine-readable or tabular manifest, and corresponding VDD version entries.

**Use in this task** — The packager can show which driver, utility, and documentation belong together for this FPGA image.

#### 17.2 Installation verification

Confirm that the delivered archive works from the recipient's starting point.

**Problem it resolves** — A package can work on a developer's machine because an undeclared dependency is already installed.

**Inputs** — Final archive, manifest, supported clean target, prerequisites, and DUM install procedure.

**How to apply the skill**

1. Start on a clean supported setup.
2. Verify the archive contents.
3. Install using the documented steps.
4. Identify the installed module and run the basic capture check.

**Output** — A package verification record tied to the archive digest, with installed versions and smoke-test result.

**Use in this task** — If a required utility is absent, the packager corrects the bundle and verifies the revised archive before issuing its details.

### 18. VDD and Bundle Preparation → Release Notes (SRN)

**Skill sequence** — Change impact analysis → Release-note authoring.

#### 18.1 Change impact analysis

Determine what users will experience when moving between releases.

**Problem it resolves** — A list of commits can overstate a fix or miss a change in compatibility.

**Inputs** — Previous and current manifests, supported target matrix, issue dispositions, verified fixes, and test evidence.

**How to apply the skill**

1. Compare released versions.
2. Map changed behavior to verified evidence.
3. Identify affected users and configurations.
4. Decide whether they need an upgrade or recovery action.

**Output** — An evidence-backed list of changes, fixes, compatibility changes, and known limitations.

**Use in this task** — The SRN author can state which configurations received the timeout fix and whether applications need to change their retry behavior.

#### 18.2 Release-note authoring

Translate the verified changes into information a recipient can act on.

**Problem it resolves** — An internal note such as “updated capture state handling” leaves the symptom and user impact unclear.

**Inputs** — Change impact list, VDD version entries, final bundle identity, DUM instructions, and verified issue references.

**How to apply the skill**

1. Name the release and targets.
2. Describe each change in user terms.
3. Give required actions and known limitations.
4. Reconcile version and fix claims with the manifest and evidence.

**Output** — The SRN for the released bundle, including affected versions, observable changes, and applicable upgrade instructions.

**Use in this task** — If the evidence supports it, write “A capture can now start after the preceding request times out.” Add the affected versions and cite the verified retest.

## One requirement carried through the workflow

| Stage | Example evidence |
| --- | --- |
| DRS | **DRS-014** defines when capture times out and what state the driver must return to. |
| DDD and FRS | **DDD-006** assigns ownership of capture state. **FRS-009** defines the caller-visible timeout result. |
| FDD and code | **FDD-021** specifies timeout and completion handling. The implementation links to that design item. |
| SRR | Reviewers record the decision about a completion arriving after a timeout. |
| Testing and DL | **TC-014** verifies the timeout result and that a new capture can start. Any failure has logs and a retest record. |
| DUM | The troubleshooting section explains what the timeout means and documents the verified recovery steps. |
| CMO, VDD, and bundle | Release approval identifies the verified candidate. The manifest records its packaged files. |
| SRN | If the timeout behavior changed in this release, the notes describe the change and its effect on users. |

### Worked handoff from a user report to test evidence

Assume the board team confirms a 100 ms timeout for this example. The actual threshold, measurement tolerance, and supported FPGA revisions come from your project's agreed requirements.

| Engineer's question | Example record produced | Who uses it next |
| --- | --- | --- |
| What does the application observe? | “When the card reports no completion, the first request times out and the next start sometimes returns busy.” Record the application trace and board revision. | The requirements engineer asks the application owner what retry behavior is required. |
| What behavior can QA measure? | DRS-014 starts the 100 ms interval when the driver arms capture. On expiry, it reports timeout and permits a fresh request once recovery completes. Record a separate agreed recovery deadline and measurement tolerance. | The FRS author specifies caller-visible outcomes. The architect assigns ownership of recovery. |
| What must the implementation decide? | FDD-021 identifies which path owns the final result. It defines how to retire the previous request and handle its late completion before the next request can consume it. | The developer implements those transitions. The reviewer traces both event orders. |
| What proves the behavior to a user? | TC-014 records the arm time, observed timeout, recovery completion, next request ID, and next result. The tester repeats on the supported candidate and records the binary identity. | CMO links the evidence to the candidate. The SRN author can describe the verified change for the configurations actually tested. |
