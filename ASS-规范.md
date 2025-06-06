# ASS 格式规范文档

> [!IMPORTANT]
> 本文档旨在详细说明 UniLyric 在处理 ASS 字幕文件时，如何解析和利用其各个字段，以及在生成 ASS 文件时如何填充这些字段。

---

## 1. ASS 文件基本结构

ASS 文件是纯文本文件，通常包含以下主要区块：

-   **`[Script Info]`**: 包含关于脚本的全局信息，如标题、原始编辑者、脚本类型、播放分辨率等。
-   **`[V4+ Styles]`** (或 `[V4 Styles]`): 定义了字幕事件可以使用的各种样式。
-   **`[Events]`**: 包含实际的字幕行（Dialogue）和注释行（Comment），以及它们的显示时间、样式、文本内容等。
-   **`[Fonts]`** 和 **`[Graphics]`**: 用于嵌入字体和图片（UniLyric 当前 **不处理** 这两个区块）。

> [!TIP]
> UniLyric 主要使用 `[V4+ Styles]`和 `[Events]`区块。

---

## 2. `[Script Info]` 区块

此区块包含脚本的元信息。

### UniLyric 使用情况：

* **解析 (Reading)**:
    * [x] UniLyric 当前 **不会** 使用该区块的信息

* **生成 (Writing)**:
    * [x] 生成 ASS 文件时，会写入固定的 `[Script Info]` 内容：
    ```ini
    [Script Info]
    ScriptType: v4.00+
    PlayResX: 1920
    PlayResY: 1440
    ```
    * [ ] 此区块内的元数据（如 `Title` 等）目前不直接生成到此区块，而是通过 `[Events]` 区块的 `Comment` 行来承载。

---

## 3. `[V4+ Styles]` 区块

此区块定义了字幕的显示样式。每行以 `Style:` 开头，后跟一系列逗号分隔的参数。

### UniLyric 使用情况：

* **解析**:
    * [x] UniLyric 在解析 `[Events]` 区块的 `Dialogue` 或 `Comment` 行时，会读取其 `Style` 字段。
    * [x] UniLyric 会根据 `Style` 字段的值来判断行的主要用途：
        * `orig`: 视为 **主歌词行** 或 **背景歌词行**。具体是主歌词还是背景歌词，会进一步结合 `Actor` 字段的内容来判断。
        * `ts`, `trans`: 被视为 **主翻译行**。
        * `bg-ts`: 被视为 **背景歌词的翻译行**。
        * `roma`: 被视为 **主罗马音行**。
        * `bg-roma`: 被视为 **背景歌词的罗马音行**。
        * `meta`: 被视为 **元数据注释行**，用于承载键值对形式的元信息。元数据行的开始时间和结束时间 **必须为 `0:00:00.00`**。
    * [ ] UniLyric **不读取** 样式定义的具体参数（如字体、颜色、边框等），仅依赖样式名称进行分类。

* **生成**:
    * [x] UniLyric 会在生成的 ASS 文件中写入一组 **预定义的样式**：
    ```ass
    [V4+ Styles]
    Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
    Style: Default,Arial,100,&H00FFFFFF,&H000000FF,&H00000000,&H00000000,0,0,0,0,100,100,0,0,1,2,1,2,10,10,10,1
    Style: orig,Arial,100,&H00FFFFFF,&H000000FF,&H00000000,&H00000000,0,0,0,0,100,100,0,0,1,2,1,2,10,10,10,1
    Style: ts,Arial,60,&H00D3D3D3,&H000000FF,&H00000000,&H00000000,0,0,0,0,100,100,0,0,1,1,1,2,10,10,60,1
    Style: roma,Arial,60,&H00D3D3D3,&H000000FF,&H00000000,&H00000000,0,0,0,0,100,100,0,0,1,1,1,2,10,10,60,1
    Style: bg-ts,Arial,55,&H00A0A0A0,&H000000FF,&H00000000,&H00000000,0,0,0,0,100,100,0,0,1,1,1,2,10,10,80,1
    Style: bg-roma,Arial,55,&H00A0A0A0,&H000000FF,&H00000000,&H00000000,0,0,0,0,100,100,0,0,1,1,1,2,10,10,80,1
    Style: meta,Arial,50,&H00C0C0C0,&H000000FF,&H00000000,&H00000000,0,0,0,0,100,100,0,0,1,1,0,1,0,0,0,1
    ```
    * [ ] UniLyric **暂时不提供** 自定义或从源文件读取并保留样式定义的功能。

---

## 4. `[Events]` 区块

