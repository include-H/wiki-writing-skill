# wiki-writing Skill

跨介质作品中文 Wiki 写作 Agent Skill（游戏 / 影视 / 动画 / 漫画 / 小说 / 系列主文 / 专题资料）。

适用于 **OpenCode**、**Antigravity**、**Claude Code** 等所有兼容 Agent Skills（`SKILL.md`）规范的客户端。

## 目录结构

- `SKILL.md`：L0 总入口（任务模式路由、六条硬规则、通用流程）
- `core.md`：9 章骨架、题记写法、剧情完整度、事实边界与文风规范
- `readme.md`：系列主文、IP 索引与合集条目规范
- `media-game.md` / `media-video.md` / `media-book.md`：三大介质专属细则（按需只读对应一份）
- `frontmatter.md`：可选结构化元数据字段规范
- `examples/`：离线回归评测与人工风格校准范文（运行时默认不注入）

## 使用方式

将本仓库克隆或软链到你的 Agent Skill 目录（例如 `~/.config/opencode/skills/wiki-writing` 或项目的 `.skills/wiki-writing`），即可在对话中自动触发或显式调用。
