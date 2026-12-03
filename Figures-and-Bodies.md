# Figures and Bodies

## Figures

The tabs at the top of the **Figure** section are the figures: **1**, **2**… Press **+** to add one (up to 4). It
comes standing, beside the others, with the body of the figure you were on. **✕** removes the selected figure.
Clicking a figure in the 3D view selects it too.

Each figure has its own color (the swatch at the right of the tabs). The colors tell the figures apart in the 3D
model picture.

## Body

The body is MakeHuman's base mesh, shaped by sliders:

| Slider | Range |
| --- | --- |
| Height (cm) | 90 to 210 |
| Woman / man | 0 = woman, 1 = man |
| Child / adult | 0 = child, 1 = adult |
| Head size | 0.85 to 1.4 (bigger heads look more anime) |

**Body preset** sets them all at once: Adult woman, Adult man, Anime girl, Anime boy, Teen, Child.

The 3D pose ControlNet copies the pose and the proportions (how tall, how long the limbs, how big the head), not the
shape of a body: thin, plump or muscular, the picture comes out the same. So there is no weight (0.1.0 had one; a scene
saved with it still loads, without it). Write the shape in the prompt: muscular, plump, wide hips, flat chest… The
[Gallery](Gallery#bodies) shows six bodies with and without those words.

## Called

What the prompt calls this figure when there are several. Left empty, it comes from the body:

| Body | Called |
| --- | --- |
| Woman / man below 0.5, adult | a woman |
| Woman / man below 0.5, younger | a girl |
| Woman / man 0.5 or more, adult | a man |
| Woman / man 0.5 or more, younger | a boy |

Write anything else: *a nurse*, *an old man in a suit*, *a little girl in a yellow dress*. When the name says girl or
boy (girl, woman, lady, queen, mother… or boy, man, king, father…), that is what the figure counts as in
`1boy, 1girl`, whatever its body. A Child body called *a little girl* counts as a girl.

See [The Prompt](The-Prompt) for where this goes.
