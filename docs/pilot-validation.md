# Live QA pilot

The initial pilot tested the [original workflow](workflow.md) against a development application. Later Windows and Linux trials exercised the [packaged skill](../ui-ux-qa/SKILL.md) on synthetic fixtures and live applications. Each result applies to the configuration described in that run.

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

### Packaged live rerun with sampled video

The rerun refreshed both requirement issues and all eight comments before testing. The result was again 15 Passed, four Failed, and two Incomplete across 21 criteria. Both features were Failed overall. The two incomplete criteria concerned full accessibility conformance. The tester measured a pagination behavior directly in the browser because the video used sampled frames.

- **Workbook.** The final XLSX was reopened and checked against all 21 criterion statuses, both overall results, and the issue and comment references. Requirements and environment details were kept outside Results.
- **Evidence.** All 63 JPGs and both silent MP4s decoded successfully. Each of the 42 criterion introduction and result captions was checked against the workbook. The four relative evidence targets resolved on disk after copying the full output tree. This run verified path resolution on disk.
- **Helper agents.** The lead agent ran the browser checks and inspected the encoded captions. A helper built and reopened the workbook, verified the relocated targets, and independently reconciled the caption statuses with the workbook. One lead browser session avoided contention over viewport and capture state.

### Linux follow-up on 26 November 2026

Chromium 156 on Linux completed a live rerun with two continuous silent captioned MP4s, 52 JPGs, and a reopened XLSX. All four relative evidence paths resolved after relocation. The catalog route cited in the requirements returned HTTP 404. The application menu opened the working catalog, where the browse and search criteria were tested.

| Feature | Passed | Failed | Incomplete | Overall |
| --- | ---: | ---: | ---: | --- |
| Browse and search | 9 | 2 | 1 | Failed |
| About page | 5 | 3 | 1 | Failed |
| **Total** | **14** | **5** | **2** | |

The lead agent tested browse and search and verified the recording and audio evidence. Helpers tested the About page, workflow edge cases, spreadsheet activation, and targeted accessibility in separate sessions.

| Validation | Observed result |
| --- | --- |
| Continuous browser-window capture and audio | A 130.25-second captioned MP4 captured the same Chromium window across a title change, two resizes, and a tab switch. A separate X11 popup stayed outside the capture. The isolated PulseAudio monitor captured 440 Hz, silence during the pause, and 880 Hz after navigation, during resize, and after 125 seconds. The recorder completed 1,563 frames at 12 fps with zero missing window reads. |
| Audio endpoint matching | Chromium played 440 Hz through a second, 44.1 kHz mono virtual output. Its monitor captured the tone, while the original 48 kHz stereo monitor remained silent. |
| Deployed audio | A 10.67-second Chromium window recording captured a public audio example through navigation. The final MP4 contained audio before and after navigation and silence between. |
| Recording loss and recovery | Closing the selected fixture window deliberately caused capture loss after successful playback was observed. The failed attempt retained the product result and had a blank video link. The next capture used separate paths, produced frames, and exited without leaving recorder processes running. |
| Caption coverage | The live recordings included Passed, Failed, and Incomplete captions. The local audio fixture also exercised intentionally long and overlapping captions below the browser image. The overlapping sample was readable at a 640 px playback width. |
| Packaged workflow edge cases | The video-only run delivered one verified captioned MP4 with no JPGs. The unavailable feature URL yielded an Incomplete row with blank evidence links. A feature with a partially inferable description retained a Passed filter check and an Incomplete check for an undefined role matrix. |
| Relocated workbook links | LibreOffice Calc 25.2.3.2 activated four links in the relocated live-run workbook and one video link in the relocated workflow fixture workbook. FFplay played the three MP4s and Thunar opened both JPG folders from the new paths. Gnumeric 1.12.57 dropped the relative hyperlinks during XLSX import. |
| Credential flow | A signed-out fixture request returned HTTP 303 to sign-in. An independent automated fixture check reached the protected dashboard using a disposable credential with recording off. The manual handoff was Incomplete in this run because the shared browser tab was unavailable. A [later Linux run](#linux-manual-sign-in-on-28-november-2026) completed it. |
| Accessibility | axe-core 4.11.1 reported zero violations in four sampled states. Targeted manual checks covered text contrast, skip links, reflow at three emulated widths, the About heading structure, keyboard focus, the live result count, and drawer dismissal. Full WCAG 2.1 AA conformance remains Incomplete for both features. Exhaustive success-criterion coverage and assistive-technology testing remain outstanding. |

### Authenticated development pilot

The pilot tracked 34 baseline checks. Initial sign-in attempts were blocked by an application error. The user signed in directly, and the agent resumed in the authenticated interface. Read-only checks covered navigation, search, filtering, and history. With separate authorization to create and edit development-only test records, the agent verified those actions using synthetic data.

The file chooser timed out during an attempted upload. The user selected the approved synthetic file and returned control before submission. The agent verified that the saved test record was marked Private and checked the imported table, column visibility, and filtering. The user paused the run with sorting, downloaded file contents, and API examples unverified. The delivered workbook remained at the preceding checkpoint, so later observations are recorded here as partial run notes.

### Criterion-level rerun on 27 November 2026

The rerun applied the optional criterion-level evidence mode to one live feature. Nine of 12 criteria passed, two failed, and one was incomplete. The feature was Failed overall. The checks included emulated phone and tablet layouts and targeted keyboard behavior. Full accessibility conformance remained unverified. The **Criterion Details** tab provided direct JPG paths and timestamps in a silent, captioned MP4. Relative targets resolved after moving the evidence tree.

### Linux manual sign-in on 28 November 2026

**Passed on a synthetic sign-in fixture in the shared Linux browser.** Before takeover, opening the protected dashboard while signed out redirected to the sign-in page. The user took control, entered the disposable test credentials directly in the browser with recording off, and returned control. The agent verified that the same tab displayed the protected dashboard and a successful sign-in message.

This validates the manual handoff and return-of-control flow on Linux. It does not validate a production identity provider, SSO, or MFA. No credential values, session details, private URLs, or recordings are included.

### Desktop Excel link activation

The user reported a successful portability test. They ran the packaged skill in a clean Linux environment, copied the complete QA output folder to a Windows desktop, and opened the workbook in Microsoft Excel. All video links and screenshot-folder links opened as expected from the copied folder. This validation is complete.

## Validation still needed

- **Platform and audio coverage.** Verify macOS and other supported browser and audio configurations. Linux audio coverage used virtual outputs.
- **Windows recorder.** Validate the original window recorder on a clean Windows setup, including its dependencies and capture lifecycle. The separate native browser URL detection issue remains open. Follow the [Windows-specific checklist](recording-prototype.md#validation-still-needed).
- **Accessibility conformance.** Complete the remaining WCAG 2.1 AA checks for the live catalog and information page, including assistive-technology testing.
