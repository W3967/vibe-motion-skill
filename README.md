# vibe-motion

这是 Remotion 动效 skill，适合 15–30 秒的字、数据、界面和平面品牌短片。产出是 Remotion（React + SVG）工程。材质上限是画出来的纸、墨、玻璃、网点，不是光线步进或写实 3D。

调用名是 `/vibe-motion`。支持斜杠命令的工具可以直接用 `/vibe-motion …` 调用；不支持斜杠命令的工具，直接说要做动效短片、或提到 vibe-motion 即可触发。

## 安装

本 skill 遵循 Agent Skills 格式（`SKILL.md` 前置的 `name` / `description`），不只适用于 DeepSeek Harness。只把仓库里的 `vibe-motion/` 文件夹复制到所用工具的技能目录，最终路径里 `SKILL.md` 必须直接在 `vibe-motion/` 这一层，不要再多套一层，也不要把整个 git 仓库原样放进 skills。

| 工具 | 技能目录（用户级） |
| --- | --- |
| DeepSeek Harness（DSH） | `~/.dsh/skills/vibe-motion/` |
| Claude Code | `~/.claude/skills/vibe-motion/` |
| Codex | `~/.codex/skills/vibe-motion/` |
| Gemini CLI | `~/.gemini/skills/vibe-motion/` |
| 通用（Agent Skills） | `~/.agents/skills/vibe-motion/` |

只在某个项目里使用，就放到该项目对应的 skills 目录，例如 DSH 的 `.dsh/skills/vibe-motion/`、Claude Code 的 `.claude/skills/vibe-motion/`。其他工具同样只复制 `vibe-motion/` 到它的 skills 目录。

示例（DSH，macOS / Linux）：

```bash
git clone https://github.com/W3967/vibe-motion-skill.git
mkdir -p ~/.dsh/skills
cp -R vibe-motion-skill/vibe-motion ~/.dsh/skills/
```

其他工具把上面最后一行换成上表对应的目录即可。Windows 上 DSH 的路径是 `%USERPROFILE%\.dsh\skills\vibe-motion\`。

DSH 的目录会被自动监听，不用重启；其他工具请按各自说明新开一个会话。然后新开一个会话，输入 `/vibe-motion`，能看到就装上了；不支持斜杠命令的工具，直接发任务提示词即可。

DSH 用户注意：不要用 `dsh plugin add`，那是装插件的。

只能装单个文件的平台，只装 `SKILL.md` 也能跑流程，起步项目仍需另外复制。

## 用法

每个新片子都要新开对话，不要在旧对话里改上一版代码，除非你明确说要改上一版。

装好后可以直接发提示词，或手动调用：

```text
/vibe-motion 做一条 15 秒的瑞士平面开场：大会名 FORM 2026，主题句 Shape follows meaning。
```

- 只要扩写成完整 brief、先不出片：说「只要提示词」或「扩写」
- 回复被截断：说「继续」
- 看完静帧或成片要修：把截图发给它，说「评审修复」

可直接粘贴的验收提示词见 [`test-prompts/`](test-prompts)。建议先跑 `02-FORM2026-动态文字.txt` 或 `01-复利-数据动画.txt`。

## 准备项目并出片

环境：Node.js 22 以上、ffmpeg（`check` 用）。Windows 上跑 `check.sh` 需要 Git Bash。

安装 skill 只复制 `vibe-motion/`，起步项目在仓库根目录的 `templates/remotion-starter/`，需要另外拷一份：

```bash
cp -R templates/remotion-starter my-film
cd my-film && npm install
```

若提示 esbuild 需要批准：`npm approve-scripts esbuild && npm rebuild esbuild`

把模型给出的 `src/spec.ts`、`src/lib/film.tsx`、`src/Film.tsx`、`src/scenes/*.tsx`、`scripts/cues.json` 放进项目，然后：

```bash
npm run studio
npm run render
npm run check
```

## 来源

本 skill 以 [deepseek-opus-motion-skill](https://github.com/8533502-dev/deepseek-opus-motion-skill)（作者 阿宁Neo）为基座修订。上游提交请以仓库里的 `SOURCE` 为准；重建时所依据的上游 HEAD 是 `dd0e05264a6cd7ad714c0899e17157584290bad4`。
