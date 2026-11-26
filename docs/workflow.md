# UI/UX QA workflow specification

This document records the workflow used for the live pilot. For current runs, use the [portable skill](../ui-ux-qa/SKILL.md), which incorporates the decisions made after that pilot.

## Purpose and inputs

Visually confirm that selected features of a web application behave as described through their normal browser entry points. Identify the application URL, the feature scope, and the expected behaviors. Use material from the prompt, accessible links in any extractable format, or a mix of both.

- Before each run or rerun, reload the current project workflow and refresh the linked requirement sources, including relevant issue comments. Use the current application state to verify outcomes. Treat source checklist markings as context and assign statuses from the browser checks performed in this run.
- For each feature, collect its description and expected behaviors. Translate each acceptance criterion into browser steps and an observable expected result that preserves the original requirement.
- If a description is missing or unclear, use the feature title, acceptance criteria, and linked material to recover enough scope to test. Write a short **Description** for the workbook and record any assumption that affected execution or interpretation in **Notes**.
- If the available material supports only part of the test, run the clear checks and ask a focused question about the missing information. Mark any criteria still blocked by ambiguity **🛑 Incomplete**, explain the blocker in **Notes**, and apply the usual overall status rules. Continue with other ready features. If the feature has no usable criteria, request clarification and report it as **Incomplete** until there is enough scope to test.
- Use the requested test environment and provide enough setup and test data to exercise the feature. Classify expected permission behavior against the criterion. If the criterion requires export to succeed but the available account cannot reach the export check, record the access blocker. If the criterion requires export to be denied, assess the observed denial against that expectation.

## Application URL and feature navigation

1. Use the application URL supplied in the prompt or extract it from the feature description, acceptance criteria, or their accessible linked sources.
2. Prefer a link that opens the feature directly. If the URL opens a homepage, dashboard, or other general entry point, use the feature description and the application's navigation to find the relevant area. If a cited direct link is stale, use the application's own navigation to find and confirm the feature and document the discrepancy. Assess the cited route separately when the route itself is an acceptance criterion.
3. If no suitable URL can be determined for a feature after reviewing the available material, mark its blocked criteria **🛑 Incomplete** and report the feature as **Incomplete** in the workbook. Explain the missing URL in **Notes** and leave unavailable evidence links blank. Continue with other features whose URLs can be determined.

## Abilities or skills confirmation questions

Before testing, confirm that the assigned agents can access the test environment and have the capabilities required by the selected checks and evidence formats. Flag gaps, attempt to resolve them, and report anything that remains blocked.

| Question | Evidence from the project |
| --- | --- |
| Can the agent use the native browser on this computer? | Connected Chrome control was demonstrated for navigation, state inspection, and interaction. The separate native window route hit a URL-detection blocker. |
| Can the agent capture screenshots during browser use? | Chrome screenshots and readable JPG evidence were verified. Confirm the chosen capture path in the current run. |
| Can the agent record browser interactions as an MP4? | A Windows window-only recording passed a controlled test. Check window identity and capture readiness for each new run. |
| Can the MP4 include system-output sound? | Windows speaker loopback worked in the controlled test with the target tab active and unmuted. Whether audio is needed depends on the requested checks. |
| Can the agent interact at approximately human speed? | Agents can pace mouse movement, clicks, scrolling, caret placement and movement, typing, and pauses. Tool latency can vary. |
| Can the generated MP4 show timed, readable text below the browser image describing each criterion and its result? | Timed captions were demonstrated on the synthetic recording and on sampled videos in the pilot, including all three criterion statuses. Confirm the run's tooling can render and verify this evidence. |

## Helper agents

Use helper agents by default when they are available and useful. They can independently test features with clear criteria or review linked sources for missing context. Before assigning work, confirm each helper has the necessary access, browser capabilities, and evidence tools. Tell the user which checks each helper is handling. Coordinate shared browser and recorder access so concurrent work cannot change the target window, audio, or test state during capture. Review each helper's results and evidence before compiling the final report.

Include a dedicated **Helper agents** section in workflow explanations and test reports. State the policy, record which checks were delegated when applicable, and explain why the checks were run directly when no helpers were used.

## Run the checks

1. Open the resolved application URL, navigate to the feature if needed, and establish its required starting state.
2. Start requested evidence capture before the first criterion action. Use deliberate mouse movements, clicks, scrolling, caret placement, and realistic typing speed. Allow time for visible loading, feedback, or other UI state changes before evaluating an outcome.
3. Compare each observed outcome with its expected result. Record a criterion status and, where helpful, a short observation or reason for a blocker. For a conformance criterion, record the checks actually performed and mark the broader criterion **Incomplete** when the evidence only covers a subset. When recording video, note the relevant points in the clip for the criterion introduction and result.
4. Add timed captions to each feature MP4. Check that the evidence covers the full sequence and shows the relevant steps and outcomes. Keep workbook links tied to the correct feature and to evidence that exists.

