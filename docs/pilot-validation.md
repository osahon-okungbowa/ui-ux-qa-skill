# Live QA pilot

The pilot tested the [workflow specification](workflow.md) against a development application, followed by fresh reruns. The latest rerun refreshed the project workflow, the two linked issue descriptions and their comments, and the live application. It covered 21 acceptance criteria across two features. Fifteen criteria passed, four failed, and two remained incomplete. Both features had an overall status of Failed under the criterion precedence rules.

## What the pilot verified

| Area | Observed result |
| --- | --- |
| Finding the feature | One source link led to a missing page. The application's own navigation reached the intended feature, and the report recorded the route discrepancy. |
| Current requirements and live behavior | Two criteria still unchecked in a source issue passed in the live rerun. The result reflected the observed behavior in the selected environment. |
| Partial accessibility coverage | The test exercised selected accessibility behaviors, including labels, keyboard focus, and responsive controls. Full accessibility conformance remained Incomplete for both features. |
| Workbook layout | An earlier report lacked a separate Description. The latest XLSX included a Results sheet with all seven columns and populated descriptions in both rows, criterion detail sheets, and a Key & Notes tab. The verifier reopened the final workbook and checked descriptions, criterion statuses, and overall results against the run data. |
| Evidence | The latest run produced 41 verified JPEG screenshots and two silent, captioned H.264 MP4s. The videos were assembled from timed browser frames captured during the live checks, with brief holds to make selected outcomes readable. Both videos decoded successfully and included Passed, Failed, and Incomplete captions. |
| Portable links | The verifier copied the output tree to a different directory and confirmed the four relative video and screenshot links resolved there. Local folder-link activation depends on spreadsheet app support. |

## Lessons for future runs

- Before a rerun, refresh the workflow, the linked requirements and comments, and the application under test. Check the final report against that refreshed material, including the separate Description column.
- Confirm the correct feature through the application's own navigation when a linked route is stale. Record the route discrepancy and use current observations for the criterion results.
- Describe how video evidence was made. Sampled clips demonstrate the states they show. Continuous action, interaction timing, or audible behavior may require additional evidence. System-output sound was demonstrated separately in the [Windows recording prototype](recording-prototype.md).
- Keep intermediate capture files and diagnostics outside the shareable report folder. The initial pilot put some working files there, while the reruns kept them separate. Share only reviewed deliverables through the authorized channel. This repository contains a sanitized summary of the pilot.

## Validation still needed

- Exercise continuous window recording on a live feature, including an audible criterion and navigation that changes the window title or size. Validate the evidence opt-outs and document behavior when capture is lost after a criterion has been observed.
- Exercise missing-URL reporting and partially inferable descriptions. Validate helper-agent handoffs and evidence review with independent browser sessions or coordinated access to shared state.
- Confirm supported workbook applications and operating systems, especially local folder-link behavior. The pilot demonstrated XLSX and a moved output tree in one environment. Workbook format, timestamp conventions, and supported browser and recording platforms remain open for the packaged skill.
