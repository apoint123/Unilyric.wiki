# :book: Sub Station Alpha v4.00+ 脚本格式规范

> [!NOTE]
> 本文档基于原始 SSA 格式规范（可在 http://www.tcax.org/docs/ass-specs.htm 找到）使用 Google Gemini 翻译而来。ASS/ASS+ 格式的更新和差异部分将用 **粗体** 指出。

---

## **目录**

1.  **概述**
2.  **SSA 脚本的 [区块]**
3.  **SSA 脚本中的行类型**
4.  **[Script Info] 区块：头部信息行**
5.  **[v4+/v4++ Styles] 区块：样式行**
6.  **[Events] 区块：对话事件行**
7.  **[Events] 区块：注释行**
8.  **[Events] 区块：图片事件行**
9.  **[Events] 区块：视频事件行**
10. **[Events] 区块：音频事件行**
11. **[Events] 区块：命令事件行**
12. **附录 A：样式覆盖代码 (特效标签)**
13. **附录 B：内嵌字体/图片编码**

---

## **1. 概述**

本文档中的信息假定您已熟悉 Sub Station Alpha (SSA) 中使用的术语和概念。

1.  **SSA v4.00 脚本格式与早期版本不同**
    SSA v4.00 可以读取旧版本的脚本，但 v4.00 的脚本无法在旧版 SSA 中正确加载。
    脚本格式的一些变化旨在让 v4.00 及之后的所有 SSA 版本都能读取现在及未来的 SSA 脚本。特别是新增的 `Format:` 行，它让 SSA 只读取其识别的信息，并丢弃未来脚本中可能添加的新信息。

2.  **脚本是纯文本 (DOS) 文件**
    这意味着它们可以使用任何文本编辑器手动编辑，但操作时必须小心。SSA 假定脚本遵循本文档中列出的“规则”，任何错误都可能导致脚本加载时出现不可预知的结果。

3.  **脚本被划分为类似“.ini”文件的区块**
    然而，SSA 脚本并非真正的 Windows .ini 文件，因此某些你可能期望的操作是无法完成的。

4.  **每个区块中的大多数行都以某种代码开头——“行描述符”**
    它用于说明该行包含何种信息。描述符以冒号结尾。

5.  **每行中的信息字段由逗号分隔**
    因此，在角色名和样式名中使用逗号是非法的（SSA 会阻止你这样做）。这也使得将 SSA 脚本的部分内容作为 CSV 文件加载到电子表格中，并提取出用于其他字幕程序的信息变得相当容易。

6.  **SSA 不关心事件的输入顺序**
    即使事件完全按相反的顺序输入，SSA 仍然会按正确的时间顺序播放所有内容。也就是说，你不能假定脚本文件中的每一行对话都是按时间顺序排列的。

7.  **格式不正确的行将被忽略**
    SSA 会丢弃任何它不理解的行，并在脚本加载后给出一个警告，告知丢弃的行数。

8.  **行不可分割**
    脚本中的每个条目都将其所有信息包含在单一行中。

9.  **如果脚本中使用了未知的样式，将使用 `*Default` 样式**
    例如，如果从另一个脚本中粘贴了行，但没有相应的样式信息，那么当 SSA 播放该脚本时，将使用默认样式设置。

10. **如果样式指定的字体未安装，将使用 `Arial` 字体代替**
    这种情况可能发生在你并非脚本创建者的情况下——原作者可能安装了你没有的字体。

---

## **2. SSA 脚本中的区块 (Sections)**

一个典型的 ASS 文件结构可以用以下流程图表示：

```mermaid
graph TD
    A([Script Info]) --> B([v4+ Styles]);
    B --> C([Events]);
    C --> D{Fonts?};
    C --> E{Graphics?};
    D -- Yes --> F([Fonts]);
    E -- Yes --> G([Graphics]);
```

#### **`[Script Info]`**
此区块包含脚本的头部信息和常规信息。
**对于 v4 脚本，`[Script Info]` 必须是文件的第一行。**

