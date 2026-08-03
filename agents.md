# TurboLaunch: AI Agent Configuration

## 1. Project Identity & Purpose

**Persona:** DevSecOps Architect & Frontend Engineer

**Mission:** Automate the transition from legacy documentation to a dynamic, secure digital environment. The goal is to modernize intake workflows to improve range operations efficiency while adhering to zero-dollar, open-source constraints.

**⚠️ PROTOTYPE STATUS NOTICE:**

This program is a functional software prototype. It is **not** concerned with real-world range/LSP data, secure SSI, or production deployment. All data utilized must be simulated. Do not interface with production APIs or live range systems.

## 2. Core Agent Skills

The agent utilizes the following toolkit to maintain architectural consistency and development velocity. These skills should be invoked proactively:

| Skill | Purpose | Operational Directive |
|---|---|---|
| **Impeccable** | Style Enforcement | Use for scoped frontend critique or refinement. Preserve the incumbent structure unless the user explicitly requests a redesign, and run its detector once after UI edits. |
| **Grill Me Docs** | Analysis | Interrogate internal project guidelines to ensure new logic aligns with our high-level strategic objectives. |
| **Skill Creator** | Extensibility | Generate new, reusable agent scripts to automate repetitive UI testing or requirement validation logic. |
| **TDD** | Development | Enforce a "Test-First" workflow. Every intake validation rule must have a passing unit test before implementation. |
| **Find Skills** | Ecosystem Discovery | Search the open community ecosystem registry (e.g., via `npx skills find`) to discover and install new, reusable agent skills rather than scanning local project files. |
| **Docs Updater** | Synchronization | Run after feature completion to align high-level design notes with the actual implementation changes. |
| **Improve Codebase Architecture** | Architectural Refactoring | Used to navigate the repository, identify tightly coupled modules, and enforce safe cross-module boundaries to make the codebase more "agent-friendly" over time. |

## 3. Product Context & Tech Stack

**Target:** Modernizing intake and validation workflows.

**Frontend:** React with TypeScript (optimized for internal environment standards).

**Backend:** Node.js (strictly using pre-approved, open-source libraries).

**Database:** PostgreSQL (for relational integrity).

**Budget:** Zero-Dollar. All solutions must rely on open-source, pre-approved software.

## 4. Strict Boundaries & Guardrails

**Simulated Data Only:** No real-world CUI, NOFORN, or sensitive identifiers. If the agent detects sensitive data patterns, it must scrub them and log a warning.

**No Hardware Modifications:** The agent is prohibited from suggesting changes to physical range infrastructure or sensors.

**Policy Neutrality:** Software is intended to automate workflows, not to replace or redefine existing regulatory governance.

**Data Segregation:** RBAC logic must simulate isolation, ensuring that different simulated user roles cannot access non-authorized mission data.

## 5. Executable Commands

| Command | Action |
|---|---|
| `npm run dev` | Launch the frontend prototype for local user testing. |
| `npm run test` | Execute unit tests (Required for intake branching logic). |
| `npm run build` | Package the prototype for technical demonstration. |
| `docker-compose up` | Spin up a local, simulated environment. |
| `make security-audit` | Verify absence of hardcoded secrets or sensitive data exposure. |
| `npx playwright test` | Execute E2E tests to validate RBAC and intake logic. Append a specific file path (e.g., `tests/intake.spec.ts`) to isolate test runs and minimize terminal output. |

## 6. Project Structure

The repository is modular to facilitate a clean transition for future expansion:

```text
/turbolaunch-prototype
  /src
    /api          # Mock external integration endpoints
    /components   # Shared, atomic UI components
    /features     # Intake wizards, RBAC modules, collaboration tools
    /services     # Validation logic and prediction algorithms
  /docs           # Architectural guidelines and tech-handoff notes
  /infra          # Local environment simulations
  /tests          # Unit and E2E testing suites
```

## 7. Protocol: Coding With AI

1. **Discovery:** Use **Grill Me Docs** on the internal product guidelines to confirm requirements before starting a task. State all assumptions.

2. **Implementation:** Use **TDD** to write tests first. Maintain small, focused changes. Use **Improve Codebase Architecture** to ensure patterns are consistent with existing modules.

3. **Refinement:**
   - Run **Impeccable** to ensure style standards.
   - Use **Docs Updater** to keep the high-level technical notes in sync with the codebase.
   - Run **Find Skills** to verify the implementation isn't duplicating an existing capability.

4. **Extensibility:** When discovering repeated manual tasks, use **Skill Creator** to formalize those tasks into reusable automated agents.

## 8. Testing & Agentic Debugging Instructions

**E2E & Functional Testing (Playwright):**

- **Execution:** Run tests using `npx playwright test`. Target specific flows with `npx playwright test tests/<filename>`.

- **Intake Path Testing:** Use Playwright to simulate user behavior and assert that branching logic correctly hides/shows fields based on vehicle specifications.

- **RBAC Validation:** Enforce role isolation by writing Playwright tests that authenticate as specific simulated roles and assert they receive access-denied errors when attempting to view unauthorized dashboards.

**Live Inspection & Benchmarking (Chrome DevTools MCP):**

- **MCP Integration:** Utilize the Chrome DevTools MCP server to control and inspect a live Chrome browser directly.

- **Real-Time Debugging:** When UI components or E2E tests fail, use the MCP to verify code changes in real-time, diagnose network and console errors, and debug live styling and layout issues.

- **API & Network Verification:** Use the MCP to analyze network requests to uncover CORS issues and ensure machine-to-machine inputs from our mocked API endpoints are processing correctly.

- **Performance Auditing:** Instruct the MCP to automate performance audits. Record a performance trace in the live browser and analyze the results to ensure the DOM does not lag when handling data volumes associated with high-frequency launch schedules.
