# Armour Assembly

A single web page animation of a suit of armour assembling itself onto a person facing the camera.

- Size: 1080 x 1920 (9:16), transparent background, designed to sit on top of a video of the person.
- No images, video or libraries: every plate, light and spark is drawn in code.
- Runs about 10 seconds, then holds the finished suit. The right hand glows brighter from about 8.6 s.

## Use
Open `armour-assembly.html` in a browser.

Keys: **G** toggles the alignment guide, **B** toggles a dark preview backdrop, **R** replays.

## Aligning to your video
The body landmarks are in the `J` object near the top of the script (pixels on the 1080 x 1920 frame). Press **G** over your video and adjust them until the guide sits on the person.

Your right hand is on the left of the screen (you face the camera). Set `GLOW_SIDE = 1` to glow the other hand.
