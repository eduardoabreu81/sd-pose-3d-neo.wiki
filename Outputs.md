# Outputs

The **Output** menu says which picture Send makes. The preview under it shows it.

![The same scene as each output](https://raw.githubusercontent.com/eduardoabreu81/sd-pose-3d-neo/main/.github/images/outputs.jpg)

| Output | What it is | For |
| --- | --- | --- |
| 3D model (Anima 3D pose) | the shaded bodies on black, one color per figure | Anima, with toyxyz's `anima_3dpose` ControlNet-LLLite |
| OpenPose | COCO-18 sticks, drawn like the ControlNet preprocessor does | OpenPose ControlNets (SDXL, SD 1.5…) |
| OpenPose + hands | the same, with the fingers | OpenPose ControlNets that read hands |
| Depth | near is white, far is black | depth ControlNets (SDXL, SD 1.5…) |
| Mask (one color per figure) | a flat silhouette per figure | inpainting, regional prompts |

## 3D model

The best one on Anima: the ControlNet was trained on pictures like it, so it copies the pose and the body's
proportions, and the colors keep the figures apart. Preprocessor **None**, weight **1**.

## OpenPose and depth

Standard formats, for any model that has an OpenPose or depth ControlNet. Preprocessor **None**: the picture is
already what the preprocessor would make.

## Send to ControlNet

Next to the button, pick the unit (**Unit 1**, **Unit 2**…). Send:

1. opens ControlNet and shows that unit;
2. puts the picture in it;
3. turns the unit on;
4. when the unit has no model yet, picks one whose name fits: `anima_3dpose` for the 3D model, `openpose` for
   OpenPose, `depth` for depth. When none fits, the message says to pick one.

A unit that already has a model keeps it.
