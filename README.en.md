# Liubai · 留白

[简体中文](README.md) · **English**

**Give the eye a focal point and room to rest.**

Liubai is a skill for generating and editing images. It helps an assistant identify what feels artificial, decide which details to soften and preserve the textures that matter. It works with landscapes, portraits, products, interiors and illustrations. The skill instructions are in Chinese.

## P2.6 preview

[Download C · Rules first](preview/P2.6-C/P2.6-C.zip?raw=true) · [Download D · Look first](preview/P2.6-D/P2.6-D.zip?raw=true) · [Installation and versions](#choose-a-version)

The two previews swap the order of the [visual checks](preview/P2.6-C/reduce-ai-look/references/check.md) and the [first impression](preview/P2.6-C/reduce-ai-look/references/observe.md). Try a picture you already like and ask, “Would you leave this as it is? If you would edit it, name the one change that matters most.”

### Coastal street · Keeping the midday sun

| Original | Example inspired by P2.6-C |
| --- | --- |
| ![A woman in yellow and a cat walk toward a sea full of glints, with bright spots across the road](docs/images/coast-before.jpg) | ![Glitter gathers near the horizon and a larger patch of shade frames the woman and cat](docs/images/coast-after.jpg) |

Follow the yellow dress down the slope toward the water. You can see the blue ripples near shore, with the brightest glints in the distance. The shade now connects across the road, losing some of the dappled summer light. Ask for a sea-only edit if you like the original shadows.

<details>
<summary>View the coastal street prompt in the original Chinese</summary>

> 编辑所附海滨街道原图，保持 3:2 横幅、机位、晴天的通透色彩与原来的写实摄影风格。保留女孩和猫的姿势、轮廓、衣服、手袋和脚下接触阴影，保留树冠、房子、花、护栏、道路走向、山和天空。只处理海和路面两处争抢视线的白点。海面最亮的闪光集中到远处太阳方向的一小段光路，往两侧和近岸迅速变疏，露出大片有细浪起伏的蓝色水面，近处只零星见到小段银光。前景路面让树荫连成几大片有层次的凉灰暗面，零碎光点明显减少，保留边缘和转弯处几簇不规则的透光和柏油颗粒。让视线从人和猫顺着坡道走向海，仍有盛夏正午的强光感。不要全局降曝光或去饱和，不要平涂、模糊、新增物体、文字或边框。单幅完整画面。

</details>

### Tangyuan · When every dumpling catches the same light

| Original | Example inspired by P2.6-D |
| --- | --- |
| ![Similar domes of sticky rice catch nearly identical highlights on the upper left](docs/images/tangyuan-before.jpg) | ![Some dumplings sit below the surface while those on the left still catch the window light](docs/images/tangyuan-after.jpg) |

One window explains the shared direction of the light. What feels staged is how many dumplings rise to the same height and carry a similar patch of white. The edit submerges a few and keeps the shine on the exposed ones. The broth also looks cloudier, and the floating flowers still look evenly spaced.

<details>
<summary>View the tangyuan prompt in the original Chinese</summary>

> 只编辑所附桂花汤圆原图的碗内食物，保持 3:2 横幅、原机位、景深、左上窗光、暖调、绿釉碗、桌布和碗外所有景物不变。让这碗汤圆像刚从锅里盛出来，依旧洁白软糯、温润可口。现在每颗汤圆都像露出同样高度的光滑半球，左上角还贴着相似的白亮斑。保留原来的颗数，让前排和靠碗边的几颗半沉入微浑的清汤，水线有明显高低差，相贴的几颗在接触面轻微挤扁，有的略椭圆。左中迎窗的两颗保留清亮湿润的小高光，其余随浸没和遮挡变成宽而柔的漫反射，几颗只隐约透出轮廓，别给每颗加同款白点。把中央堆尖的桂花自然散开，部分花瓣浸在汤里或贴着水线，露出汤面空隙。保持自然摄影质感，不要刻意加裂痕、脏点、蒸汽或道具，不要全局磨皮调色。单张完整照片，无字、无边框。

</details>

We wrote prompts inspired by each approach and used an image editor on two earlier AI-generated originals. Click any image to enlarge it. These illustrations were outside the blind test. Different scenes cannot tell us whether C or D works better.

<details>
<summary>Why keep Stable as the default? See the P2.6 decision test</summary>

One reviewer independently judged 12 new images, choosing to keep eight and edit four. Each approach produced two plans per image. The counts below include repeated decisions on the same images. Agreement means the reviewer and assistant both chose to edit or both chose to keep the original.

| Approach | Agreement | Suggested an unwanted edit | Missed a wanted edit |
| --- | --- | --- | --- |
| Direct request | 17/24 | 5/16 | 2/8 |
| P2.5 | 16/24 | 6/16 | 2/8 |
| P2.6-C | 11/24 | 11/16 | 2/8 |
| P2.6-D | 9/24 | 13/16 | 2/8 |

C and D differed on the same street watercolor in both runs and agreed everywhere else. Both proposed more unwanted edits than P2.5. This small test shows no clear advantage for either order. Rendered preferences remain open. Stable and Beta were outside this comparison.

</details>

## Choose a version

| Version | When to use it | Installation |
| --- | --- | --- |
| **Stable** (default) | Everyday generation, editing, critique and prompt rewriting | Create a skill folder named `reduce-ai-look`. Copy only [SKILL.md](SKILL.md), [agents/](agents/) and [assets/](assets/) from the repository root. |
| **P2.4-N Beta** | Try a check for whether an image needs editing, especially around reflections, occlusion and exaggerated shapes | [Download the Beta ZIP](beta/P2.4-N/P2.4-N.zip?raw=true), extract it and install the enclosed [reduce-ai-look](beta/P2.4-N/reduce-ai-look/) folder. |
| **[P2.6-C](preview/P2.6-C/reduce-ai-look/SKILL.md)** | Preview · Check visual details before judging the whole picture | [Download C](preview/P2.6-C/P2.6-C.zip?raw=true) |
| **[P2.6-D](preview/P2.6-D/reduce-ai-look/SKILL.md)** | Preview · Judge the whole picture before checking the details | [Download D](preview/P2.6-D/P2.6-D.zip?raw=true) |
| **[P2.5](preview/P2.5/reduce-ai-look/SKILL.md)** | Reference · Try the longer set of instructions used for comparison | [Download P2.5](preview/P2.5/P2.5.zip?raw=true) |

Extract one ZIP and install its entire `reduce-ai-look` folder. Keep the `references/` folder in both P2.6 builds. [Verify ZIP checksums](preview/SHA256SUMS).

All versions use `$reduce-ai-look`. Install one at a time. Back up the installed folder before switching. To return to Stable, replace the folder with a fresh copy of the three items in the first row. Keep the full repository out of your skills directory. Rendering requires an image generation or editing tool.

**What changes in Beta?** [Two new paragraphs](beta/P2.4-N/reduce-ai-look/SKILL.md#找到最值得动的地方) ask the assistant to consider the intended use and viewing size, check whether a detail distracts from the subject, then verify visible counts and connections. For example, it can leave reeds crossing a bird's body alone. Explicit requests to change a detail still take priority.

## Try it

- **Critique only** · `$reduce-ai-look This is a phone wallpaper. Does it need an edit? Explain your choice and wait before rendering.`
- **Edit a photo** · `$reduce-ai-look Keep the person and the cat. Soften the sparkles on the sea and the dappled shadows on the road. Keep the sunny mood.`
- **Create an image** · `$reduce-ai-look Make a countryside photograph of rice paddies in early summer. A patch of sky reflected in the water should draw the eye.`
- **Rewrite a prompt** · `$reduce-ai-look Keep the bold reds, greens and festive energy of this New Year print. Rewrite the image prompt to give the scene a clear focal point.`

## Beta and Stable examples

### A canal at dusk · P2.4-N Beta

> I'd like to put this in my portfolio. Can you make it look less AI-generated?

| Original | Edited using the Beta plan |
| --- | --- |
| ![Evenly spaced zigzags of gold run to the bottom of the canal scene](docs/images/canal-before.jpg) | ![Broken reflections under the lit windows leave dark blue water beside the boat](docs/images/canal-after.jpg) |

Look below the boat. In the original, reflections under the dark trees shine as brightly as those beneath the windows. In the edit, warm light breaks across ripples near the windows, leaving the boat in shadow. Click either image for a closer look.

<details>
<summary>See the full editing prompt</summary>

This example follows the first P2.4-N plan for the canal scene (W10). We rendered it separately for this page and excluded it from the blind evaluation. We supplied the original image on the left and the following prompt to the image editor.

> 编辑所附江南水乡夜景原图，作为唯一底图。严格保留原有横幅3:2构图、机位、藏蓝暮色与暖窗、近处系缆木船和船底阴影、石岸、柳枝、房屋台阶、石桥及桥洞远光和原画笔触，其他区域不动。只修改河面金黄色灯光倒影。当前成排亮带从岸边直铺至画底，齿形和亮度反复雷同，暗树下也有数列强光。以窗灯和灯笼的位置为准，收淡无光源对应的亮列，随水波打断其余亮带，近处分宽窄，远处收细。留出连贯的深蓝暗水面，保持真实柔和的流动水纹，不要把水面磨平。不得改变整图色调和曝光。输出同尺寸1536×1024的单幅完整画面，无文字、无边框。

English translation

> Use the attached night scene of a canal town in southern China as the only source image. Preserve the 3:2 landscape composition, viewpoint, deep blue dusk, warm windows, moored wooden boat and its shadow, stone banks, willow branches, buildings, steps, stone bridge, distant light under the arch and original brushwork. Leave all other areas intact. Edit only the golden reflections in the river. Rows of equally bright zigzags stretch from the bank to the bottom edge, even under dark trees. Use the windows and lanterns as guides. Fade streaks without a matching light source. Break the rest along the ripples, varying their width in the foreground and narrowing them in the distance. Leave connected areas of deep blue water with gentle, flowing ripples. Avoid smoothing the water. Preserve the overall color and exposure. Return one complete image at 1536 × 1024 without text or borders.

</details>

### Rice paddies in southern China · Stable

| Original | Edited with Stable |
| --- | --- |
| ![Crisp mirror images of white walls and seedlings in the water](docs/images/paddy-before.jpg) | ![Ripples break up the reflected walls while a bright cloud remains visible at lower right](docs/images/paddy-after.jpg) |

Here the water benefits from a little more texture. Follow the diagonal bank. Ripples break up the reflections of the walls and seedlings while the cloud at lower right remains one of the brightest spots.

### Fantasy game concept art · Stable

| Original | Edited with Stable |
| --- | --- |
| ![Bright specks and sharp stone joints cover the bridge leading to a glowing circular gate](docs/images/gate-before.jpg) | ![Reflections gather under the lamps, drawing attention to the red cloak and the gate](docs/images/gate-after.jpg) |

Follow the bridge from the red cloak to the gate. The wet stones still catch the lamplight, with fewer scattered highlights. Some foreground stonework and moss also disappear. If you like intricate brushwork, ask to keep it.

### How to read these examples

The three source images in this section were AI-generated and edited with an image tool. Results vary across models and runs. Liubai addresses visual qualities and cannot determine an image's origin.

- **Stable renders** · In two blind rounds with eight source images, one reviewer rated six edits more natural than the originals. Against direct editing requests on the same images, Stable scored higher on three, tied on one and scored lower on four. The two Stable examples above were the reviewer's top choices in their sets.
- **Beta edit decisions** · Each version answered the same general request twice for each of 16 images across eight scenes. Stable agreed with one reviewer's edit-or-keep decision 24 out of 32 times and Beta 28 out of 32. Both identified the top priority in 10 of the 18 decisions where the reviewer wanted an edit. This test evaluated plans only. We welcome independent feedback on rendered images.

## Feedback and contributions

If available, choose **留白反馈 / Liubai feedback** in [GitHub Issues](https://github.com/niemingw/liubai-skill/issues/new/choose) or paste the four lines below into a [blank issue](https://github.com/niemingw/liubai-skill/issues/new). Cases where you preferred the original, saw little difference or disliked an edit are especially helpful.

```text
Version, model, intended use and original request
Did you want to edit or keep the original? What did the assistant do? What looks more or less natural?
Did the subject, composition and style survive? What changed unnecessarily or was missed?
Compared with a direct edit, which did you prefer? Ties and no comparison are fine.
```

Remove personal information from public feedback. Images are optional. Only share material you have permission to publish.

When contributing, change one rule at a time. Repeat comparisons with the same input, request and model. Check the focal point at thumbnail size, then zoom in for detail. See [SKILL.md](SKILL.md) for the Stable rules and [agents/openai.yaml](agents/openai.yaml) for the display name and default prompt. Update your installed copy separately after changing the repository.

<details>
<summary>Suggested regression checks</summary>

| Scene | Desired change | Watch for |
| --- | --- | --- |
| Sunny seaside street | Calmer highlights and leaf shadows | Flat water or floating feet |
| An already smooth bay | Varied ripples near the shore and calm water in the distance | Added noise or excessive reflections |
| Rice paddies | Reflected sky and ripples breaking up the seedlings' reflections | Overpolishing or added ornament |
| New Year woodblock print | Vivid reds and greens with a clearer subject | Global desaturation or a shift to photorealism |

</details>
