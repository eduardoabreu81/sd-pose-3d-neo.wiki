# Pose 3D Wiki

The [README](https://github.com/eduardoabreu81/sd-pose-3d-neo) covers installation and the everyday path: pose,
send, generate. This wiki holds the reference material: every control of the panel, the rules behind the text Send
adds to the prompt, what each output is for, and what to do when a result is not what you expected.

![The Pose 3D panel](https://raw.githubusercontent.com/eduardoabreu81/sd-pose-3d-neo/main/.github/images/panel.jpg)

## Pages

| Page | What is in it |
| :--- | :--- |
| **[Figures and Bodies](Figures-and-Bodies)** | Up to 4 figures, the body sliders and presets, and what each figure is called in the prompt. |
| **[Posing](Posing)** | Pulling limbs, joints and their limits, hands, mirror and flip, the 39 presets, My poses, the camera and the shortcuts. |
| **[The Prompt](The-Prompt)** | The tags Send adds for one figure, the count and sentences for several, the camera's tags and their angles. |
| **[Outputs](Outputs)** | 3D model, OpenPose, depth and mask, which ControlNet each one is for, and what Send does with the unit. |
| **[Scenes and Files](Scenes-and-Files)** | PNG, OpenPose JSON, and saving and loading a scene. |
| **[Gallery](Gallery)** | Every test generation next to the 3D picture it was made from, with its prompt: 12 single poses, 5 two-figure scenes, and 6 bodies with and without body words in the prompt. |
| **[Troubleshooting](Troubleshooting)** | The model download, mixed-up figures, poses the model misses, and what to check first. |
| **[Development](Development)** | How the code is laid out, the harness, the tests, and how a pose preset is written. |
| **[Changelog](Changelog)** | What each version brought |

## Scope

Pose 3D is built for [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo). It renders a picture
in the browser, puts it in a ControlNet unit and adds text to the prompt; nothing of Forge Neo is changed and
generation is never touched. The 3D model output is made for Anima's 3D pose ControlNet; OpenPose and depth work with
any model that has a ControlNet for them.

---

<div align="center">

Made with ❤️ for the Stable Diffusion community

**[Repository](https://github.com/eduardoabreu81/sd-pose-3d-neo)** • **[Report Bug](https://github.com/eduardoabreu81/sd-pose-3d-neo/issues)** • **[☕ Ko-fi](https://ko-fi.com/eduardoabreu81)**

</div>
