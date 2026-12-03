# The Prompt

On **Send to ControlNet**, the panel also writes what the pose is into the prompt, in the tags Anima (and other
anime models) understand. The **Output** section shows what it will add, as **Start:** and **End:**, and updates as
you change the pose, the camera or the prompt. Untick **Add to the prompt on Send** to leave the prompt alone.

## One figure

The figure's tags and the camera's go at the end of the prompt:

```text
school uniform, white background, standing, crossed arms, from side
```

Tags the prompt already has are not added twice.

## Several figures

With 2 to 4 figures:

- **At the start**: how many of each, from the figures' bodies or what they are called: `1boy, 1girl`, `2girls`…
  Left out when the prompt already says how many (`1girl`, `2boys`, `multiple girls`, `solo`…).
- **At the end**: one sentence per figure, from left to right as the camera sees them, with where it stands, what it
  is called and its tags. The camera's tags, when all the figures share them, come last.

```text
1boy, 1girl, school uniform, white background. At left, a woman, sitting, indian style. At right, a man, standing, hands on hips.
```

| Figures | Places |
| --- | --- |
| 2 | at left, at right |
| 3 | at left, in the center, at right |
| 4 | at far left, at left, at right, at far right |

Why sentences: tested on Anima, with all the figures' tags in one list the poses and the genders got mixed (the man
sat, the woman stood). Places keep who is who; a sentence per figure keeps each pose with its figure.

![Five two-figure scenes on Anima](https://raw.githubusercontent.com/eduardoabreu81/sd-pose-3d-neo/main/.github/images/two-figures.jpg)

Each scene large, next to the 3D picture it was made from and with its whole prompt, is in the [Gallery](Gallery#two-figures).

What to call each figure is set in **Called** ([Figures and Bodies](Figures-and-Bodies#called)): *an old man in a
suit*, *a little girl in a yellow dress*… Clothes and looks of one figure belong there, not in the rest of the prompt,
where they would go to everyone.

## The camera's tags

From where the camera is, compared to where the figure's hips face:

| Tag | When |
| --- | --- |
| `from behind` | the camera is turned more than 135° from the figure's front |
| `from side` | more than 55° |
| `from above` | the camera is more than 30° above the figure |
| `from below` | more than 20° below |
| `straight-on` | in front (within 20°) and level (within 15°) |

Between those (a ¾ view, for example), nothing is added.

## Sending again

Send again after a change and what was added last time comes out first, then the new text goes in. Only the exact
text the panel added comes out: once you edit it, it is yours and stays.

## Tips

- Edit a figure's **Tags** when you pose it by hand: the preset's tags describe the preset.
- Poses Anima finds hard (back to back, for example) can need a word in the prompt even with the right picture.