## Timed captions for MP4 evidence

| When | Caption content |
| --- | --- |
| At the start of a check | Identify the acceptance criterion or describe the expected behavior in plain language. |
| Once the outcome or blocker is established | State the result in words, using **Passed**, **Failed**, or **Incomplete** to match the workbook. Include a brief observation or reason where helpful. |

Align both captions with the actual recording. Place the text below the browser image by default. A dedicated band below the image keeps the entire browser picture visible. If text would cover a control, message, or other critical evidence, move it to a clear area or briefly hide it and display it at a nearby safe point. Use legible type, sufficient foreground and background contrast, and enough time to read. Use a contrasting background where needed and convey the result in words so color is optional. Review the rendered captions and confirm that the associated action or outcome remains visible and the final MP4 plays correctly. If the recording contains audio, verify that captioning preserves it.

## Evidence and output folder

| Prompt selection | Required evidence |
| --- | --- |
| Default | One captioned MP4 per feature covering the entire acceptance-criteria test, and JPG screenshots of steps and outcomes in that feature's subfolder |
| User explicitly opts out of MP4 | JPG screenshots in the feature's subfolder |
| User explicitly opts out of JPG | Captioned MP4 covering the entire feature test |
| User opts out of both | Flag the conflict and hold execution until the prompt specifies at least one format |

When the delivered MP4 is assembled from sampled browser captures, identify it as sampled and disclose whether it contains audio. Mark a criterion **Incomplete** if the available evidence and observations cannot establish required motion, timing, or sound. Document any gap in the requested continuous recording or audio evidence in **Notes**.

Create one timestamped output folder for the run. This example uses illustrative names and a sample timestamp. The agreed requirements specify the evidence formats and relative paths. Exact workbook format, filenames, and timestamp convention are open.

```text
output-2026-11-24_143000/
  qa-report.xlsx
  videos/
    form-export.mp4
  screenshots/
    form-export/
      01-save.jpg
      02-export.jpg
```

Resolve links from the workbook's directory. Use forward slashes and relative targets such as `videos/form-export.mp4` and `screenshots/form-export/`. Keep the directory tree intact when moving or sharing the run. Local directory-link activation depends on the spreadsheet application, even when the relative target is correct.

Capture the intended UI and review recordings, frames, and workbook text before distribution. Keep authentication material, personal data, unrelated windows and audio, private URLs, and other sensitive test evidence out of shared artifacts. Use synthetic examples in public documentation.

## Workbook contract

The results sheet has one row per feature or functionality.

| Column | Contents |
| --- | --- |
| Feature or functionality | Short, recognizable title identifying what was tested |
| Description | Separate, brief, clear summary of what the feature does and the scope tested. Use a user story, job story, or plain prose according to what reads most clearly. |
| Acceptance criteria | Each expected behavior on its own line with its status marker |
| Overall status | Passed, Failed, or Incomplete, calculated from criterion results |
| Video recording | Relative link to the final captioned feature MP4 when video is enabled and available |
| Screenshots | Relative link to the feature's screenshot subfolder when screenshots are enabled and available |
| Notes | Relevant observations, failures, blockers such as a missing application URL, or reasons evidence is unavailable |

The mandatory **Key & Notes** tab includes this legend, the aggregation order, and the save-and-export examples below.

| Marker | Meaning |
| --- | --- |
| ✅ Passed | The check ran and the observed behavior matched the expected result. |
| ❌ Failed | The check ran and the observed behavior differed from the expected result. |
| 🛑 Incomplete | A blocker prevented the check from running or reaching an observable result. |

Apply the first matching rule to a feature with at least one criterion.

1. **Failed** if any criterion failed, including when other criteria are incomplete.
2. **Incomplete** if any criterion is incomplete and none failed.
3. **Passed** if every criterion passed.

| Example | Save | Export | Overall status |
| --- | --- | --- | --- |
| Saving works and account access blocks the export check | ✅ Passed | 🛑 Incomplete | Incomplete |
| Saving works and export runs but produces the wrong result | ✅ Passed | ❌ Failed | Failed |

## Completion and remaining decisions

A completed QA run accounts for every selected feature and criterion, records why any check was blocked, delivers the requested evidence or reports any evidence problems, and includes the Results sheet and Key & Notes tab. Before delivery, open the final workbook and verify that each feature row has a recognizable title and a separately populated **Description** that summarizes the tested scope. Check that the criterion statuses, overall status, and notes match the current run. Compare the final video captions with the workbook results. Verify that the evidence opens, shows the intended feature, and resolves at the same relative path after moving the output tree. Report both the product observation and any evidence problem when they occur together.

The [pilot validation](pilot-validation.md) records the original pilot and subsequent trials of the packaged skill.
