# Scenes and Files

At the bottom of the **Output** section:

| Button | Gives |
| --- | --- |
| ⤓ PNG | the selected output as a picture, at the Width × Height size |
| ⤓ OpenPose JSON | the OpenPose keypoints (body and hands) of every figure, in the usual `people` / `pose_keypoints_2d` format |
| Save scene | a JSON file with the figures (body, pose, hands, tags, what each is called, place, color) and the camera |
| Load scene | opens one of those files |

A scene file is the way to keep a whole setup, or to share it. A file that holds one pose alone (`{"pose": …}`)
loads as one figure.

Single poses you want at hand belong in **My poses** instead ([Posing](Posing#my-poses)).
