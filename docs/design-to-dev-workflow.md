# AI Design-to-Dev Workflow Blueprint

## 1. Goals
- Keep the **Figma `MT Component Library`** and the **`react-component-library`** codebase aligned as one shared design system.
- Support both **Design-First** and **Dev-First** feature workflows smoothly without blocking either team.
- Eliminate ad-hoc "Figma Inspect Mode" guesswork through a clear handoff gate, shared preview catalog, and AI-ready repo guidance.
- Make it safe and easy for a solo designer (with AI assistance) to maintain component library updates while dev leaders review and approve Pull Requests.

---

## 2. Source of Truth & Scope Decisions
- **Figma is the source of truth:** `MT Component Library` defines all official design tokens (Variables), typography (`Nunito Sans`), brand colors (`#dba111` primary), anatomy, and component states. Existing code mismatches will be updated to match Figma.
- **Product scope:**
  - `Xplorer Dashboard` (`XR Dashboard`) — uses `MT Component Library`.
  - `Xplorer Applications` (`XR Creator Frontend` and `XR Experience`) — uses `MT Component Library`.
  - *Note:* Local/duplicated component pages inside the `Xplorer Applications` Figma file (used by `XR Creator`) are excluded from this library workflow.
- **Component preview catalog:** Keep and expand the existing `showcases/` preview app for now (skipping Storybook in the initial rollout; can be revisited later).
- **Figma tooling:** Stay on **Figma Professional** using **Figma MCP** + a repo-maintained component mapping guide (skipping native Figma Code Connect for now).

---

## 3. Three-Track Workflow Overview

```mermaid
flowchart TB
  subgraph T0["Track 0: Component Library Sync (Ongoing)"]
    F1["Figma MT Component Library\n(Source of Truth)"] --> AI1["Designer + AI edit code\non a draft branch"]
    AI1 --> PR1["GitHub PR + showcases/ preview\n(Dev Leader reviews & merges)"]
    PR1 --> PKG["Published Package Update\n(Installed by Xplorer repos)"]
  end

  subgraph PA["Path A: Design-First"]
    A1["PRD & Flows\n(ClickUp)"] --> A2["Figma Design &\nPrototype"]
    A2 --> A3["Prototype QA"]
    A3 --> A4["Ready for Dev\n(Handoff Gate)"]
    A4 --> A5["Devs build with\nLibrary + showcases/ + AI"]
    A5 --> A6["QA + Designer Audit"]
    A6 --> A7["Approved & Ship"]
  end

  subgraph PB["Path B: Dev-First"]
    B1["Dev builds prototype\nwith AI + Library"] --> B2["Quick Design Check\nand/or Functional QA"]
    B2 --> B3["Capture UI to Figma\n& Designer refines"]
    B3 --> B4["Dev applies UI updates"]
    B4 --> B5["Design Re-Audit + QA"]
    B5 --> B6["Approved & Ship"]
  end

  PKG -.-> A5
  PKG -.-> B1
```

---

## 4. Track 0: Component Library Sync (Designer + AI + Dev Leaders)

How changes safely flow from Figma to `react-component-library` without touching `main` directly:

1. **Finalize in Figma:** Update the component and its spec frame (`Overview`, `Anatomy & Dimensions`, `States`, `Reference`) in `MT Component Library`.
2. **Create a draft branch:** AI creates a dedicated Git branch (e.g., `feat/mt-button-sync`) so `main` stays untouched.
3. **Update code + preview:** AI reads the Figma component and Variables via Figma MCP, updates the React component and tokens, and adds/updates all states in `showcases/`.
4. **Open a Pull Request (PR):**
   - **Designer** visually checks every state in the `showcases/` preview.
   - **Dev Leader** reviews code quality, TypeScript types, and accessibility, then approves and merges.
5. **Release a version:** Bump the package version (e.g., `v0.2.0`) so `Xplorer Dashboard` and `Xplorer Applications` repos can pull the update cleanly.

---

## 5. Path A: Design-First Feature Flow

1. **Plan:** Designer + Stakeholders define PRD, user flows, and user stories in ClickUp.
2. **Design & Prototype:** Designer builds screens and prototypes in Figma using `MT Component Library`.
3. **Prototype QA:** QA validates the prototype against the PRD and user stories.
4. **Handoff Gate (`Ready for Dev` in ClickUp):** Before development starts, verify the ClickUp task includes:
   - [ ] Direct link to the exact Figma frame(s) and prototype
   - [ ] Link to PRD / acceptance criteria
   - [ ] List of `MT Component Library` components used
   - [ ] Any **missing or new components** flagged as linked *Library Request* tasks (so devs don't build one-off duplicates)
   - [ ] Edge cases documented (empty, loading, error, disabled, permissions)
5. **Develop:** Devs build the feature using `react-component-library`, `showcases/`, and AI tools connected to Figma MCP.
6. **Verify & Ship:** QA tests functionality + Designer audits UI against Figma standards → Approved → Merge & Push.

---

## 6. Path B: Dev-First Feature Flow

Designed so developers can explore and build features quickly with AI without waiting on design, while keeping Figma and UI quality in sync:

1. **Build with Library First:** Devs explore/build the feature with AI tools. Product repos include a short AI instruction file requiring AI to import existing components from `react-component-library` before creating custom UI.
2. **Flexible QA / Design Check Order (based on feature size):**
   - *Smaller or straightforward features:* Quick 10–15 min Designer UI sanity check before full QA to avoid double QA cycles.
   - *Larger or experimental features:* Functional QA first to validate the concept, then Designer alignment.
3. **Sync Back to Figma (without manual redrawing):** Use Figma MCP live-page capture to pull the running feature into Figma as editable frames, then Designer refines layout and swaps in official `MT Component Library` components.
4. **UI Polish:** Devs update the UI to match the finalized Figma frames.
5. **Final Verification:** Designer re-audits + QA runs regression testing → Approved → Merge & Push.

---

## 7. ClickUp & GitHub Workflow Setup

### Recommended ClickUp Structure
- **List 1 — Component Library:** One task per component/token sync (links to Figma Spec URL + GitHub PR).
- **List 2 — Product Features:** Tagged `Design-First` or `Dev-First`.

### Suggested Status Pipelines
- **Design-First:** `PRD / Planning` → `In Design` → `Prototype QA` → `Ready for Dev` → `In Dev` → `Design Audit & QA` → `Done`
- **Dev-First:** `Dev Exploration` → `Functional Check` → `Needs Design Alignment` → `UI Polish` → `Final Audit & QA` → `Done`

### ClickUp ↔ GitHub Integration
- Enable ClickUp's native GitHub integration so PRs and branches linked to a ClickUp task ID automatically show live review/merge status inside ClickUp.

---

## 8. Implementation Roadmap

| Phase | Focus | Status |
|---|---|---|
| **Phase 0** | Baseline audit of Figma files + `react-component-library` repo | Done |
| **Phase 1** | Design-to-Dev Workflow Blueprint (this document) | Done |
| **Phase 2** | Connect & sync tools (Figma MCP, ClickUp ↔ GitHub, repo component map) | Next |
| **Phase 3** | Make Design System & Codebase Agent-Ready (tokens, Figma spec template, AI `.md` guides/skills, package exports, `showcases/` updates) | Planned |
| **Phase 4** | End-to-End Pilot (test full workflow on 1–2 components + 1 Xplorer screen) | Planned |
| **Phase 5** | Full Component Build-Out & Ongoing Sync Routine | Planned |