这是 ASS 文件中最重要的部分，包含了实际的字幕数据。每行通常以 `Dialogue:` 或 `Comment:` 开头。

UniLyric 解析时使用的 `Format` 行通常是：
```plaintext
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
```

### UniLyric 使用情况：

* **`Layer` (图层)**:
    * **解析**: **忽略这些值**。
    * **生成**: 固定写入 `0`。

* **`Start` (开始时间), `End` (结束时间)**:
    * **格式**: `H:MM:SS.CS` (小时:分钟:秒.厘秒)。
    * **解析**: 将这两个字段的字符串值转换为 **毫秒 (u64)**。这是确定歌词时间轴的关键。
    * **生成**: 将内部存储的毫秒时间戳转换回 `H:MM:SS.CS` 格式。

* **`Style` (样式名)**:
    * **解析**: **极其关键**。UniLyric 依赖此字段来区分主歌词、背景歌词、翻译、罗马音和元数据行。
    * **生成**: 根据歌词内容，分配预定义的样式名（`orig`, `ts`, `roma`, `bg-ts`, `bg-roma`, `meta`）。

* **`Name` (ASS中也称 Actor，角色名或说话人)**:
    * **解析**: UniLyric 会从中提取多种信息：
        * **演唱者角色 (`ActorRole`)**:
            * 识别 `v1`, `Vocal1`, `左` (映射到 `ActorRole::Vocal1`)。
            * 识别 `v2`, `Vocal2`, `右`, `x-duet`, `x-anti` (映射到 `ActorRole::Vocal2`)。
            * 识别 `x-bg`, `背` (映射到 `ActorRole::Background`)。
            * 识别 `v1000`, `合` (映射到 `ActorRole::Chorus`)。
        * **语言代码**: 当 `Style` 为翻译行时，会尝试提取 `x-lang:xx` 形式的语言代码。
        * **标记行 (`MarkerInfo`)**: 如果 `Actor` 字段包含 `x-mark`，则该行被视为一个标记行。
        * **歌曲组成部分 (`Songpart`)**: 解析 `itunes:song-part="verse 1"` 这样的标签。在转换为 TTML 时，拥有该标签的行直到下一拥有该标签的行之间都会包含在拥有 `itunes:song-part` 属性的 `<div>` 标签中。

    * **生成**:
        * 对于 **主歌词行**，`Actor` 字段的值基于转换源生成，通常是 `v1`, `v2`, `v1000` 等。
        * 对于 **背景歌词行**，`Actor` 字段通常固定为 `x-bg`。
        * 对于 **翻译行**，如果内部有语言代码信息，会生成如 `x-lang:en` 的 `Actor` 字段。

> [!WARNING]
> 多个标签必须使用空格分开，例如 `v1 itunes:song-part="Verse"`

* **`MarginL, MarginR, MarginV` (左、右、垂直边距)**:
    * **解析**: **忽略这些值**。
    * **生成**: 固定写入 `0,0,0`。

* **`Effect` (效果)**:

> [!WARNING]
> 如果此字段 **非空** 且 **不等于** (不区分大小写) `"karaoke"`，UniLyric **会跳过** 该行。  


* **解析**: 其他特效字符串（如 ASS 的各种排版和动画指令）**不会被解析或保留**。
* **生成**: 对于所有生成的 `Dialogue` 事件，此字段 **固定为空**。

* **`Text` (文本内容)**:
    * **对于歌词行 (`orig`样式)**: UniLyric 解析文本中的 **逐字时间标签 `{\kXX}`** 以提取逐字信息。
    * **对于翻译行、罗马音行**: 直接提取纯文本内容。
    * **对于元数据行 (`meta` 样式的 `Comment`)**: 文本内容应为 `key: value` 格式。所有支持的元数据值参见下表。
    * **其他ASS内联标签**: 除 `{\kXX}` 外，文本中的其他 ASS 内联标签（如 `\c`, `\fs` 等）**不会被特殊解析**，它们会被视为普通文本。

### UniLyric 项目支持的 ASS 元数据

> [!NOTE]
> 多个值请创建多个元数据行

