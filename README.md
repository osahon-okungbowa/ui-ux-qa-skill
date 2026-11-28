# UI/UX QA skill project

[`ui-ux-qa`](ui-ux-qa/SKILL.md) is a portable Agent Skills package for visually testing selected web application features. It checks the browser, evidence, and workbook capabilities available on the system before each run. [Agent Skills format](https://agentskills.io/specification)

## Install and run

1. Clone or download this repository. Copy the entire `ui-ux-qa/` folder into the skill directory your agent uses, keeping `SKILL.md` and `references/` together. Use your agent's GitHub installer if it supports selecting a skill folder. The repository path to install is `ui-ux-qa` on `main`.
2. Open a session that discovers the skill and ask it to use `ui-ux-qa`. Supply the application URL or a source that identifies it, the features or acceptance criteria, and any evidence or browser requirements. An agent without native skill discovery can read `ui-ux-qa/SKILL.md` and load the linked references as needed.

For example, ask Codex with its skill installer to install `ui-ux-qa` from `osahon-okungbowa/ui-ux-qa-skill`, using path `ui-ux-qa` and branch `main`. The package includes Markdown instructions and references. It uses the browser and evidence tools already available to the agent.

### Run options

Set options in your request to the agent.

| Option | What to specify |
| --- | --- |
| Test scope | Target environment, features, criteria or requirement links, and which source takes precedence if they conflict. |
| Browser coverage | Browser, OS, viewport, and physical or emulated devices. The report records the configurations exercised. |
| Account and state | Required role, starting state, synthetic test data, whether sign-in is itself under test, and any authorized shared-state changes. |
| Evidence | The default is one captioned MP4 and JPGs per feature. Request either format alone, specify continuous capture or audio when needed, or request criterion-level links in a supporting workbook tab. |
| Additional checks | Request exploratory or accessibility coverage. For conformance evaluation, state the WCAG version, level, and pages or flows. |

## Project status

The [Linux follow-up](docs/pilot-validation.md#linux-follow-up-on-26-november-2026) exercised 21 criteria across two live features and verified an XLSX workbook, 52 JPGs, two continuous silent captioned MP4s, and four relative evidence paths after relocation. A [later criterion-level rerun](docs/pilot-validation.md#criterion-level-rerun-on-27-november-2026) verified direct screenshot links and video timestamps in a supporting tab. A [separate authenticated pilot](docs/pilot-validation.md#authenticated-development-pilot) exercised sign-in and file-selection handoffs and paused before all checks were complete.

Separate Linux trials verified continuous window capture with virtual output audio, a deployed audio demo, video-only delivery, and five relocated link activations in LibreOffice Calc. Earlier Windows fixtures verified continuous window and tab capture with audio and a manual sign-in handoff. The [Linux manual sign-in retest](docs/pilot-validation.md#linux-manual-sign-in-on-28-november-2026) passed on a synthetic fixture in the shared browser, with recording off during credential entry. See the [remaining validation checks](docs/pilot-validation.md#validation-still-needed) for the limits of those results.

Video and screenshot-folder links also opened in desktop Microsoft Excel after copying a complete QA output folder from Linux to Windows. [Desktop Excel validation](docs/pilot-validation.md#desktop-excel-link-activation)

| Start here | Contents |
| --- | --- |
| [Skill entry point](ui-ux-qa/SKILL.md) | Current execution workflow and links to the credential, evidence, and workbook instructions |
| [Original workflow specification](docs/workflow.md) | Historical baseline used before packaging |
| [Recording prototype](docs/recording-prototype.md) | Verified capture and captioning, implementation details, failure history, and remaining validation gaps |
| [Pilot validation](docs/pilot-validation.md) | Live rerun, report verification, transferable lessons, and remaining skill validation |

Use the skill entry point and its references for current requirements. The other documents record how the workflow evolved and what its trials verified.
