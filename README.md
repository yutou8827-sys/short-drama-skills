# 短剧与漫剧创作 Skills

从故事创作、小说改编到漫剧分镜与镜头拆解。

这些是供 AI 助手读取的工作流与提示词规范，不是独立应用，也不包含模型权重、API 服务或真实个人资料。

## 包含的 Skill

| Skill | 用途 |
| --- | --- |
| [douyin-female-short-drama-writer](skills/douyin-female-short-drama-writer/SKILL.md) | 创作、续写、拆分、压缩和诊断抖音女频短剧的小说原文与剧情底稿。负责人物设定、故事因果、冲突、反转和追更结构；不负责把小说改成固定格式剧本，也不负责 Seedance 视频分镜。 |
| [novel-to-short-drama-script](skills/novel-to-short-drama-script/SKILL.md) | 将小说原文改编为固定格式、可直接拍摄的竖屏短剧剧本。严格保留原情节、人物、反转和关键台词，自动分集卡点，使用第三人称动作线与固定场次排版；不负责小说创作，也不负责 Seedance 视频分镜。 |
| [seedance-2-0-manga-storyboard](skills/seedance-2-0-manga-storyboard/SKILL.md) | 将短剧剧本或小说段落改写为 Seedance 2.0 可直接使用的 16:9 横屏 3D 动漫视频分镜脚本，包含镜号、时长、景别、焦段、运镜、站位、动作、台词与音效；不负责小说创作或固定格式短剧剧本改编。 |
| [shot-replication-for-manga-drama](skills/shot-replication-for-manga-drama/SKILL.md) | 逆向拆解电影、短视频或动态漫参考镜头，分析运镜与导演意图，并转译为可执行的漫剧分层、关键帧和 AI 视频复刻方案。用户要求镜头复刻、运镜拆解或漫剧化改编时使用。 |

## 安装

1. 下载本仓库 ZIP 并解压，或运行 `git clone https://github.com/yutou8827-sys/short-drama-skills.git`。
2. 从 `skills/` 中选择需要的文件夹，完整复制到 `~/.codex/skills/`。保留其中的 `SKILL.md`、`references/` 与 `agents/`（如有）。
3. 如果目标位置已有同名 Skill，先比较内容并备份，再决定是否替换。重新打开 Codex 后，按下面的名称调用。

其他助手可读取对应 `SKILL.md` 和引用文件；安装位置与调用方式以所用助手为准。

## 使用示例

以下是调用示例，不是已完成的生成效果展示。需要图片、视频、小说或经历时，请提供自己的输入材料。

### douyin-female-short-drama-writer

```text
使用 $douyin-female-short-drama-writer，为原创设定“女主发现家族账本被篡改”写一集约 50 秒的短剧，人物动机清楚，结尾留下具体悬念。
```

### novel-to-short-drama-script

```text
使用 $novel-to-short-drama-script，把我接下来提供的原创小说段落改编为竖屏短剧剧本，保留人物、反转和关键台词。
```

### seedance-2-0-manga-storyboard

```text
使用 $seedance-2-0-manga-storyboard，把我提供的剧本转成横屏 3D 漫剧分镜，标注时长、站位、动作、台词与音效。
```

### shot-replication-for-manga-drama

```text
使用 $shot-replication-for-manga-drama，分析我提供的参考视频，区分主体运动与镜头运动，给出漫剧分层和关键帧方案。
```

## 使用边界

- 本次发布检查了文件结构、引用完整性和明显的本机路径、凭据模式；未对每个 Skill 进行端到端生成验收。
- 图片、视频理解和 PDF 导出等步骤依赖运行环境提供相应工具。模型名称、参数和参考文档反映文件整理时的内容，实际使用前应核对对应平台文档。
- 仓库保留各 Skill 的具体风格与输出约束；例如漫剧分镜包含固定画幅和风格设定，使用前请阅读对应说明。
- 参考资料保留在各 Skill 的 `references/` 中（如有）；本仓库不是相关模型厂商的官方项目。
