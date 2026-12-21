# Production workflow

## 1. Connect ChatGPT to the right workspace

Open the [iZop connector](https://chatgpt.com/plugins/plugin_asdk_app_6ac85cb3ec00819192f40ad78808c024), sign in with your own account, then select or tag iZop in ChatGPT. Ask it to list the workspace and find your saved avatar and available Avatar models. Compare the result with the brand and presenter in your brief. The iZop website is where account, consent and media permissions are managed. If tools are missing, check that iZop is selected and callable in ChatGPT. If the connector cannot perform the Avatar operation, use the same approved settings in [iZop Studio](https://www.izop.ai/features/ai-studio) and record the actual route you used.

## 2. Brief the video and time the script

Write down the audience, one takeaway, the supplied opening beat, the demonstration that proves the point, and the approved CTA. Use a simple sequence: hook, show the proof, close. Design the opening so the first frame already makes the hook understandable. Pick the presenter, setting and wardrobe around the new subject. If you study a reference, watch it for shot order and timing. Capture one frame per second plus exact cut points if you need to understand its motion or transitions. Use that structure to design original footage.

Read the full script aloud at a natural pace and time it. Mark the words that cue a camera move, cutaway, on-screen proof or title. Shorten the script when it overruns. Agree on the exact words and pronunciation before quoting video. If a CTA promises a guide or a DM, check that the destination or delivery actually works before using that line.

## 3. Lock the look and voice before video

- **Identity.** Start with a clear neutral front portrait and a natural smile with visible teeth. Add genuine side/three-quarter, back or full-body views where they help. Use the same haircut and coherent styling. Check eyes, brows, hairline, jaw, build, teeth and natural expression against real photos. Use individual stills to guide the model. Use a contact sheet as an editorial insert if the viewer needs to see the process.
- **Scene and camera.** Review a front medium still first. If the shot calls for it, approve a matched three-quarter and front close-up. Match wardrobe, light, the furniture and the presenter's position. Assign one job to each reference and verify the order. Put an exact screenshot, logo or monitor graphic in the edit when it must stay readable.
- **Voice.** Record one complete timed read with consent. Review the hook, any product or model names, and the CTA. Keep the natural lift, breath and pacing. Use a compatible recording, such as the WAV accepted in the example, and select it explicitly. In this MAGI-2 Avatar workflow the reference guides the voice. MAGI-2 generates its own speech and mouth movement. Listen to the result before building the edit. If exact reuse of the recorded audio is essential, flag that before spending because it changes the workflow.

## 4. Set up MAGI-2 and review the live quote

In **Avatar / My Clones**, select your saved avatar and check that the live catalog offers **MAGI-2** for the intended workflow. The case study used **Image to video** with the `magi-2` Avatar model, ordered stills, an explicit recording, and generated speech. Use 1080p and 9:16 for this vertical exercise. Choose the duration from your timed read and live limits. Keep `videoIds` empty and turn off fallback to the avatar's attached recording when you supplied the intended guide. Verify the resolved inputs and first reference. If the connector lists a separate `magi-2-frames` option, check it independently. The first/last frame workflow in the case study rejected the separate voice recording.

Put the camera instruction first and keep the direction under **1,000 characters** for this route. The production hit a truncation limit at that length. Enter verbatim dialogue in the separate dialogue field. Give the movement a start, one clear change, and an ending. Tell the camera where to be from frame one when you need a distinctly different view.

Before submitting, show the full dialogue and direction, avatar, ordered stills, recording, video references, model and workflow, aspect ratio, resolution, duration and **current total Sparks**. Get approval for that exact quote and submit once. Request a fresh quote if settings change or the quote expires. Check the existing job and Library after a tool timeout before retrying. Record what was quoted and what the workspace actually reports as charged.

## 5. Review the smallest useful generation

If likeness, pronunciation, or a short camera beat is uncertain, run one short test of that specific risk with the intended references. Define what will pass before submitting. Some problems, such as a tonal shift across a full script, need a full delivery to judge. Once the setup is ready, generate one complete speaking master. Start with the opening, midpoint and closing close-up, then watch through at normal speed with sound. Check identity, eyeline, teeth, hands, camera path, exact spoken words, pronunciation, pauses, resolution and framing.

Keep the accepted master and its native voice together. If you need a second angle or a visual demonstration, prefer an existing screen capture or a single purpose-built silent cutaway. Keep the mouth out of the cutaway when the original dialogue plays over it. If a flaw is an edit problem, fix it in the edit. If it requires a new generation, describe the one variable you will change, the pass criterion and the fresh quote. Pause when the next attempt has no specific hypothesis or exceeds the approved budget.

## 6. Edit to the actual words and verify the export

Save and name the accepted clips in Library. Ask ChatGPT through iZop to open or create one [iZop Cut](https://www.izop.ai/features/izop-cut) project and place the clips against actual phrases from the accepted take. Ask it to read the current project revision before editing and to reload it if someone else saved changes. Open **Load latest** in the browser when reviewing an already open project. The connector can save edits. Export the final MP4 from the browser, or render with your approved editor if the project uses custom graphics.

- Time captions against the actual speech. Check spelling and product names. Keep them legible at phone size and clear of faces and platform controls. Follow the [UI animation lesson](ui-animation.md) when you need to turn a real screen capture into a readable insert.
- Tighten a local pause with a local edit and retime the affected captions and effects. Keep the dialogue audible over approved music. Align effects to the action and keep natural tails when they support the cut.
- Export a playable H.264/AAC MP4 at 1080 × 1920. Use the project's approved frame rate. Open the actual file and check the first two seconds, caption sync, audio on phone speakers, the cutaway return and the CTA. Keep the edit, accepted assets, prompt, settings, cost and notes together.

If distribution is assigned, prepare drafts with the exact export and show every chosen destination's saved media, cover and copy together. Check dates and time zone if scheduling, along with destination-specific settings and disclosures. Get separate approval of the exact drafts before scheduling or publishing and verify the returned status. For a keyword Reel, follow the [Resources and keyword handoff](resources-and-keywords.md) to prepare the public lead magnet and [AutoDM setup and QA runbook](autodm-setup-and-qa.md) to verify that the eligible owner saves the automation on the actual draft before publishing. After approved publication, verify the creator's own public reply and guide DM separately on Instagram and Facebook. Record the real live permalinks, completed follow steps, and opened guide links in the [delivery test record](autodm-test-record.md). An in-video demonstration of scheduling is an editorial insert.

## Manage chat context and spend

- Keep one short worksheet as the source of truth. When starting a fresh chat, paste the current worksheet and point it to this guide and the specific assets needed for the next decision. Summarize rejected attempts with their observable failure and next hypothesis. You rarely need to paste a full transcript or reload all raw footage.
- Ask for a bounded response for each stage, such as one script, an ordered input list and one quote. Use small contact sheets or selected frames to diagnose known moments and review the actual clip when motion or sound matters. Reuse approved looks, assets and project files by name. Update the worksheet after each decision.
- Decide your total Spark cap and retry allowance before generating. Track voice, stills, videos and retries separately. Quotes from past projects illustrate scale. The current workspace quote is the amount to approve. A full batch follows a reviewed first result.
