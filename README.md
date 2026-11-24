# UI/UX QA skill project

This repository documents a proposed skill for visually testing selected features of a web application. The workflow compares what a user sees and can do in the browser with the supplied acceptance criteria, then reports the results in a spreadsheet with visual evidence.

## Project status

As of 24 November 2026, the browser QA workflow and reporting requirements have been specified. Chrome control, browser screenshots, and window-only MP4 recording with Windows system-output sound were demonstrated on a synthetic test page. The complete workflow, including report generation and portable evidence links, still needs an end-to-end test before it can become an installable skill.

| Start here | Contents |
| --- | --- |
| [Workflow specification](docs/workflow.md) | Inputs, agent preflight, browser interaction, evidence, workbook structure, status rules, and completion conditions |
| [Recording prototype](docs/recording-prototype.md) | Verified capabilities, failed attempts, implementation details, repeatable checks, and remaining validation gaps |

For future skill authors, the workflow specification records agreed behavior. The recording prototype document records what was observed in one test environment and identifies implementation decisions that remain open.
