# UI/UX QA skill project

This repository documents a proposed skill for visually testing selected features of a web application. The workflow compares what a user sees and can do in the browser with the supplied acceptance criteria, then reports the results in a spreadsheet with visual evidence.

## Project status

The browser QA workflow specifies timed captions for feature recordings. The captions identify each acceptance criterion and display its result while keeping the browser evidence visible. Chrome control, browser screenshots, window-only MP4 recording with Windows system-output sound, and caption rendering were demonstrated on a synthetic test page. The complete workflow, including caption generation for mixed results, report generation, and portable evidence links, still needs an end-to-end test before it can become an installable skill.

| Start here | Contents |
| --- | --- |
| [Workflow specification](docs/workflow.md) | Inputs, agent preflight, browser interaction, timed captions, evidence, workbook structure, and status rules |
| [Recording prototype](docs/recording-prototype.md) | Verified capture and captioning, implementation details, failure history, and remaining validation gaps |

For future skill authors, the workflow specification records agreed behavior. The recording prototype document records what was observed in one test environment and identifies implementation decisions that remain open.
