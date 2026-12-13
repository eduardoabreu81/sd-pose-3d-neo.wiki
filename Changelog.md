# Changelog

See also the [releases](https://github.com/eduardoabreu81/sd-pose-3d-neo/releases).

## v0.1.2 - reForge Support

- **Runs on reForge (Gradio 6)** - the Pose 3D panel loads when its accordion is opened, in txt2img and img2img; Forge Neo is unchanged

## v0.1.1

- **No more Weight** - the 3D pose ControlNet copies the pose and the proportions, not the shape of a body: thin, plump or muscular, the picture came out the same ([see it](Gallery#bodies)). The Weight slider and the presets that only changed it (Slim woman, Plump woman, Big man, Heavy) are gone; give the shape in the prompt
- Scenes saved with a weight still load, without it

## v0.1.0 - First Release

- **Up to 4 figures** with MakeHuman's body - woman ↔ man, child ↔ adult, weight, height and head size, and 10 body presets
- **Drag a hand, foot, head or limb to pull it**, or turn each joint with its rings and sliders, inside a body's range
- **39 pose presets** in five groups, 6 hand presets, and **★ Save** for your own poses
- **Five outputs** - 3D model (Anima 3D pose), OpenPose, OpenPose + hands, depth and mask - sent to the ControlNet unit you pick, which is turned on and given a model that fits
- **The prompt written for you** - each pose's tags and the camera's (`from side`, `from above`...); with several figures, how many at the start and a sentence per figure, from left to right
- **The Anima 3D pose model downloaded** on the first start, when no ControlNet folder has it
