# Evidence capture and preflight

## Abilities or skills confirmation questions

Answer each question needed for the actual run and verify the answer with a short, harmless check. Confirm capabilities separately for assigned helpers when relevant. Use any tools available on the system that produce equivalent, verifiable results.

| Capability | Practical check |
| --- | --- |
| Can the agent use an available browser? | Confirm the current URL or equivalent page identity, access to the requested environment, and that the needed browser actions work. |
| Can the agent interact at approximately human speed? | Verify relevant mouse, click, scroll, caret and typing behavior, and the ability to pause for observable outcomes. |
| Can the agent take JPG screenshots? | Capture, open, and inspect a readable sample JPG of the intended UI. |
| Can the agent record browser interactions as an MP4? | Make and play a short sample of the intended browser window or tab. Check that the image shows the intended UI and meaningful changes, beyond cursor movement. |
| Can the MP4 include the required audio? | Confirm the target is active and unmuted where necessary. Capture known target audio and verify its presence. Confirm the audio scope, such as tab audio or system-output capture, against the requirement and isolate unrelated sounds. |
| Can the MP4 show timed text below the browser image? | Render a short sample and check caption timing, readability, and visibility of the underlying UI. Check that any required audio survives export. |
| Can the agent generate and verify the workbook? | Open a sample workbook and resolve a workbook-relative evidence link. Where available, try opening a local folder link in the intended spreadsheet application. |

Flag missing capabilities and attempt a suitable recovery. If a requested format remains unavailable, explain the gap. Use a substitute only when permitted. Continue independent checks whose outcomes can still be established and whose actions are in scope. Preserve an established product result and report any evidence gap in **Notes**. Mark the criterion **Incomplete** when the observations and available evidence cannot establish the required behavior.

## Capture and caption

- Use a capture scope limited to the intended browser UI and relevant system audio. Check an initial frame for readable content before recording a full sequence. Start capture before the first criterion action, subject to the rules for sensitive steps. For long actions or a capture target change, verify that the intended UI remains visible and recover within the approved scope if capture is lost.
- Capture meaningful JPG steps and outcomes under each feature. Record one MP4 for the feature covering its full acceptance-criteria sequence when video is selected. If the video is assembled from sampled frames, identify it as sampled and state whether it includes audio. Document any gap in continuous coverage or audio. For motion, timing, or sound criteria, use observations or evidence capable of resolving that behavior.
- Sampled video assembles screenshots taken at selected points and can miss brief changes. The time a still image is displayed may differ from the application's actual timing. Continuous video captures successive frames throughout the interaction. Check that the frame rate and coverage are sufficient for the criterion, such as distinguishing smooth scrolling from a jump.
- Introduce each criterion shortly before or at the start of the check. Show **Passed**, **Failed**, or **Incomplete** once the result or blocker is established. Match the workbook and use a brief observation when needed. Time captions to the actual sequence and identify any evidence gap accurately.
- Place captions below the browser image by default, preferably in a dedicated band. Use readable type, sufficient contrast and display time, and status words so color is optional. If a caption would obscure essential content, move it or show it at a nearby safe point.
- Decode and inspect the final MP4. Check each criterion's introduction and result caption at its rendered interval against the workbook, and inspect meaningful UI states and audio when recorded. Open delivered JPGs and verify the intended feature and outcomes are legible. Reject black, wrong-window, silent-when-audio-is-required, or otherwise unusable evidence. Keep working captures and diagnostics outside the shareable folder.

## Example recovery decisions

If the agent clearly observes a pagination jump when smooth scrolling is required and the recorder fails afterward, the criterion is **Failed** and the video gap is reported separately. If dropped frames leave the motion indeterminate and no other suitable observation exists, the criterion is **Incomplete**. If the selected spreadsheet app cannot open local folder links, preserve a verified relative folder target and disclose the activation limitation.
