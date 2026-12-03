# Development

## Layout

| Path | Is |
| --- | --- |
| `scripts/pose3d.py` | adds the accordion to txt2img and img2img; downloads the model at start |
| `javascript/pose3d.js` | the loader Forge runs: loads the panel when it is first opened, connects it to the page (size, prompt, ControlNet units) |
| `pose3d/app.js` | the panel: the controls and what they do |
| `pose3d/viewport.js` | the 3D view: scene, camera, picking, the rings |
| `pose3d/figure.js` | a figure: skeleton, body, pose |
| `pose3d/mhbody.js`, `pose3d/mh/` | MakeHuman's body: mesh, skin weights, targets |
| `pose3d/rig.js` | the data: bones, joint limits, body and pose presets, tags, the prompt text, scene files |
| `pose3d/render.js` | the outputs, rendered offscreen |
| `vendor/three/` | Three.js |

Nothing runs at generation time and nothing of Forge Neo is patched.

## The harness

```sh
python tools/dev_server.py 8765
```

Then open `http://localhost:8765/tools/harness.html`: the panel on its own page, with a prompt box. Send saves the
picture through the dev server instead of ControlNet.

## Tests

```sh
node --test tests/rig_test.mjs
python tests/model_test.py
```

The first tests the skeleton, presets (inside their limits, with tags), the camera tags, the prompt text, mirroring and
scene files. The second tests the model download with a fake download, without Forge or the network.

## Writing a pose preset

Presets are joint rotations (XYZ Euler, degrees; zero is the T-pose) and must stay inside the joint limits, or the
first edit clamps them. `tools/pose_author.js` writes a pose from where the limbs point (arms in the chest's frame,
legs in the hips'), searching for the closest angles within the limits; `tools/pose_specs.js` holds the newer presets
written that way. `tools/contact_sheet.js` renders presets side by side to check them.

A preset also needs its entry in `POSE_INFO` (`pose3d/rig.js`): its group, its tags and, if any, its hands.

## The body

`pose3d/mh/body.json` and `body.bin` are made from a [MakeHuman](https://github.com/makehumancommunity/makehuman)
checkout:

```sh
python tools/mh_convert.py <makehuman>/makehuman pose3d/mh
```

It takes the base mesh, the default skeleton's skin weights (mapped onto the panel's bones) and the gender, age and
weight targets.
