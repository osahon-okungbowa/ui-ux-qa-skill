# Workbook contract and verification

Create one timestamped output folder. Put the workbook at its root, feature MP4s under `videos/`, and JPGs under a feature subfolder of `screenshots/`. Use a workbook format that supports multiple tabs and portable relative links. XLSX is a practical default where the available tools support it. Choose descriptive, unique filenames and record the run timezone. Keep the tree together when moving or sharing it.

## Results

Use one row per feature with these seven columns.

| Column | Contents |
| --- | --- |
| Feature or functionality | Short title identifying the tested feature. |
| Description | Separate, concise summary of the feature and tested scope, in plain prose, a user story, or a job story. |
| Acceptance criteria | Each expected behavior on its own line with ✅, ❌, or 🛑 and its status. |
| Overall status | Passed, Failed, or Incomplete using the agreed precedence. |
| Video recording | Relative link to the final captioned feature MP4, when available and selected. |
| Screenshots | Relative link to the feature's JPG folder, when available and selected. |
| Notes | Material observations, assumptions, failures, blockers, or evidence gaps. |

Use workbook-relative targets with forward slashes, for example `videos/form-export.mp4` and `screenshots/form-export/`. Leave unavailable or opted-out links blank and explain material gaps. Reuse stable criterion IDs to associate source mappings, findings, and evidence. Keep feature links in Results by default. If the user requests criterion-level evidence, add a **Criterion Details** tab or equivalent supporting tabs. Include the expected outcome, actual result or blocker, shortest useful reproduction steps for Failed and Incomplete checks, and the exact relative screenshot path or video time.

## Supporting tabs

- **Key & Notes** is mandatory. Include ✅ Passed for a matching outcome, ❌ Failed for a demonstrated mismatch, and 🛑 Incomplete for an outcome that could not be established. Explain that any failure takes precedence, then incomplete, and that passing requires every criterion to pass. Include both examples. If saving succeeds and account access blocks the export check, the feature is **Incomplete**. If saving succeeds and export runs with an incorrect result, the feature is **Failed**. Include material run-wide notes and a **Helper agents** section identifying assignments or why checks ran directly.
- **Requirement Sources** is a separate tab. For each criterion, record the feature, stable ID, source and exact reference where available, and the source revision or retrieval time when available. Identify prompt-supplied criteria and record material source conflicts or precedence decisions. Use safe identifiers where a source URL contains sensitive data.
- **Run Environment** records target environment, run date and time with timezone, app build if visible, browser and version, OS, viewport, relevant account role, and whether a configuration used physical hardware or emulation. Record actual coverage, which may be narrower than requested. Put per-check configuration differences here or in supporting detail tabs. Keep these details outside Results.

## Verify delivery

1. Open the final workbook. Reconcile all features and criteria, verify distinct populated titles and Descriptions, and compare statuses and overall precedence with the actual run. Check the legend, source mappings, environment, helper reporting, and notes about blockers or evidence gaps.
2. Check that captions and evidence agree with recorded observations. Open evidence from the output tree. Verify each nonblank relative target resolves from the workbook's directory after moving or copying the complete tree to another location. Test link activation in the intended spreadsheet application when available and disclose app-specific limits.
3. Review workbook text, images, and video with audio for sensitive information and incorrect targets before delivery. Store source-derived text as literal cell values, including values that look like formulas. Share the verified workbook with its evidence tree through the authorized channel. Report any unresolved delivery or testing gap accurately.