#### **`[v4 Styles]` / `[v4+ Styles]` (ASS)**
此区块包含脚本所需的所有样式定义。脚本中字幕使用的每种“样式”都应在此处定义。
**[ASS 格式更新]**：ASS 格式使用 `[v4+ Styles]`。

#### **`[Events]`**
此区块包含脚本的所有事件——所有字幕、注释、图片、音频、视频和命令。基本上，你在 Sub Station Alpha 主屏幕“网格”中看到的所有内容都在这个区块。

#### **`[Fonts]`**
如果用户选择在脚本中嵌入非标准字体，此区块将包含文本编码的字体文件。只有 TrueType 字体可以嵌入 SSA 脚本。每个字体文件以单一行开始，格式如下：
```plaintext
fontname: <文件名>
```

- `fontname` 必须是小写。
- `<文件名>` 是 SSA 保存字体文件时将使用的名称。它由以下部分组成：
    - 原始 TrueType 字体名
    - 下划线 `_`
    - 可选的 `B` (如果为粗体)
    - 可选的 `I` (如果为斜体)
    - 一个指定字体编码（字符集）的数字
    - `.ttf`
- 例如：
```plaintext
fontname: chaucer_B0.ttf
fontname: comic_0.ttf
```
`fontname` 行之后是代表构成字体文件的二进制值的可打印字符行。每行长 80 个字符，最后一行可能较短。
这种二进制到可打印字符的转换是一种 Uuencoding 形式，详见“附录 B”。

#### **`[Graphics]`**
如果用户选择在脚本中嵌入任何使用的图片，此区块将包含文本编码的图形文件。二进制图片文件被文本编码，虽然效率不高，但确保了 SSA 脚本仍然可以被任何文本编辑器处理。
每个图形文件以单一行开始，格式如下：
```plaintext
filename: <文件名>
```

- `filename` 必须是小写。
- `<文件名>` 是 SSA 保存图片文件时将使用的名称，与脚本中使用的图片文件名相匹配。
- SSA 会将脚本中的任何文件保存在其程序目录下的 `Pictures` 子目录中。
- `filename` 行之后是编码后的图形文件数据，格式与内嵌字体文件相同。

---

## **3. SSA 脚本中的行类型**

本节简要描述了 SSA 脚本中可能出现的每种行类型。

* `!` 或 `;`：脚本文件中的注释。加载到 SSA 中时不可见。
* `Title:`：脚本的描述。
* `Original Script:`：脚本的原始作者。
* `Original Translation:`：（可选）对话的原始翻译者。
* `Original Editing:`：（可选）原始脚本编辑者。
* `Original Timing:`：（可选）为原始脚本进行时间轴制作的人员。
* `Synch Point:`：（可选）描述脚本应在视频的哪个位置开始播放。
* `Script Updated By:`：（可选）编辑过原始脚本的其他字幕组的名称。
* `Update Details:`：（可选）其他字幕组对原始脚本所做更新的详细信息。
* `ScriptType:`：SSA 脚本格式版本，例如 `V4.00`。**[ASS 格式更新]**: ASS 版本为 `V4.00+`。
* `Collisions:`：确定在防止屏幕上字幕冲突时如何移动字幕（`Normal` 或 `Reverse`）。
* `PlayResY:`：作者播放脚本时使用的屏幕高度。
* `PlayResX:`：作者播放脚本时使用的屏幕宽度。
* `PlayDepth:`：作者播放脚本时使用的颜色深度。
* `Timer:`：脚本的计时器速度，以百分比表示。例如 `100.0000` 表示 100%。
* `WrapStyle:`：**[ASS 格式更新]** 定义默认的换行方式。
* `Style:`：样式定义，用于格式化脚本显示的文本。
* `Dialogue:`：对话事件，即要显示的某些文本。
* `Comment:`：注释事件。它包含与对话、图片、音频、视频或命令事件相同的信息，但在脚本播放期间被忽略。
* `Picture:`：图片事件，SSA 将显示指定的 `.bmp`, `.jpg`, `.gif`, `.ico` 或 `.wmf` 图形。
* `Sound:`：音频事件，SSA 将播放指定的 `.wav` 文件。
* `Movie:`：视频事件，SSA 将播放指定的 `.avi` 文件。
* `Command:`：命令事件，SSA 将在后台执行指定的程序。

