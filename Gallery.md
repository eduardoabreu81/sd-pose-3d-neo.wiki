# Gallery

What the panel sent to ControlNet (left: the **3D model** output) and what Anima made of it (right). Every picture
is a turbo Anima merge at 832 × 1216, Euler, 8 steps, Simple, CFG 1, seed 1234, the `anima_3dpose_6200` ControlNet at
weight 1, and the prompt below it: the base prompt plus what **Send** added.

> The 3D pictures on the left were rendered again from the same scenes for this page.

## One figure

Base prompt: `1girl, solo, school uniform, simple background, white background`. Send added the pose's tags and the camera's.

### Hands on hips · ¾

![Hands on hips, ¾ view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00172.jpg)

```text
1girl, solo, school uniform, simple background, white background, standing, hands on hips
```

### Arms crossed · Front

![Arms crossed, Front view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00173.jpg)

```text
1girl, solo, school uniform, simple background, white background, standing, crossed arms, straight-on
```

### Waving · Front

![Waving, Front view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00174.jpg)

```text
1girl, solo, school uniform, simple background, white background, standing, waving, straight-on
```

### Thinking · ¾

![Thinking, ¾ view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00175.jpg)

```text
1girl, solo, school uniform, simple background, white background, standing, hand on own chin, thinking
```

### Jumping · Front

![Jumping, Front view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00176.jpg)

```text
1girl, solo, school uniform, simple background, white background, jumping, arms up, straight-on
```

### Punching · Side

![Punching, Side view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00177.jpg)

```text
1girl, solo, school uniform, simple background, white background, punching, from side
```

### Kicking · Side

![Kicking, Side view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00178.jpg)

```text
1girl, solo, school uniform, simple background, white background, kicking, from side
```

### Hugging knees · ¾

![Hugging knees, ¾ view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00179.jpg)

```text
1girl, solo, school uniform, simple background, white background, sitting, hugging own legs
```

### Seiza · Front

![Seiza, Front view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00180.jpg)

```text
1girl, solo, school uniform, simple background, white background, seiza, straight-on
```

### On one knee · Side

![On one knee, Side view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00181.jpg)

```text
1girl, solo, school uniform, simple background, white background, on one knee, from side
```

### Lying on stomach, feet up · ¾

![Lying on stomach, feet up, ¾ view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00182.jpg)

```text
1girl, solo, school uniform, simple background, white background, lying, on stomach, feet up, head rest
```

### Hands behind head · Top

![Hands behind head, Top view: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00183.jpg)

```text
1girl, solo, school uniform, simple background, white background, standing, arms behind head, from above
```

## Two figures

Base prompt: `school uniform, simple background, white background` (the last one without the uniform). Send added how many
at the start and one sentence per figure at the end. See [The Prompt](The-Prompt#several-figures).

### Side by side

Waving + Peace sign, two Anime girl bodies, Front view.

![Side by side: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00199.jpg)

```text
2girls, school uniform, simple background, white background. At left, a girl, standing, waving. At right, a girl, standing, v, hand up. straight-on.
```

### A fight

Punching (Adult man, turned 90°) + Fighting stance (Adult woman, turned −90°), Front view.

![A fight: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00200.jpg)

```text
1boy, 1girl, school uniform, simple background, white background. At left, a man, punching. At right, a woman, fighting stance. from side.
```

### Sitting and standing

Sitting cross-legged (Adult woman) + Hands on hips (Adult man), ¾ view.

![Sitting and standing: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00201.jpg)

```text
1boy, 1girl, school uniform, simple background, white background. At left, a woman, sitting, indian style. At right, a man, standing, hands on hips.
```

### Back to back

Arms crossed on both, an Adult man and an Adult woman turned away from each other, Front view.

![Back to back: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00202.jpg)

```text
1boy, 1girl, school uniform, simple background, white background. At left, a woman, standing, crossed arms. At right, a man, standing, crossed arms. from side.
```

The arms and the turn came through, but the two stand apart instead of touching: back to back is hard for Anima
whatever the picture, and is worth saying in the prompt too.

### Called

Hands behind back (Adult man, called *an old man in a suit*) + Waving (Child, called *a little girl in a yellow dress*), Front view.

![Called: the 3D model picture and the generation](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/pair_00203.jpg)

```text
2boys, simple background, white background. At left, an old man in a suit, standing, arms behind back. At right, a little girl in a yellow dress, standing, waving. straight-on.
```

Made before 0.1.0 counted a figure by what it is called: the panel now starts this prompt with `1boy, 1girl`.
