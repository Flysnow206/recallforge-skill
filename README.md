# RecallForge (termfinale) — 期末复习与学习助手 Skill

一个跨宿主通用的 Agent Skill：把课程资料（教材、PPT、讲义、视频链接、历年卷、笔记）变成可交互的复习系统——整理分科、精讲、出题、判分、讲义/PDF 导出、知识库续学。

## 它能做什么

- **课程文件夹整理**：按内容与哈希分科、查重，不靠文件名瞎猜
- **教材精讲**：大教材分章处理（>300 页支持目录定位、分页加载）
- **考前突击**：重点融合教材原文、抽题测试、判分与错题讲解
- **视频转笔记**：视频链接 → 带时间戳的图文笔记
- **导出交付**：讲义 / PDF / 试卷 / 网页（Typst 排版，含配图复核）
- **知识库续学**：进度持久化，下次 `--resume` 接着学

## 安装（任何支持 SKILL.md 的 Agent 宿主通用）

### 1. 获取文件

```bash
git clone https://github.com/Flysnow206/recallforge-skill.git
# 或直接下载 zip:
# https://github.com/Flysnow206/recallforge-skill/archive/refs/heads/main.zip
```

### 2. 放进宿主的技能目录

把整个 `recallforge-skill` 文件夹复制到宿主的 skills 目录，例如：

- Claude Code / 通用 agent：`~/.claude/skills/termfinale`
- OpenAI Codex 类宿主：`.agents/skills/termfinale`（目录名保持 `termfinale`）
- 其他宿主按各自规范放置，入口是根目录的 `SKILL.md`

### 3. 安装 Python 依赖（Python >= 3.12）

```bash
cd <技能目录>
python -m venv .venv
.venv/Scripts/activate      # Windows
# source .venv/bin/activate  # macOS / Linux
pip install -r requirements.txt
```

可选扩展（按学科需要，体积较大）：

```bash
pip install -r requirements-science.txt      # 科学计算 / 求解器
pip install -r requirements-layout.txt       # PDF 版面解析
pip install -r requirements-extras.txt       # 化学结构验证 / 公式 OCR 等
```

> 装完 `.venv` 后无需提交它，`.venv` 已在 `.gitignore` 中。

## 触发方式

对装好该 skill 的 agent 说 `/termfinale`、`$termfinale`，或直接说「期末复习」「打开复习菜单」即可唤起。

## 目录结构

```
SKILL.md          # 技能入口与工作流规则
references/       # flow.md 菜单与续学 / deliver.md 交付 / workflow.md 详细工作流
scripts/          # tf 命令行工具（tf.cmd 为 Windows 入口）
templates/        # Typst 排版模板（讲义/试卷/答案卡/图示）
agents/           # openai.yaml 宿主适配
```

## License

MIT（表情包、模板设计等素材归原作者所有，二次分发请保留署名）