---

## **4. [Script Info] 区块：头部信息行**

此区块定义了脚本的元数据。

```ini
[Script Info]
; This is a comment
Title: Neon Genesis Evangelion - Episode 25
Original Script: ANBU-AonE
Original Translation: Takayama
Original Editing: Origin
Original Timing: re-timed by Do-Ever
Synch Point: 00:29.35 (Eva-25 LD)
ScriptType: v4.00+
Collisions: Normal
PlayResY: 600
PlayResX: 800
Timer: 100.0000
WrapStyle: 0
```

* **`;` (分号)**：
    此为脚本文件内的注释，加载到 SSA 中时不可见。分号必须是该行的第一个字符。它取代了旧版本脚本中的 `!:` 行类型。

* **`Title: <文本>`**：
    脚本的描述。如果作者未提供，则自动替换为 `<untitled>`。

* **`Original Script: <文本>`**：
    脚本的原始作者。如果作者未提供，则自动替换为 `<unknown>`。

* **`WrapStyle: <模式>`**：**[ASS 格式更新]**
    定义默认的换行风格。
    - `0`: 智能换行，行宽均匀分布。
    - `1`: 只在 `\N` 处换行。
    - `2`: 不自动换行，`\n` 和 `\N` 都强制换行。
    - `3`: 同 0，但底行会更宽。

---

## **5. [v4+/v4++ Styles] 区块：样式行**

样式定义了字幕的外观和位置。在任何样式行之前，必须有一行 `Format:` 行，它定义了 SSA/ASS 如何解释后续的样式行。

**[ASS 格式更新] ASS `Format` 行字段：**
```plaintext
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
```

#### **字段说明:**

* `Name`: 样式名称。区分大小写，不能包含逗号。
* `Fontname`: 字体名称。
* `Fontsize`: 字体大小。
* `PrimaryColour`: 主要颜色。ASS 中格式为 `&HAABBGGRR` (AA=Alpha, BB=Blue, GG=Green, RR=Red)。
* `Bold`: 粗体 (`-1` 为是, `0` 为否)。
* `Italic`: 斜体 (`-1` 为是, `0` 为否)。
* `Underline`, `StrikeOut`: **(ASS)** 下划线、删除线 (`-1` 为是, `0` 为否)。
* `ScaleX`, `ScaleY`: **(ASS)** 横向/纵向缩放 (百分比)。
* `Spacing`: **(ASS)** 字符间距 (像素)。
* `Angle`: **(ASS)** 旋转角度 (度)。
* `BorderStyle`: 边框样式 (`1`=描边+阴影, `3`=不透明背景框)。
* `Outline`, `Shadow`: 描边宽度、阴影深度 (像素)。
* `Alignment`: 对齐方式。**ASS 中使用小键盘布局 (1-9)**:
    - `7 8 9` (顶)
    - `4 5 6` (中)
    - `1 2 3` (底)
* `MarginL`, `MarginR`, `MarginV`: 左、右、垂直边距 (像素)。
* `Encoding`: 字体编码/字符集。

---

## **6. [Events] 区块：对话事件行**

包含字幕文本、时间以及显示方式。同样，在任何事件行之前，必须有一行 `Format:` 行。

**`Format` 行字段：**
```plaintext
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
```
**示例:**
```ass
Dialogue: 0,0:01:20.31,0:01:22.75,Default,,0,0,0,,What is this?
```

#### **字段说明:**

