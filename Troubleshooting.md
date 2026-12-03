# Troubleshooting

## The panel looks like the old version after an update

The browser kept the old files. Reload the page with **Ctrl+F5**.

## "Pose 3D could not load: …"

The panel's files did not load. Reload the page with Ctrl+F5; if it stays, look in the browser's console (F12) for
the file it could not get, and check that the extension's folder in `extensions/` has `pose3d/` and `vendor/` in it.

## The model is not in ControlNet's list

When Forge Neo starts, the extension looks in every ControlNet folder (and its subfolders) for a file whose name
starts with `anima_3dpose`, renamed or not; the outline model (`anima_3dpose_outline…`) is another model and does not
count. When there is none, it downloads `anima_3dpose_6200.safetensors` (49 MB) from
[toyxyz/Anima_ControlNet-LLLite](https://huggingface.co/toyxyz/Anima_ControlNet-LLLite) into `models/ControlNet`,
keeps it only if its size and SHA-256 match, and lists ControlNet's models again so it shows in the menu. The console
shows `[Pose 3D] Downloading the Anima 3D pose ControlNet…` and `[Pose 3D] Done.`

- Restart Forge Neo: the download happens at start.
- Look in the console for `[Pose 3D]`. If the download failed, it says why and gives the link; download
  `anima_3dpose_6200.safetensors` yourself into `models/ControlNet` and press 🔄 next to ControlNet's model list.
- Check that **Settings > Stable Diffusion > Pose 3D** has the download ticked.

## Send says "(pick its model)"

The unit has no model, and none in the list fits the output (`anima_3dpose`, `openpose` or `depth` in its name).
Pick one in the unit, or get a ControlNet for that output.

## The figures get mixed up (two or more figures)

- Look at **Start** / **End** in the Output section: each figure should have its own sentence, with its place.
- Give each figure a clear name in **Called** and keep its looks there (*a man in a black suit*).
- Keep the figures apart in the picture: overlapping figures are hard to tell apart.
- If your prompt already says how many (`2girls`), check that it matches the figures.

## The pose is right in the picture but not in the result

- Weight 1 and preprocessor None for the 3D model output.
- Check the figure's **Tags**: after posing by hand, the preset's tags may say something else.
- Some poses are hard for the model whatever the picture (back to back, hands touching): say it in the prompt too.

## A joint will not turn as far as I want

**Joint limits** keeps joints in a body's range. Untick it in the Pose section.
