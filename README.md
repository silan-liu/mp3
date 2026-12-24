# mp3

AI 原创音乐单曲资产库 -- 用于管理和沉淀从主题构思、歌词与 Style Prompt、MP3 音频成品到 1:1 配套封面图的完整创作档案。

## 作品目录

| 歌名 | 目录 | 曲风与节奏 | 核心情绪 | 制作工具 | 创作日期 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 把晴天装进口袋 | [`pocket-of-sunshine/`](./pocket-of-sunshine/) | 华语独立流行 · 约 118 BPM | 轻快、阳光、温暖、充满幸福感 | MiniMax Audio（Music-3.0） | 2026-12-24 |

## 仓库结构

每首单曲使用独立的英文短名目录 `<song-slug>/` 管理，固定包含 5 个标准文件：

```text
.
├── AGENTS.md                        # 项目级 AI 协作入口与约定
├── README.md                        # 仓库说明与作品索引
├── workflows/
│   └── ai-song-production.md        # 从主题到 MP3 与封面的六步制作工作流与模板
└── <song-slug>/                     # 单曲独立目录（如 pocket-of-sunshine/）
    ├── meta.txt                     # 创作档案（歌名、主题、情绪、曲风、工具）
    ├── style-prompt.txt             # 英文主版 + 中文参考版 Style Prompt
    ├── lyrics.txt                   # 带标准段落标签的完整歌词
    ├── song.mp3                     # 最终选定的 MP3 音频成品
    └── cover.jpg                    # 1:1 正方形单曲封面图（无文字纯画面）
```

## 创作工作流

单曲制作遵循标准化六步流程，详见 [`workflows/ai-song-production.md`](./workflows/ai-song-production.md)：

1. **主题与情绪锚定**：确定画面意象、情绪分寸、曲风 BPM、人声定位与 `<song-slug>`。
2. **高韵律歌词撰写**：短句锁拍、主歌一二段等字数对齐、副歌强化句中与句尾押韵，歌词区不混入括号舞台说明。
3. **Style Prompt 编写**：同步准备英文主版与中文参考版，按固定公式组合且不堆砌冲突风格。
4. **平台生成与挑版**：默认使用 MiniMax Audio 网页版（`Music-3.0`）抽卡 2--3 版，选出最优成品落盘为 `song.mp3`（兼容 Suno 等平台）。
5. **氛围感封面设计**：先对齐视觉隐喻方向、拒绝直白图解歌名，生成 1:1 无字封面图并视觉自检后定稿为 `cover.jpg`。
6. **单曲归档**：核对 5 文件齐备，按需写入 ID3 元信息与内嵌封面／歌词，并更新本页作品目录。