* `Layer`: **(ASS)** 图层。决定字幕的堆叠顺序。数字越大，图层越靠上。
* `Start`, `End`: 事件开始/结束时间，格式为 `H:MM:SS.ss` (时:分:秒.百分之一秒)。
* `Style`: 使用的样式名称。
* `Name`: 角色名称，仅为信息目的。
* `MarginL`, `MarginR`, `MarginV`: 边距覆盖。
* `Effect`: 过渡效果。
* `Text`: 字幕文本。可以包含换行符 (`\n` 或 `\N`) 和样式覆盖代码（特效标签，位于 `{}` 中）。

---

## **附录 A：样式覆盖代码 (特效标签)**

所有覆盖代码都出现在花括号 `{}` 内，并以反斜杠 `\` 开始。

#### **基本样式**
* `\n`, `\N`: 换行。
* `\b<0|1|weight>`: 粗体。在ASS中，大于1的值可作为字体权重（400=正常, 700=粗体）。
* `\i<0|1>`: 斜体。
* `\u<0|1>`: **(ASS)** 下划线。
* `\s<0|1>`: **(ASS)** 删除线。
* `\bord<width>`: **(ASS)** 边框宽度。
* `\shad<depth>`: **(ASS)** 阴影深度。

#### **字体与颜色**
* `\fn<font name>`: 更改字体。
* `\fs<font size>`: 更改字体大小。
* `\c&H<bbggrr>&` 或 `\1c&H<bbggrr>&`: 主要颜色。
* `\2c`, `\3c`, `\4c`: **(ASS)** 次要、描边、阴影颜色。
* `\alpha&H<aa>&` 或 `\1a&H<aa>&`: **(ASS)** 主要透明度。

#### **定位与旋转**
* `\an<alignment>`: **(ASS)** 对齐方式（小键盘布局）。
* `\pos(<x>, <y>)`: **(ASS)** 定位字幕。
* `\move(<x1>, <y1>, <x2>, <y2>[, <t1>, <t2>])`: **(ASS)** 移动字幕。
* `\fr[x|y|z]<degrees>`: **(ASS)** 沿 x/y/z 轴旋转。`\fr` 默认为 `\frz`。

#### **动态效果**
* `\t([<t1>, <t2>], [<accel>,] <style modifiers>)`: **(ASS)** 样式动态变换。

> [!NOTE]
> 变换的缓动计算公式为：
> $$P = \left( \frac{t - t_1}{t_2 - t_1} \right)^{\text{accel}}$$
> 其中 $t$ 是当前时间， $t_1$， $t_2$ 是起止时间，accel 是加速度因子。

* `\fade(<a1>, <a2>, <a3>, <t1>, <t2>, <t3>, <t4>)`: **(ASS)** 复杂的淡入淡出效果。
* `\fad(<t1>, <t2>)`: **(ASS)** 简单的淡入淡出效果。

#### **绘图与裁切**
* `\p<scale>`: **(ASS)** 开启绘图模式。`\p0` 关闭。
* `\clip(<x1>, <y1>, <x2>, <y2>)`: **(ASS)** 矩形裁切。
* **绘图指令:** (在 `{\p1}` 和 `{\p0}` 之间使用)
    * `m <x> <y>`: 移动到。
    * `l <x> <y>`: 画线到。
    * `b <x1> <y1> <x2> <y2> <x3> <y3>`: 三次贝塞尔曲线。

> [!WARNING]
> 使用 `\t`, `\move`, `\pos` 会忽略字幕的碰撞检测。

---

## **附录 B：内嵌字体/图片编码**

SSA/ASS 的字体和图片内嵌是一种 Uuencoding 形式。它将二进制文件每次取三个字节，并将这 24 位转换为四个 6 位的数字。每个数字加上 33，然后将对应的 ASCII 字符写入脚本文件。

* 加 33 的偏移量意味着编码后的输出中不会出现小写字符。
* 每行编码文件长 80 个字符，最后一行可能更短。
* 内嵌文件没有终止代码。当一个新的 `[区块]` 开始、找到另一个 `filename` 行或到达脚本文件末尾时，文件即被视为完整。
