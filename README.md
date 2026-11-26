# UI/UX QA skill project

[`ui-ux-qa`](ui-ux-qa/SKILL.md) is a portable Agent Skills package for visually testing selected web application features. It checks the browser, evidence, and workbook capabilities available on the system before each run. [Agent Skills format](https://agentskills.io/specification)

## Install and run

1. Clone or download this repository. Copy the entire `ui-ux-qa/` folder into the skill directory your agent uses, keeping `SKILL.md` and `references/` together. Use your agent's GitHub installer if it supports selecting a skill folder. The repository path to install is `ui-ux-qa` on `main`.
2. Open a session that discovers the skill and ask it to use `ui-ux-qa`. Supply the application URL or a source that identifies it, the features or acceptance criteria, and any evidence or browser requirements. An agent without native skill discovery can read `ui-ux-qa/SKILL.md` and load the linked references as needed.

For example, ask Codex with its skill installer to install `ui-ux-qa` from `osahon-okungbowa/ui-ux-qa-skill`, using path `ui-ux-qa` and branch `main`. The package includes Markdown instructions and references. It uses the browser and evidence tools already available to the agent.

## Project status

The packaged skill was used for a live rerun covering 21 criteria across two features. The run verified the workbook, all four relative evidence targets after relocation, 63 JPGs, and 42 captions across two silent MP4s assembled from sampled browser captures. Separate Windows fixtures verified continuous window recording with system-output sound, tab recording with audio through navigation, and a user-assisted sign-in. Continuous capture with audio on a deployed application, non-Windows execution, and clicking the relocated evidence links in Excel remain open.

| Start here | Contents |
| --- | --- |
| [Skill entry point](ui-ux-qa/SKILL.md) | Current execution workflow and links to the credential, evidence, and workbook instructions |
| [Original workflow specification](docs/workflow.md) | Historical baseline used before packaging |
| [Recording prototype](docs/recording-prototype.md) | Verified capture and captioning, implementation details, failure history, and remaining validation gaps |
| [Pilot validation](docs/pilot-validation.md) | Live rerun, report verification, transferable lessons, and remaining skill validation |

Use the skill entry point and its references for current requirements. The other documents record how the workflow evolved and what its trials verified.
