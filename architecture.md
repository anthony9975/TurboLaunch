# 1. System Overview

TurboLaunch serves as a centralized coordination hub for all range stakeholders. It integrates a dynamic automated intake wizard, real-time collaborative workspaces, and an intelligent validation engine. The platform manages the entire lifecycle of Levels 2 and 3 UDS documentation—from initial PRD and PSP drafting to final OD and OR generation—by providing a unified environment for requirement submission, review, and automated compliance checking.

# 2. DRY (Don't Repeat Yourself) Principle

The core design philosophy of TurboLaunch applies the DRY principle to both the user experience and the underlying software architecture:

- **Data Architecture ("Enter Once, Reference Everywhere"):** The system is designed to eliminate redundant data entry by creating a single source of truth for all mission requirements. Data points captured during the initial intake are intelligently referenced across all subsequent sections and generated documents. This ensures that LSPs and Program Support Managers (PSMs) spend less time on manual transcription and more time on mission engineering, maintaining absolute data consistency.

- **Codebase Architecture:** At the engineering level, the repository strictly avoids code duplication. AI agents and developers must utilize shared, atomic UI components, centralized validation schemas, and reusable utility functions. Any repetitive logic or UI elements must be abstracted into the `/src/components` or `/src/services` directories rather than duplicated across multiple feature modules.

# 3. Application Layers

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend** | React with TypeScript | Optimized for internal environment standards and type safety. |
| **Backend** | Node.js | Efficient handling of asynchronous validation and document generation. |
| **Database** | PostgreSQL | Ensures relational integrity for complex mission requirement mappings. |
| **Testing** | Playwright & Vitest | E2E and unit testing to validate intake branching logic and RBAC. |
| **Environment** | Docker & GitHub Actions | Simulated local environments and automated DevSecOps pipelines. |

# 4. Key Features

- **Dynamic Template Branching:** A "choose-your-own-story" logic engine that dynamically selects the correct document templates and fields based on specific vehicle specifications, removing the need for manual form selection.

- **Guided Intake Wizard:** A step-by-step requirements gathering workflow that standardizes inputs for LSPs, providing inline tooltips and intelligent branching to simplify the UDS submission process.

- **Asset Prediction & Automated Constraint Validation:** Algorithmic recommendation of range assets based on vehicle profiles, coupled with a real-time engine that auto-flags unfulfillable requirements or asset conflicts before submission.

- **Knowledge Base:** A centralized, easily iterable "Wikipedia-style" repository containing range documentation, technical specifications, and onboarding guidelines for all stakeholders.

# 5. Security & Data Handling

The architecture is designed to align with Impact Level 5 (IL5) protocols for its target production state. However, it is critical to clarify that the current prototype architecture is built and tested exclusively using simulated data to ensure security during the development phase.

- **Role-Based Access Control (RBAC):** Strict isolation of mission data based on authenticated user roles (PSM, LSP, RE) to protect CUI, NOFORN, and proprietary information.

- **Simulated Data Policy:** During the prototype phase, no real-world sensitive data is permitted; all platform testing utilizes simulated datasets.

# 6. Project Structure

**Repository Strategy: Monorepo**

The project utilizes a monorepo approach (managed via workspaces) to house both the frontend application and the backend services in a single repository. While the code lives together for developer velocity and shared typing, the frontend and backend remain structurally decoupled to allow for independent scaling and deployment.

**Directory Structure:**

The repository follows a modular design to facilitate clean handoffs and future expansion:

```text
/src/api          # Mock external integration endpoints
/src/components   # Shared, atomic UI components
/src/features     # Intake wizards, RBAC modules, collaboration tools
/src/services     # Validation logic and prediction algorithms
/docs             # Architectural guidelines and tech-handoff notes
/tests            # Unit and E2E testing suites
```

**Cross-Module Guardrails:**

- **No Tightly Coupled Imports:** The frontend must never import backend runtime code, and the backend must never import DOM-dependent frontend code.

- **Shared Logic:** Any data models, validation schemas, or constants needed by both environments must be extracted into the `/packages/shared-types` directory.

# 7. Deployment & Handoff Strategy

The prototype development concludes with a formal Technical Handoff Package (Phase 3), delivering validated requirements and UI/UX designs to the SLD 30 software team for enterprise rollout.

**Target Environments:**

- **Local:** Docker-compose for rapid development and testing.

- **Production (Future):** Government-approved platforms (e.g., Platform One, AWS GovCloud).
