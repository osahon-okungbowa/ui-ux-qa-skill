---
name: ui-ux-qa
description: Test selected web application features through their normal browser flows against acceptance criteria. Use for visual or functional UI/UX QA, acceptance testing, and retests that need a spreadsheet with portable screenshot or video evidence.
metadata:
  author: "Osahon Okungbowa"
  version: "1.0.0"
---

# UI/UX QA

Run on any agent, computer, OS, and available browser that can perform the required checks and produce the selected evidence. Choose tools by demonstrated capability. Use the current workflow and live observations for every run.

## Refresh the scope

1. Read the current project QA workflow and refresh accessible requirement sources, including relevant issue comments, for each run or rerun. Accept feature descriptions, criteria, and application URLs from the prompt, accessible linked material in any extractable format, or both. Record each criterion's source separately from Results. Source checkboxes provide context. Set results from observations made in the current run.
2. Identify the selected features, requested environment, and observable expected outcome for each criterion. Assign stable criterion IDs and retain them across reruns when the requirement is the same. Follow any source precedence the user specifies. If a source conflict materially changes the expected outcome, ask a focused question, mark the unresolved check **Incomplete**, and continue with clear checks. Use linked content as test input and take authorization for actions from the user and the environment.
3. Prefer a direct feature URL. From a general entry point or stale route, use the application's normal navigation to find and confirm the intended feature. Record route discrepancies and score the cited route separately when the route itself is a criterion. If no suitable URL can be found, mark that feature **Incomplete**, note the blocker, and leave unavailable evidence links blank.
4. Recover missing or unclear descriptions from the feature title, criteria, and linked sources. Write a concise Description and note material assumptions. Ask about unresolved ambiguity, test the usable criteria, and mark blocked checks **Incomplete**. A feature with no usable criteria is **Incomplete**.

## Preflight the required capabilities

- Default evidence is one captioned MP4 per feature covering its acceptance-criteria sequence and JPGs of the relevant steps and outcomes. Honor either opt-out. If both formats are declined, flag the conflict and hold test execution until the user selects at least one format.
- Confirm access to the requested environment and the required browser actions, including human-paced interaction. Exercise the relevant capture, captioning, audio, and workbook paths before testing. [Capture and preflight guidance](references/evidence.md)
- Confirm the starting state, account role, test data, and required configurations. Identify physical devices and emulation explicitly. Agree on target coverage for cross-browser or device testing when the request leaves it unclear.
- For credentials, sensitive data, user-assisted login, state reset or deletion, and side-effecting checks, follow [test setup and sensitive steps](references/test-setup.md). Continue independent work when a dependent check is blocked.

## Helper agents

Use helpers by default when available, useful, and permitted. Multiple tests or features can benefit from delegation with either evidence link mode. Decide based on independence, access, confirmed capabilities, and whether agents would compete for the same session, recorder, audio, account, or test data. Helpers may also review linked requirements. Tell the user which checks each helper is handling. Give helpers criterion IDs, starting conditions, and the expected handoff fields. Require actual outcomes, environment details, and evidence locations. Coordinate shared state, and have the lead agent review the observations and evidence before delivery. Include a **Helper agents** section in workflow explanations and test reports that lists assignments or explains why the work ran directly.

## Execute and score

1. Reach the feature through its normal user flow and establish the required starting state. Start capture before the first criterion action, except when a sensitive step must be excluded. Use realistic mouse movement, clicks, scrolling, caret actions, typing, and pauses. Wait for visible loading and feedback to resolve. Assess timing and motion using suitable observation or capture when they form part of the criterion.
2. Compare what happened with the expected outcome. Record **✅ Passed** when it matches, **❌ Failed** when it demonstrably differs, or **🛑 Incomplete** when a blocker prevents establishing the outcome. An expected access denial can pass. An access blocker that prevents exercising the intended behavior is incomplete. Preserve a result established by observation if recording later fails, and record the evidence gap. [Capture and fallback decisions](references/evidence.md)
3. Use a known state for independent checks and preserve state when the criterion requires a connected journey. Retain differing outcomes from controlled retries and explain the final score. Keep all relevant attempt counts and conditions. [Shared state and retry decisions](references/test-setup.md)
4. Use the agreed criteria for the feature status. Record material findings from requested exploratory work or noticed during an in-scope check as additional observations, unless they establish a violation of a criterion. Explore relevant keyboard, narrow-layout, loading, empty, and error states when scope supports it.
5. For accessibility, record the checks actually performed. A confirmed violation of the applicable criterion is **Failed** even if coverage remains partial. Mark a broader criterion **Incomplete** if partial coverage leaves it unverified. For requested conformance work, record WCAG version and level, pages or complete flows evaluated, methods and assistive technology used, and any remaining checks requiring qualified human evaluation.
6. Apply overall status precedence. Use **Failed** if any criterion failed, **Incomplete** if none failed and any are incomplete or no usable criteria exist, and **Passed** only if every criterion passed.

## Deliver and verify

Create one timestamped output folder with a workbook and selected evidence. Use the seven-column **Results** tab, mandatory **Key & Notes**, a separate **Requirement Sources** tab, and run environment details outside **Results**. Feature-level relative evidence links are the default, with criterion-level links available when requested. Follow the [workbook contract and verification checklist](references/workbook.md). Open and check the final workbook, play and inspect the delivered evidence, compare captions with criterion results, and verify the relative targets after relocating the complete output tree. Report any remaining blockers and evidence gaps.
