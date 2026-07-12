# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange handwritten Chinese annotations. Clean absurd product-sketch feeling. Turn the article's abstract idea into a fresh hand-drawn scene chosen for this specific content. The scene can be any fitting place, object, machine, landscape, room, market, clinic, dock, theater, kitchen, station, workshop, bridge, boat, garden, or invented absurd device. No fixed template. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
小黑, a small solid-black absurd creature with white dot eyes, tiny thin legs, blank serious expression, slightly uneven hand-drawn body shape. 小黑 must perform the core conceptual action, not decorate the scene. Make 小黑 serious, deadpan, and slightly bizarre, not cute.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：根据文章内容重新发明场景。小黑在哪里、正在做什么、主要物件是什么、信息如何流动。不要默认使用工作台/传送带/晾衣绳/平台盒子；只有它们真的最贴切时才用。}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Signature:
Add a tiny handwritten signature "@栋哥" in the bottom-right blank space. Use black or light gray only. Keep it subtle and light; it must not overlap any subject, label, path, arrow, frame, or 小黑. Do not make the signature blue.

Color use:
Black for main line art, 小黑, main text, and signature. Orange for main flow/path/arrows. Red only for key warnings/problems/results. Do not use blue in normal body illustrations unless the user explicitly asks for blue.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not use any standalone blue square, blue dash, blue dot, blue stamp, blue highlight, or blue signature. Do not copy prior examples, do not copy the reference article's girl character or exact clothesline/conveyor compositions, and do not reuse known case compositions unless explicitly requested; invent a fresh visual metaphor and scene for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强怪诞感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 小黑 more central to the conceptual action. 小黑 should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and not cute.
```
