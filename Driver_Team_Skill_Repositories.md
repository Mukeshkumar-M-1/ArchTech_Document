# GitHub repositories for the driver team

50 repositories mapped to the 20 team skills and 17 numbered handoffs in **Driver Team Skills.zip**. Start with the skill index when choosing a tool, or use the handoff table when preparing a deliverable.

**Eight repositories supply Claude Code or compatible agent skills.** The other 42 supply engineering tools, test frameworks or implementation examples. Read the repository notes before choosing one. A public reference can help implement the workflow. Product register values, template contents, approval authority and release criteria come from your controlled project inputs.

## Team skill index

| ID | Skill from the ZIP | Relevant repositories |
| --- | --- | --- |
| 1 | Document writing Skill – DRS, DDD, FRS, FDD, DUM, SRN | [anthropics/skills](https://github.com/anthropics/skills) · [sphinx-doc/sphinx](https://github.com/sphinx-doc/sphinx) · [doxygen/doxygen](https://github.com/doxygen/doxygen) |
| 2 | Domain Specific Skill – Driver | [rovinax/embedded-skills](https://github.com/rovinax/embedded-skills) · [torvalds/linux](https://github.com/torvalds/linux) · [microsoft/Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples) · [analogdevicesinc/no-OS](https://github.com/analogdevicesinc/no-OS) |
| 3 | Code Review Skill | [cppcheck-opensource/cppcheck](https://github.com/cppcheck-opensource/cppcheck) · [llvm/llvm-project](https://github.com/llvm/llvm-project) · [obra/superpowers](https://github.com/obra/superpowers) |
| 4 | Code Base Structure Skills | [torvalds/linux](https://github.com/torvalds/linux) · [microsoft/Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples) · [bootlin/buildroot-external-st](https://github.com/bootlin/buildroot-external-st) |
| 5 | Requirement Analysis Skill | [mattpocock/skills](https://github.com/mattpocock/skills) · [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) |
| 6 | Question Asker Skill | [mattpocock/skills](https://github.com/mattpocock/skills) · [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) |
| 7 | Driver Build & Deployment Skill | [tzussman/kernel-dev-skill](https://github.com/tzussman/kernel-dev-skill) · [buildroot/buildroot](https://github.com/buildroot/buildroot) · [bootlin/buildroot-external-st](https://github.com/bootlin/buildroot-external-st) |
| 8 | Tools Knowledge Skill | [tzussman/kernel-dev-skill](https://github.com/tzussman/kernel-dev-skill) · [microsoft/Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples) · [microsoft/WinDbg-Samples](https://github.com/microsoft/WinDbg-Samples) |
| 9 | Traceability Management Skill | [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) · [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) |
| 10 | Instrument Knowledge Skill | [pyvisa/pyvisa](https://github.com/pyvisa/pyvisa) · [pyvisa/pyvisa-sim](https://github.com/pyvisa/pyvisa-sim) · [sigrokproject/libsigrok](https://github.com/sigrokproject/libsigrok) |
| 11 | Communication Interface Knowledge Skill | [analogdevicesinc/linux](https://github.com/analogdevicesinc/linux) · [analogdevicesinc/no-OS](https://github.com/analogdevicesinc/no-OS) · [raspberrypi/pico-examples](https://github.com/raspberrypi/pico-examples) · [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr) |
| 12 | Application interaction Skill | [torvalds/linux](https://github.com/torvalds/linux) · [microsoft/Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples) · [analogdevicesinc/pyadi-iio](https://github.com/analogdevicesinc/pyadi-iio) |
| 13 | FPGA interaction Skill | [analogdevicesinc/hdl](https://github.com/analogdevicesinc/hdl) · [SystemRDL/PeakRDL](https://github.com/SystemRDL/PeakRDL) · [cocotb/cocotb](https://github.com/cocotb/cocotb) · [verilator/verilator](https://github.com/verilator/verilator) |
| 14 | Planner Skill | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) · [opf/openproject](https://github.com/opf/openproject) |
| 15 | Hardware Knowledge Skill | [KiCad/kicad-source-mirror](https://github.com/KiCad/kicad-source-mirror) · [u-boot/u-boot](https://github.com/u-boot/u-boot) · [qualcomm-linux/qcom-linux-skills](https://github.com/qualcomm-linux/qcom-linux-skills) |
| 16 | Check List Skill | [anthropics/skills](https://github.com/anthropics/skills) · [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) |
| 17 | Test Case Writing Skill | [pytest-dev/pytest](https://github.com/pytest-dev/pytest) · [ThrowTheSwitch/Unity](https://github.com/ThrowTheSwitch/Unity) · [google/googletest](https://github.com/google/googletest) |
| 18 | Project Management Skill | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) · [opf/openproject](https://github.com/opf/openproject) |
| 19 | Kernel Debugging Skill | [intel/linux-kernel-oops](https://github.com/intel/linux-kernel-oops) · [microsoft/WinDbg-Samples](https://github.com/microsoft/WinDbg-Samples) · [obra/superpowers](https://github.com/obra/superpowers) |
| 20 | Calculator Skill | [sympy/sympy](https://github.com/sympy/sympy) · [hgrecco/pint](https://github.com/hgrecco/pint) |

## Driver Team to SRN handoffs

| Handoff | Skills used in the source guide | Application and deliverable | Repositories |
| --- | --- | --- | --- |
| 01. Driver Team → DRS | Requirement Gathering → Analysis Hardware Interface → Writing acceptance criteria. | Turn IWO, HRS, SyRS and the revisioned RDT/PSQ into TP17 requirement IDs, measurable acceptance limits and a list of questions for the FPGA owner. | [mattpocock/skills](https://github.com/mattpocock/skills) · [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) · [SystemRDL/PeakRDL](https://github.com/SystemRDL/PeakRDL) |
| 02. DRS → DDD | Designing the driver architecture → Modeling the resource lifecycle. | Use approved DRS IDs and the register map to build the TP18 design. Record resource ownership from probe through removal and link every design decision back to its requirement. | [rovinax/embedded-skills](https://github.com/rovinax/embedded-skills) · [plantuml/plantuml](https://github.com/plantuml/plantuml) · [torvalds/linux](https://github.com/torvalds/linux) |
| 03. DDD → FRS | Matching the interfaces → Walking the state transitions. Retained from the former DRS → FRS handoff: Breaking the requirement into functions → Specifying the behavior. | Translate the caller-visible operations in the DDD into FRS rows covering preconditions, successful completion, timeout and invalid input. | [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) · [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) · [analogdevicesinc/pyadi-iio](https://github.com/analogdevicesinc/pyadi-iio) |
| 04. FRS → FDD | Designing the sequence → Designing the concurrency. | For each FRS operation draw the process, interrupt and worker contexts. Specify who owns the lock, when the caller wakes and how reset invalidates pending work. | [plantuml/plantuml](https://github.com/plantuml/plantuml) · [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) · [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) |
| 05. DDD → Code | Building the kernel module → Managing resources in C. | Build the Linux module or Windows driver against its declared target. Keep source revision, configuration and an error-path resource cleanup review. | [tzussman/kernel-dev-skill](https://github.com/tzussman/kernel-dev-skill) · [torvalds/linux](https://github.com/torvalds/linux) · [microsoft/Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples) |
| 06. FDD → Code | Writing register-level code → Implementing the driver API → Implementing the concurrent state machine. | Implement the reviewed register access sequence and public API. Assert the order of reads, writes and error returns using a mock bus. | [rovinax/embedded-skills](https://github.com/rovinax/embedded-skills) · [SystemRDL/PeakRDL](https://github.com/SystemRDL/PeakRDL) · [ThrowTheSwitch/Unity](https://github.com/ThrowTheSwitch/Unity) |
| 07. DRS → SRR | Reviewing requirement quality → Checking feasibility. | Walk each DRS row against hardware evidence. Record ambiguous limits, an owner and the evidence required for closure. | [mattpocock/skills](https://github.com/mattpocock/skills) · [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) · [opf/openproject](https://github.com/opf/openproject) |
| 08. DDD → SRR | Walking through the architecture → Analyzing the design trade-offs. | Review resource lifetimes and alternative designs against the DDD. Record the trade-off, decision owner and revised design reference. | [rovinax/embedded-skills](https://github.com/rovinax/embedded-skills) · [plantuml/plantuml](https://github.com/plantuml/plantuml) · [opf/openproject](https://github.com/opf/openproject) |
| 09. FRS → SRR | Checking requirement coverage → Validating the caller scenarios. | Join FRS rows to parent requirements and representative caller scenarios. Investigate missing parents and unsupported caller behaviour. | [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) · [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) · [analogdevicesinc/pyadi-iio](https://github.com/analogdevicesinc/pyadi-iio) |
| 10. FDD → SRR | Reviewing the execution contexts → Walking through the concurrency. | Walk completion racing with timeout or removal. Record execution context, locking assumptions and reviewer disposition. | [plantuml/plantuml](https://github.com/plantuml/plantuml) · [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) · [torvalds/linux](https://github.com/torvalds/linux) |
| 11. Code → SRR | Reviewing the source code → Confirming the findings are fixed. | Review the actual revision and build configuration. Link each finding to a patch, rerun result and independent closure decision. | [cppcheck-opensource/cppcheck](https://github.com/cppcheck-opensource/cppcheck) · [llvm/llvm-project](https://github.com/llvm/llvm-project) · [obra/superpowers](https://github.com/obra/superpowers) |
| 12. Code → Testing | Designing the tests → Bringing up the board and recording the setup → Running the tests and matching the logs. | Tie each test to a requirement and record board, FPGA, instrument range, build identity, expected result and timestamped logs. | [labgrid-project/labgrid](https://github.com/labgrid-project/labgrid) · [pytest-dev/pytest](https://github.com/pytest-dev/pytest) · [pyvisa/pyvisa](https://github.com/pyvisa/pyvisa) · [sigrokproject/libsigrok](https://github.com/sigrokproject/libsigrok) |
| 13. Testing → DL | Reporting the defect → Triaging the defect and retesting. | Create a defect record from the failing case and log. Record expected versus observed behaviour, affected revisions and the same test on the fix. | [obra/superpowers](https://github.com/obra/superpowers) · [intel/linux-kernel-oops](https://github.com/intel/linux-kernel-oops) · [opf/openproject](https://github.com/opf/openproject) |
| 14. Testing → DUM | Writing the procedure → Writing the troubleshooting guide. | Turn a passed test into an operator procedure. Include prerequisites, command or API call, observable result and recovery steps verified on the target. | [sphinx-doc/sphinx](https://github.com/sphinx-doc/sphinx) · [doxygen/doxygen](https://github.com/doxygen/doxygen) · [analogdevicesinc/pyadi-iio](https://github.com/analogdevicesinc/pyadi-iio) |
| 15. Testing → CMO Release | Verifying the tested build → Assessing release readiness. | Match the tested binary digest to the release candidate. Collect test evidence, known defects and the named approver’s decision. | [tzussman/kernel-dev-skill](https://github.com/tzussman/kernel-dev-skill) · [kernelci/kernelci-core](https://github.com/kernelci/kernelci-core) · [in-toto/in-toto](https://github.com/in-toto/in-toto) · [slsa-framework/slsa-verifier](https://github.com/slsa-framework/slsa-verifier) |
| 16. CMO Release → VDD and Bundle Preparation | Packaging the release and building the manifest → Verifying the installation. | Record files, versions, hashes and install order in the VDD bundle. Reinstall on a clean supported target and retain the smoke-test evidence. | [anchore/syft](https://github.com/anchore/syft) · [in-toto/in-toto](https://github.com/in-toto/in-toto) · [buildroot/buildroot](https://github.com/buildroot/buildroot) |
| 17. VDD and Bundle Preparation → Release Notes (SRN) | Analyzing the change impact → Writing the release notes. | Compare the approved bundle to its predecessor. Write the SRN with affected boards, observable changes, known issues and upgrade instructions. | [twisted/towncrier](https://github.com/twisted/towncrier) · [sphinx-doc/sphinx](https://github.com/sphinx-doc/sphinx) · [opf/openproject](https://github.com/opf/openproject) |

## Claude Code and agent skill repositories

| Repository | How to apply it to driver work |
| --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) | Use skill-creator to encode TP17 section checks and evaluate the skill against an incomplete DRS. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Use grill-with-docs to collect unanswered questions about board revision, FPGA image and OS target. |
| [obra/superpowers](https://github.com/obra/superpowers) | Use systematic-debugging to link a failing capture to a reproducible cause and retest. |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | Record open hardware questions, owners and evidence across a long bring-up session. |
| [rovinax/embedded-skills](https://github.com/rovinax/embedded-skills) | Use embedded-driver-design to separate bus operations from register policy and provide a mockable interface. |
| [tzussman/kernel-dev-skill](https://github.com/tzussman/kernel-dev-skill) | Use kernel-build to capture the compiler, configuration and source revision of a Linux test build. |
| [intel/linux-kernel-oops](https://github.com/intel/linux-kernel-oops) | Analyse a captured x86 kernel oops and distinguish the fault site from the suspected cause. |
| [qualcomm-linux/qcom-linux-skills](https://github.com/qualcomm-linux/qcom-linux-skills) | Use boot validation on a supported Qualcomm target to document serial milestones and image identity. |

## Engineering tools and reference implementations

| Repository | How to apply it to driver work |
| --- | --- |
| [strictdoc-project/strictdoc](https://github.com/strictdoc-project/strictdoc) | Model each DRS requirement with an ID and link it to upstream requirements and verification evidence. |
| [useblocks/sphinx-needs](https://github.com/useblocks/sphinx-needs) | Generate tables of linked requirements, design items and tests. Investigate missing links at review. |
| [plantuml/plantuml](https://github.com/plantuml/plantuml) | Draw a sequence diagram for start, completion, timeout and cleanup with explicit execution contexts. |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | Keep the driver state diagram in the FDD alongside the transition conditions reviewers must check. |
| [torvalds/linux](https://github.com/torvalds/linux) | Compare probe, error unwind and removal in the closest in-tree driver. Match the product kernel revision. |
| [microsoft/Windows-driver-samples](https://github.com/microsoft/Windows-driver-samples) | Find a WDK sample for the matching device class and trace its request handling and build layout. |
| [microsoft/WinDbg-Samples](https://github.com/microsoft/WinDbg-Samples) | Study debugger extension examples when defining the information a Windows crash triage session must collect. |
| [analogdevicesinc/hdl](https://github.com/analogdevicesinc/hdl) | Trace a reference peripheral from its register interface to the corresponding HDL block. |
| [analogdevicesinc/linux](https://github.com/analogdevicesinc/linux) | Compare an FPGA-facing Linux driver with the corresponding Analog Devices HDL revision. |
| [analogdevicesinc/no-OS](https://github.com/analogdevicesinc/no-OS) | Compare SPI initialization and device access in a bare-metal reference driver with the RTOS or Linux design. |
| [linux-test-project/ltp](https://github.com/linux-test-project/ltp) | Select OS regression tests that exercise the Linux interfaces used by the driver. |
| [labgrid-project/labgrid](https://github.com/labgrid-project/labgrid) | Describe a board, serial console and power controller as a repeatable hardware test environment. |
| [kernelci/kernelci-core](https://github.com/kernelci/kernelci-core) | Study how to identify kernel builds, schedule tests and retain results per target. |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | Parameterize host-side tests by board revision, timeout value and expected return code. |
| [pyvisa/pyvisa](https://github.com/pyvisa/pyvisa) | Record the instrument identity and settings used to generate the stimulus in a bench test. |
| [pyvisa/pyvisa-sim](https://github.com/pyvisa/pyvisa-sim) | Test the instrument-control procedure with a simulated instrument before bench time. |
| [sigrokproject/libsigrok](https://github.com/sigrokproject/libsigrok) | Capture bus or logic signals using a supported instrument and align the trace with the driver log. |
| [raspberrypi/pico-examples](https://github.com/raspberrypi/pico-examples) | Study small UART, SPI and I2C examples to isolate a bus transaction on a supported Pico. |
| [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr) | Compare RTOS device initialization, driver API conventions and test structure with the proposed design. |
| [SystemRDL/PeakRDL](https://github.com/SystemRDL/PeakRDL) | Explore generating register artifacts from a reviewed SystemRDL description. Record RDT revision and access semantics. |
| [KiCad/kicad-source-mirror](https://github.com/KiCad/kicad-source-mirror) | Use KiCad on available board design files to trace a pin, connector or net back to the schematic. |
| [sympy/sympy](https://github.com/sympy/sympy) | Derive divisor and timing equations and check the results against numeric corner cases. |
| [hgrecco/pint](https://github.com/hgrecco/pint) | Calculate a timeout using explicit units and catch milliseconds versus microseconds errors. |
| [cppcheck-opensource/cppcheck](https://github.com/cppcheck-opensource/cppcheck) | Review static analysis findings on the target configuration and record each disposition in the SRR. |
| [llvm/llvm-project](https://github.com/llvm/llvm-project) | Use Clang diagnostics and clang-tidy checks as evidence for the applicable coding rules. |
| [ThrowTheSwitch/Unity](https://github.com/ThrowTheSwitch/Unity) | Write small C unit tests for status decoding, invalid parameters and timeout recovery. |
| [gcovr/gcovr](https://github.com/gcovr/gcovr) | Produce a coverage report for a host-instrumented test build and explain untested recovery branches. |
| [sphinx-doc/sphinx](https://github.com/sphinx-doc/sphinx) | Build a versioned driver user manual with installation, invocation and troubleshooting procedures. |
| [doxygen/doxygen](https://github.com/doxygen/doxygen) | Generate an API reference from headers and compare parameter, return and error documentation with the FRS. |
| [anchore/syft](https://github.com/anchore/syft) | Generate an SBOM for supported package types and attach it to the release alongside the file hash manifest. |
| [in-toto/in-toto](https://github.com/in-toto/in-toto) | Record release steps and artifact identities so the tested binary can be matched to the packaged binary. |
| [twisted/towncrier](https://github.com/twisted/towncrier) | Assemble reviewed change fragments into release notes with fixes, user impact and compatibility changes. |
| [opf/openproject](https://github.com/opf/openproject) | Track handoff owners, unresolved observations, risk and review dates. |
| [analogdevicesinc/pyadi-iio](https://github.com/analogdevicesinc/pyadi-iio) | Use a supported device’s Python interface as a caller example and compare a user operation with the Linux driver path. |
| [cocotb/cocotb](https://github.com/cocotb/cocotb) | Exercise register and interrupt sequences in a simulated HDL testbench before board availability. |
| [verilator/verilator](https://github.com/verilator/verilator) | Simulate a compatible RTL model to check reset and completion timing assumptions. |
| [buildroot/buildroot](https://github.com/buildroot/buildroot) | Rebuild a target filesystem with the driver and utilities and verify the installed contents against the manifest. |
| [u-boot/u-boot](https://github.com/u-boot/u-boot) | Study board boot flows to distinguish a bootloader configuration issue from a driver probe failure. |
| [google/googletest](https://github.com/google/googletest) | Use GoogleTest and mocks for a C++ host wrapper around a driver API. |
| [slsa-framework/slsa-verifier](https://github.com/slsa-framework/slsa-verifier) | Verify supported build provenance when the release pipeline supplies a compatible attestation. |
| [quarto-dev/quarto-cli](https://github.com/quarto-dev/quarto-cli) | Render an engineering report containing test results, timing calculations and supporting plots. |
| [bootlin/buildroot-external-st](https://github.com/bootlin/buildroot-external-st) | Study an external Buildroot tree as a reference for keeping board-specific build configuration outside the core tree. |

## Limits of the matches

The interface examples cover common buses. MIL-STD-1553B behaviour, RS-422/485 electrical limits, LVDS timing and product-specific PCIe register layouts require the applicable device and board documentation. Likewise, static-analysis findings support code review; MISRA compliance needs the project’s adopted rule set, tool configuration and deviation records.

Repository pages were checked on 17 December 2026. These mappings describe proposed uses. Installation, hardware compatibility and operation on your target are untested.
