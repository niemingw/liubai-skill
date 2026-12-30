# Liubai · 留白

[简体中文](README.md) · **English**

**Give the eye a focal point and room to rest.**

Liubai is a skill for generating and editing images. It helps an assistant identify what feels artificial, decide which details to soften and preserve the textures that matter. It works with landscapes, portraits, products, interiors and illustrations. The skill instructions are in Chinese.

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

## Choose a version

| Version | When to use it | Installation |
| --- | --- | --- |
| **Stable** (default) | Everyday generation, editing, critique and prompt rewriting | Create a skill folder named `reduce-ai-look`. Copy only [SKILL.md](SKILL.md), [agents/](agents/) and [assets/](assets/) from the repository root. |
| **P2.4-N Beta** | Try a check for whether an image needs editing, especially around reflections, occlusion and exaggerated shapes | [Download the Beta ZIP](beta/P2.4-N/P2.4-N.zip?raw=true), extract it and install the enclosed [reduce-ai-look](beta/P2.4-N/reduce-ai-look/) folder. |

Both versions use `$reduce-ai-look`. Install one at a time. Back up the installed folder before switching. To return to Stable, replace the Beta folder contents with the three items in the first row. Keep the full repository out of your skills directory. Rendering requires an image generation or editing tool.

**What changes in Beta?** [Two new paragraphs](beta/P2.4-N/reduce-ai-look/SKILL.md#找到最值得动的地方) ask the assistant to consider the intended use and viewing size, check whether a detail distracts from the subject, then verify visible counts and connections. For example, it can leave reeds crossing a bird's body alone. Explicit requests to change a detail still take priority.

## Try it

- **Critique only** · `$reduce-ai-look This is a phone wallpaper. Does it need an edit? Explain your choice and wait before rendering.`
- **Edit a photo** · `$reduce-ai-look Keep the person and the cat. Soften the sparkles on the sea and the dappled shadows on the road. Keep the sunny mood.`
- **Create an image** · `$reduce-ai-look Make a countryside photograph of rice paddies in early summer. A patch of sky reflected in the water should draw the eye.`
- **Rewrite a prompt** · `$reduce-ai-look Keep the bold reds, greens and festive energy of this New Year print. Rewrite the image prompt to give the scene a clear focal point.`

## Stable examples

### Rice paddies in southern China

| Original | Edited with Stable |
| --- | --- |
| ![Crisp mirror images of white walls and seedlings in the water](docs/images/paddy-before.jpg) | ![Ripples break up the reflected walls while a bright cloud remains visible at lower right](docs/images/paddy-after.jpg) |

Here the water benefits from a little more texture. Follow the diagonal bank. Ripples break up the reflections of the walls and seedlings while the cloud at lower right remains one of the brightest spots.

### Fantasy game concept art

| Original | Edited with Stable |
| --- | --- |
| ![Bright specks and sharp stone joints cover the bridge leading to a glowing circular gate](docs/images/gate-before.jpg) | ![Reflections gather under the lamps, drawing attention to the red cloak and the gate](docs/images/gate-after.jpg) |

Follow the bridge from the red cloak to the gate. The wet stones still catch the lamplight, with fewer scattered highlights. Some foreground stonework and moss also disappear. If you like intricate brushwork, ask to keep it.

### How to read these examples

All three source images were AI-generated and edited with an image tool. Results vary across models and runs. Liubai addresses visual qualities and cannot determine an image's origin.

- **Stable renders** · In two blind rounds with eight source images, one reviewer rated six edits more natural than the originals. Against direct editing requests on the same images, Stable scored higher on three, tied on one and scored lower on four. The two Stable examples above were the reviewer's top choices in their sets.
- **Beta edit decisions** · Each version answered the same general request twice for each of 16 images across eight scenes. Stable agreed with one reviewer's edit-or-keep decision 24 out of 32 times and Beta 28 out of 32. Both identified the top priority in 10 of the 18 decisions where the reviewer wanted an edit. This test evaluated plans only. We welcome independent feedback on rendered images.

## Feedback and contributions

Choose **留白反馈 / Liubai feedback** in [GitHub Issues](https://github.com/niemingw/liubai-skill/issues/new/choose) or paste the four lines below into a [blank issue](https://github.com/niemingw/liubai-skill/issues/new). Cases where you preferred the original, saw little difference or disliked an edit are especially helpful.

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
