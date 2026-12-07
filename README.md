# Matka Dahi: scroll-driven website

A single-file website (`matka-dahi.html`) that plays 10 video clips as you scroll, telling the story of matka dahi from empty scene to sealed, branded pot.

## Use it
1. Open `matka-dahi.html` in a browser.
2. Click **Load clips** and select your 10 videos.
3. Name them so the last number is the clip number: `clip1.mp4` … `clip10.mp4`.
4. Scroll. Each clip plays forward and backward with your scroll position.

Without clips, an illustrated stand-in plays for each scene.

## Scenes
1-2 Hero: matka arrives, milk is poured
3-4 Camera rises, curd goes in
5-7 Blue backdrop, stirred, set overnight
8-10 Lid on, front view, brand sticker

## Added in code (not in the video)
Night tint, clock on the curd, and the moon-to-sunrise sky during clip 7.

## Going live
- Host your MP4s (use H.264, ideally 1080p or lower, compressed).
- In the script, replace the file loader by setting each video's `src`, e.g. `V[0].src = "clips/clip1.mp4"`.
- Edit the `T` array in the script to change captions.
- Replace the placeholder "Order a matka" button with your real link.

## Notes
- Loaded clips aren't saved. Reloading the page clears them.
- Works on desktop and mobile; scroll-scrubbing is smoothest with short, lightly compressed clips.
