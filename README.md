# vibe-motion-skill · 用代码做动效短片

一个给 DeepSeek（以及任何支持 skill 的模型或 agent）用的动效设计 skill。它把「读懂提示词 → 定设计方向 → 排时间线 → 写 Remotion 代码 → 生成配乐 → 自审」这套做法固化成可执行的流程、规则，外加一套跑得通的起步项目。

产出是 Remotion（React + SVG）工程，`npm run render` 导出 1080p 成片。

## 解决什么问题

模型做动效短片，差距很少在审美，而在行为：漏掉提示词里的数值、把「有质感」做成加渐变、先写代码再想结构、不回头检查。这个 skill 把这些行为写成硬流程：

1. 提示词里的每个数值都照做，长提示词的后半段也不漏；
2. 把模糊描述落成具体设计决定——字体、网格、色板、动效性格；
3. 先排时间线（每场写清起止秒、景别、机位、观众看到什么），再写代码；
4. 搭统一系统，保证前后一致；
5. 交付前按五位评委自评，8 分以上才算过。

## 工作流

| 阶段 | 做什么 | 产出 |
| --- | --- | --- |
| 1 读题 | 提取需求、数值、字数、禁令 | 需求清单 |
| 2 定风格 | 从提示词推导艺术方向（设计种子只做起点） | 设计规范 |
| 3 排时间线 | 分场、钩子、节奏、声音 cue | 时间线 |
| 4 先静帧 | 关键构图先定，再写动画 | 关键帧 / 分镜 |
| 5 写代码 | 在起步项目上写 spec / film / scenes | Remotion 工程 |
| 6 出声 | `scripts/cues.json` → 程序化配乐 | `public/score.wav` |
| 7 自审 | 五评委 + `npm run check` | 修复清单 |

## 快速开始

环境：Node 22+、ffmpeg（`check` 用）、Git Bash（Windows 上跑 `check.sh`）。

1. **安装 skill**：把 `motion-design-prompt-generator/` 整个目录放进 skills 目录。
2. **准备项目**：

   ```bash
   cp -R motion-design-prompt-generator/templates/remotion-starter my-film
   cd my-film && npm install
   ```

   若提示 esbuild 需要批准：`npm approve-scripts esbuild && npm rebuild esbuild`
3. **出片**：把提示词发给带这个 skill 的模型，它会给出 `src/spec.ts`、`src/lib/film.tsx`、`src/Film.tsx`、`src/scenes/*.tsx`、`scripts/cues.json`。
4. **预览、导出、自检**：

   ```bash
   npm run studio
   npm run render
   npm run check
   ```

## 命令

| 命令 | 作用 |
| --- | --- |
| `npm run studio` | Remotion 预览 |
| `npm run render` | 导出成片 → `out/film.mp4` |
| `npm run preview` | 半分辨率小样 |
| `npm run still` | 单帧 → `out/still.png` |
| `npm run check` | 格式 / 首帧 / 循环接缝 / 声音频谱 / 运动曲线，FAIL 退出码 1 |
| `npm run score` | 只生成配乐 → `public/score.wav` |

## 目录结构

```
motion-design-prompt-generator/   ← skill 本体（装这个目录）
  SKILL.md                        流程、优先级、9 类元素做法、五评委、反模板清单
  REFERENCE.md                    起步项目全部源码参考
  design-systems/                 7 个风格种子（提示词没写风格时当起点）
  templates/remotion-starter/     起步项目（复制出去再改）
    src/lib/motion.tsx            动效工具：时间、缓动、变形、汇聚、材质、角色骨架、纹理、遮罩、文字
    scripts/score.mjs             配乐合成器：13 种音色，含环境音
    scripts/check.sh              自查脚本
  examples/                       机制演示（不是风格模板）
test-prompts/                     测试用提示词
docs/教程.md                      教程
```

## 片子文件怎么分工

- `src/spec.ts`：所有数值、颜色、文案集中在这里，场景只读、不写死
- `src/lib/film.tsx`：本片构件
- `src/Film.tsx`：主时间线
- `src/scenes/*.tsx`：分场
- `scripts/cues.json`：声音 cue

起步项目的机制层（`src/index.ts`、`src/Root.tsx`、`src/lib/motion.tsx`、`scripts/score.mjs`、`scripts/check.sh`）不要改。

## 自审标准

五位评委：需求（有没有漏）、连贯（前后是否一致）、节奏与声音（钩子 / 气口 / 配乐）、设计（有没有套路）、工艺（细节与穿帮）。每项 0–10 分，总分 8 分以上才交付。

`npm run check` 是机器闸门：FAIL 必须修。如果规范写明某段静音，用 `"silence": true` 声明，不要靠漏做。

## 已知限制

- 只对 4 类提示词做过完整测试（水墨品牌、数据动画、多材质品牌、角色故事），其它题材需要自行验证。
- 配乐是代码合成，音色简单；对音乐要求高的片子建议后期换真实配乐。
- 本仓库只有 skill 与代码，不含演示媒体；画面由本地渲染生成。
- Remotion 对个人和小团队免费，公司使用前先确认其许可条款。

## 许可

MIT，见 [LICENSE](LICENSE)。
