# Animate real UI screenshots

Use a screen insert when showing the interface makes an instruction easier to follow. Start with one action the viewer should recognize, such as opening a menu, finding a tool, choosing a setting or sending a prompt. Decide which spoken phrase triggers it and when the video returns to the presenter.

## 1. Capture the real states

1. Open the app in a clean workspace or demo account. At the same browser size, zoom and theme, capture a PNG for each meaningful state. For a search, capture the empty field, the typed query, the visible result and the selected result. Take one additional capture of the whole screen as a reference for where the crop belongs.
2. Crop the working screenshots to the smallest area that keeps the action understandable. Keep the relevant button and label large enough to read on a phone. Redact names, emails, chat titles, browser tabs, internal IDs and unrelated sidebar items in the images you will actually render.
3. Save the source screenshots separately from the prepared crops. Name the crops in playback order, for example `01-search-empty.png`, `02-search-results.png`, `03-tool-open.png`. Write down the matching narration, order and desired hold for each state. For a continuous interaction or a long scroll, record the real screen and apply the same camera treatment to that recording.

## 2. Ask ChatGPT for an editable animation

Attach the cleaned screenshots and choose an output your chat can actually produce. In Codex, ask for a local render script or an editable HTML/CSS animation with a rendered clip. If you are editing in After Effects, ask for a layer and keyframe plan or an editable project through its connected tools when available. A ChatGPT response with storyboard notes or code is a setup step. Open the project and export or render the insert to get footage for the reel.

```text
Turn my attached real screenshots into one editable screen insert for a vertical reel.
Viewer should learn: [one action]. Total length: [seconds]. Start on: [spoken cue].
Use these approved images in order: [filenames and what each one shows].
Keep every label and logo exactly as in the supplied pixels. Put the cursor and click
highlight on separate layers. [Describe which field to type into and which button to click.]
Use a shallow 3D tilt around the screen plane, a small push toward the target, and an
ease back toward straight-on before the result appears. Hold the completed action
long enough to read. Keep the important text away from the edges and captions.
First show the timing and a preview frame. Then build an editable [HTML/CSS or
After Effects] composition at 1080 × 1920, [project fps], using only the supplied
visuals. Export a silent MP4 if it fills the frame or an alpha-capable file if I need
to overlay it. Give me the source project and render instructions.
```

## 3. Set up the layers and motion

- **Screen plane.** In HTML/CSS, put `perspective` on the parent and animate the screenshot panel's position, scale and `rotateX` or `rotateY`. In After Effects, create a 1080 × 1920 composition at the edit's frame rate, precompose the screen and cursor, make the precomp a 3D layer, and keyframe its position, orientation and scale. Use the original PNG as a flat texture. A shallow tilt and small push give depth without making the labels hard to read.
- **Cursor and states.** Place the cursor and click ring in the same screen plane so they stay over the intended target through the tilt. Move the cursor first, flash the click briefly, then swap to the actual capture of the next state. Use a clean text layer only for text you are visibly typing. For a real recorded interaction, keep the original timing or trim pauses between actions.
- **Timing.** Start with a readable view, ease toward the active control, perform the action, then settle front-on and hold on the result. An initial four-second pass could use the first half-second to establish the screen, the next second to move to the control, the next second for the action and result, and the rest for reading. Retime it to the actual speech. Keep the native avatar dialogue underneath the insert.
- **Export.** Use a silent H.264 MP4 for a full-frame insert. For compositing over footage, use a transparent format your editor supports, such as ProRes 4444 or a PNG sequence. Review the opening, each click and the final hold at phone size. Check that the screenshots stay sharp, the pointer lands correctly, and captions, private data and platform controls stay clear.

## What happened in Solo Creator

The Codex sequence used real, cleaned screenshot crops of the Plugins view, iZop search result and details, and the chat composer. The edit animated a cursor, a search query, an Install demonstration, and a tagged message. The following platform fan-out was a separate animation: the reel thumbnail stayed in the center while each platform mark had its own position, depth and small rotation. The Install and Send actions were staged for the walkthrough. Use the same techniques to show a different action in your own reel. If you have internal archive access, the [original render notes and scripts](https://github.com/guyk-bot/izop-avatar-reel-playbook/tree/main/tools) show one way to build the layers and render them locally.
