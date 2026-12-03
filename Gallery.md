# Gallery

What the panel sent to ControlNet (left: the **3D model** output) and what Anima made of it (right). Every picture
is a turbo Anima merge at 832 × 1216, Euler, 8 steps, Simple, CFG 1, seed 1234, the `anima_3dpose_6200` ControlNet at
weight 1, and the prompt below it: the base prompt plus what **Send** added. Jump to [One figure](#one-figure),
[Two figures](#two-figures) or [Bodies](#bodies).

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

## Bodies

The same pose (Contrapposto, ¾) on six bodies, made with 0.1.0, which still had a **Weight** slider. Left: the **3D
model** picture. Middle: the base prompt alone. Right: the same prompt with words for the body. Same seed in both, so
only the words change.

Without words, all four women come out with the same slim body and both men as a slim young man: the 3D pose
ControlNet copies the pose and the proportions, not the shape. The words do that part, so 0.1.1 dropped the slider:
give the body in the prompt (or in **Called**, with several figures).

### Slim

The 3D body: Slim woman, Weight 0.25.

![Slim woman: the 3D model picture, the base prompt and the prompt with body words](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/body_slim.jpg)

Base prompt:

```text
masterpiece, best quality, 1girl, solo, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

With the body:

```text
masterpiece, best quality, 1girl, solo, slim, skinny, thin arms, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

Already slim without the words; they change little.

### Curvy

The 3D body: Adult woman, Weight 0.5.

![Adult woman: the 3D model picture, the base prompt and the prompt with body words](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/body_adult.jpg)

Base prompt:

```text
masterpiece, best quality, 1girl, solo, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

With the body:

```text
masterpiece, best quality, 1girl, solo, curvy, wide hips, thick thighs, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

The 3D body is average: the curves come only from the words.

### Plump

The 3D body: Plump woman, Weight 0.8.

![Plump woman: the 3D model picture, the base prompt and the prompt with body words](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/body_plump.jpg)

Base prompt:

```text
masterpiece, best quality, 1girl, solo, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

With the body:

```text
masterpiece, best quality, 1girl, solo, plump, curvy, wide hips, thick thighs, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

Without the words she comes out as slim as the others.

### Fat

The 3D body: Plump woman, Weight 1 (the most).

![Plump woman: the 3D model picture, the base prompt and the prompt with body words](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/body_heavy.jpg)

Base prompt:

```text
masterpiece, best quality, 1girl, solo, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

With the body:

```text
masterpiece, best quality, 1girl, solo, fat, chubby, belly, thick arms, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

Only the words bring the belly and the weight.

### Muscular

The 3D body: Adult man, Weight 0.5.

![Adult man: the 3D model picture, the base prompt and the prompt with body words](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/body_man.jpg)

Base prompt:

```text
masterpiece, best quality, 1boy, solo, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

With the body:

```text
masterpiece, best quality, 1boy, solo, muscular male, abs, pectorals, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

Without the words, a slim young man; with them, the muscles.

### Big and muscular

The 3D body: Big man, Weight 0.8.

![Big man: the 3D model picture, the base prompt and the prompt with body words](https://raw.githubusercontent.com/wiki/eduardoabreu81/sd-pose-3d-neo/images/body_bigman.jpg)

Base prompt:

```text
masterpiece, best quality, 1boy, solo, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

With the body:

```text
masterpiece, best quality, 1boy, solo, muscular male, broad shoulders, biceps, thick arms, large pectorals, full body, tank top, shorts, sneakers, simple background, white background, standing, contrapposto
```

The 3D body is wider, the picture is not: the size comes from the words.
