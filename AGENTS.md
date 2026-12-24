# AGENTS.md

## 项目定位

本仓库用于管理和沉淀 AI 原创音乐单曲作品（从主题构思、词曲提示词、MP3 音频成品到配套封面图的完整资产）。

## 核心目录职责

- `workflows/`：项目专属 AI 创作流程与可复用模板，单曲制作主流程见 `workflows/ai-song-production.md`。
- `<song-slug>/`：单曲独立目录（每首歌一个英文短名目录，如 `pocket-of-sunshine/`），标准 5 文件结构为 `meta.txt`、`style-prompt.txt`、`lyrics.txt`、`song.mp3`、`cover.jpg`。

## 关键约定与坑点

- 新增歌曲、写词、配 Style Prompt、生成封面图或归档单曲前，先读取并遵循 `workflows/ai-song-production.md`。
- 歌词区严禁放中文括号舞台说明，避免 AI 误唱；主歌一二段字数需对齐，优先短句锁拍与句中押韵。
- 封面图避免直白图解歌名，先给 3--4 个氛围／隐喻方向确认审美再出图，生成后须亲自读图验收。
- 已有成品文件（音频、封面、档案）未经明确要求不直接覆盖，迭代版本先用 `-v2` 等后缀并存对比。
