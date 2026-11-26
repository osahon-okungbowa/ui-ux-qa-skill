# Live QA pilot

The initial pilot tested the [original workflow](workflow.md) against a development application. Later trials exercised the [packaged skill](../ui-ux-qa/SKILL.md) with synthetic fixtures and in a fresh live rerun. The results below describe what was verified in each configuration.

## Initial live pilot

The final pre-package rerun covered 21 acceptance criteria across two features. Fifteen criteria passed, four failed, and two remained incomplete. Both features had an overall status of Failed under the criterion precedence rules.

| Area | Observed result |
| --- | --- |
| Finding the feature | One source link led to a missing page. The application's own navigation reached the intended feature, and the report recorded the route discrepancy. |
| Current requirements and live behavior | Two criteria still unchecked in a source issue passed in the live rerun. The result reflected the observed behavior in the selected environment. |
| Partial accessibility coverage | The test exercised selected accessibility behaviors, including labels, keyboard focus, and responsive controls. Full accessibility conformance remained Incomplete for both features. |
| Workbook layout | An earlier report lacked a separate Description. The final pre-package XLSX included a Results sheet with all seven columns and populated descriptions in both rows, criterion detail sheets, and a Key & Notes tab. The verifier reopened the workbook and checked descriptions, criterion statuses, and overall results against the run data. |
| Evidence | The final pre-package rerun produced 41 verified JPEG screenshots and two silent, captioned H.264 MP4s. The videos were assembled from timed browser frames captured during the live checks, with brief holds to make selected outcomes readable. Both videos decoded successfully and included Passed, Failed, and Incomplete captions. |
| Portable links | The verifier copied the output tree to a different directory and confirmed the four relative video and screenshot links resolved there. Local folder-link activation depends on spreadsheet app support. |

## Lessons for future runs

- Before a rerun, refresh the workflow, the linked requirements and comments, and the application under test. Check the final report against that refreshed material, including the separate Description column.
- Confirm the correct feature through the application's own navigation when a linked route is stale. Record the route discrepancy and use current observations for the criterion results.
- Describe how video evidence was made. Sampled clips demonstrate the states they show. Continuous action, interaction timing, or audible behavior may require additional evidence. System-output sound was demonstrated separately in the [Windows recording prototype](recording-prototype.md).
- Keep intermediate capture files and diagnostics outside the shareable report folder. The initial pilot put some working files there, while the reruns kept them separate. Share only reviewed deliverables through the authorized channel. This repository contains a sanitized summary of the pilot.

## Packaged skill validation

The [portable skill](../ui-ux-qa/SKILL.md) was exercised on a synthetic browser fixture using two agent and tool setups on Windows. Both observed a passing save confirmation, a failed archive action, and an incomplete reports check because the available account could not exercise the required administrator behavior. Both reports applied the expected overall status precedence and used separate source and environment tabs.

The Edge run exercised the JPG-only option. The Chrome run verified JPGs and one silent, captioned MP4 assembled from sampled browser captures. A second clip did not reliably render all caption intervals and was excluded. The report preserved the established product results and documented the evidence gap. The delivered evidence paths in both workbooks resolved after copying the output trees. A separate controlled video-loss variant also preserved the observed results, left the unavailable link blank, and reported the gap.

### Windows follow-up on 26 November 2026

| Check | Result | What was verified |
| --- | --- | --- |
| Continuous browser-tab capture with audio | Passed on the local Chrome fixture | One 8.19-second MP4 captured playback, a silent pause, and playback after navigation changed the tab title. Playback analysis detected the 440 Hz and 880 Hz tones in order and confirmed silence between them. Extracted frames showed the corresponding browser states. |
| User-assisted credential handoff | Passed on the local Chrome fixture | The user created and entered a disposable password directly in Chrome while recording was off. After the user returned browser control, the protected dashboard displayed **Signed in successfully**. A separate request without a session redirected to sign-in with HTTP 303. The agent verified the result without handling the password. |

The audio check covered Chrome tab-scoped capture on a local fixture. The credential check covered a disposable-password handoff on the local fixture.

### Live rerun with the packaged skill

The rerun refreshed both requirement issues and all eight comments before testing. The result was again 15 Passed, four Failed, and two Incomplete across 21 criteria. Both features were Failed overall. The two incomplete criteria concerned full accessibility conformance. The tester measured a pagination behavior directly in the browser because the video used sampled frames.

- **Workbook.** The final XLSX was reopened and checked against all 21 criterion statuses, both overall results, and the issue and comment references. Requirements and environment details were kept outside Results.
- **Evidence.** All 63 JPGs decoded successfully. Both silent MP4s decoded, and each of the 42 criterion introduction and result captions was checked against the workbook. The four relative evidence targets resolved on disk after copying the full output tree. Clicking those links in Excel remains unverified.
- **Helper agents.** The lead agent ran the browser checks and inspected the encoded captions. A helper built and reopened the workbook, verified the relocated targets, and independently reconciled the caption statuses with the workbook. One lead browser session avoided contention over viewport and capture state.

## Validation still needed

- Run the skill end to end on an available Linux or macOS browser. Verify browser interaction, JPG capture, and workbook generation with the tools available on that platform.
- Verify that one continuous, captioned MP4 shows the intended browser surface and preserves browser audio through playback, pause, and navigation. Exercise a window resize when using window-scoped capture, and verify system-output audio if a test requires it.
- Repeat the user-assisted sign-in with recording off during credential entry. Verify that the agent can resume on the protected page after control returns and that a signed-out request is redirected.
- Reopen the workbook in the intended spreadsheet application after moving the complete output folder. Check that relative evidence links resolve and test whether the application opens both the video and screenshot folder links.
- Exercise continuous capture with audio on a deployed application, including window-scoped capture through a resize where applicable. Exercise video-only delivery, missing-URL reporting, and partially inferable feature descriptions in a packaged run.
