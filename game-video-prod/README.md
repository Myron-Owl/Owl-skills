# game-video-prod

**游戏评测与推荐视频全流程生产**（李三两Owl 视频号）

脚本 → 标题与封面 → 本地配音或沿用已有音轨 → HyperFrames 合成 → 成片 MP4。兼容 **Claude Code 与 Codex**（`agents/openai.yaml` 提供 Codex 元数据，安装脚本自动同步到 `~/.codex/skills/`）。

## 用途
- 输入：`video-projects/<游戏名>/raw/` 下的游戏录屏 + 用户口述观点/笔记
- 完整交付包括成片 MP4、脚本、标题 3 备选、游戏简介、标签，以及横版和抖音竖版两张封面成图。

## 能力范围
- 创作者/竞品风格研究（提炼可迁移结构，不照抄口癖与版式）
- 多源预研与证据矩阵、首次录制/补录清单、Premiere 兼容交接
- 深度评测脚本（8-12 分钟结构、策划视角）与 B 站发现型推荐开场
- 标题 3 备选（玩家场景、游玩转折、具体结论）
- [游戏简介](references/title-packaging.md#发布简介)优先取材官方商店、官网和开发发行方资料，独立介绍游戏设定和玩法，避免复述解说稿。
- [横竖版封面](references/platform-cover-layout.md)分别用真实素材排版，默认输出 1920×1080 横封与 1080×1920 抖音竖封。
- [本地配音](references/research-and-handoff.md#本地配音)支持约 20 秒试听、分句纠音和独立 48 kHz WAV 交付。已有定稿配音时直接沿用。
- HyperFrames 合成与渲染

## 配套
- 选题：Hermes 的 `game-videos` 技能 + steam-game-sourcing cron（每周四推送候选）
- 本技能专注：拿到选题和素材后的**创作 + 生产**

## 安装
```bash
bash install.sh   # 安装到 ~/.claude/skills/ 和 ~/.codex/skills/
```

## 依赖
Node.js 18+、FFmpeg、HyperFrames（`npx hyperframes`）

生成解说时使用本机 audio.cpp、VoxCPM2 和已配置的「我的声音」预设。安装技能不附带私人音色，写稿和沿用已有音轨无需配音软件。