| 元数据键 | 值示例 | 来源和说明 |
| :--- | :--- | :--- |
| `title` | `歌曲标题` | 来自 `meta` 样式的 `Comment` 行。格式为 `title: 歌曲标题`。 |
| `artists` | `艺术家名` | 来自 `meta` 样式的 `Comment` 行。格式为 `artists: 艺术家名`。 |
| `album` | `专辑名` | 来自 `meta` 样式的 `Comment` 行。格式为 `album: 专辑名`。 |
| `appleMusicId` | `123456789` | 来自 `meta` 样式的 `Comment` 行。用于关联 Apple Music ID。 |
| `ncmMusicId` | `123456789` | 来自 `meta` 样式的 `Comment` 行。用于关联网易云音乐 ID。 |
| `qqMusicId` | `123456789` | 来自 `meta` 样式的 `Comment` 行。用于关联 QQ 音乐 ID。 |
| `spotifyId` | `123456789` | 来自 `meta` 样式的 `Comment` 行。用于关联 Spotify 音乐 ID。 |
| `isrc` | `CN123456789` | 来自 `meta` 样式的 `Comment` 行。用于关联 ISRC 号码。 |
| `ttmlAuthorGithub` | `108002475` | 来自 `meta` 样式的 `Comment` 行。记录逐词歌词作者 GitHub ID。 |
| `ttmlAuthorGithubLogin` | `apoint123` | 来自 `meta` 样式的 `Comment` 行。记录词歌词作者 GitHub 用户名。 |
| `songwriter` | `作词者A` | 来自 `meta` 样式的 `Comment` 行。记录词曲作者信息。 |
| `lang` | `zh-CN` | 来自 `meta` 样式的 `Comment` 行。定义歌词主要语言。 |
| `v1` | `歌手A` | 来自 `meta` 样式的 `Comment` 行。定义角色 `v1` 的实际演唱者名称。 |
| `v2` | `歌手B` | 来自 `meta` 样式的 `Comment` 行。定义角色 `v2` 的实际演唱者名称。 |
| `x-lang` | `zh-CN` | 用于定义翻译语言。来自翻译行 (`ts`, `bg-ts` 样式) 的 `Actor` 字段。格式为 `x-lang:zh-CN`。 |
| `itunes:song-part`| `Verse` 或 `Chorus` | 来自任意行的 `Actor` 字段。用于标记歌曲的组成部分，如主歌、副歌。 |
| `x-mark` | `(无值)` | 来自任意行的 `Actor` 字段。用于标记行内容。 |

你可以直接复制以下包含了所有可用元数据的内容：

```
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,songwriter:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,musicName:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,artists:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,album:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,ncmMusicId:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,qqMusicId:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,spotifyId:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,appleMusicId:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,isrc:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,ttmlAuthorGithub:[替换为你的 Github ID]
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,ttmlAuthorGithubLogin:[替换为你的 Github 用户名]
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,lang:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,v1:
Comment: 0,0:00:00.00,0:00:00.00,meta,,0,0,0,,v2:
```

---

## 5. ASS 特效标签

ASS 格式支持在 `Text` 字段中使用多种内联标签来覆盖样式或实现特效。

### UniLyric 使用情况：

* **`{\kXX}` (卡拉OK，逐字高亮)**:
    * **解析**: **核心支持**。UniLyric 专门解析此标签，以提取逐字时间信息。
    * **生成**: **核心支持**。UniLyric 会根据歌词的时间信息重新生成此标签。

* **其他所有内联标签** (例如: `\c`, `\alpha`, `\fs`, `\fn`, `\b`, `\pos` 等):

> [!WARNING]
> 这些标签在解析时 **会丢失**。  

* **生成**: 在生成 ASS 文件时，这些复杂的内联标签 **不会被重新生成**。

## 6. 其他信息

* **背景和翻译行的处理**

    * 背景、翻译和罗马音行默认会附加到 **前一行** 主歌词上，你可以使用此特性来决定转换为 TTML 时背景歌词行被附加到哪一主歌词行上。

    * UniLyric 当前 **不支持** 多语言翻译。若有多语言翻译需求，请使用由 ranhengzhang 编写的 [Aegisub 自动化脚本](https://github.com/ranhengzhang/amll-ttml-db-raw-data)

    * UniLyric 当前 **不支持** 振假名标记。若有振假名标记需求，请使用由 ranhengzhang 编写的 [Aegisub 自动化脚本](https://github.com/ranhengzhang/amll-ttml-db-raw-data)

* **示例 ASS 文件**

    * 你可以在[这里](https://gist.github.com/apoint123/90a106a062d358c1e254170d159211b4)找到一份示例 ASS 文件

* **ASS 完整规范文件**

    * 你可以在[这里](https://github.com/apoint123/Unilyric/wiki/Sub-Station-Alpha-v4.00--%E8%84%9A%E6%9C%AC%E6%A0%BC%E5%BC%8F%E8%A7%84%E8%8C%83)找到 ASS 的完整规范文件