# AI 小说引擎 — 多 Agent 自动写小说

## 概述
基于视频「多Agent自动写小说：10万字长篇的工程拆解」打造的 NΞXUS 版本。
由 Hermes 调度 CC 编写，DashScope 通义千问提供 AI 能力。

## 五阶段流水线

| 阶段 | 功能 | Agent | LLM 调用 |
|------|------|-------|:--:|
| S1 创建 | 角色→世界观→大纲→逐章初稿 | Hermes 调度 | ~10 次 |
| S2 重建 | 角色名一致性 + 时间线修复 | Python 规则 + LLM | ~N 次 |
| S3 精修 | 三步骤：情节→语言→伏笔 | LLM | ~3N 次 |
| S4 评审 | 五维规则打分（0 LLM 成本） | Python 规则引擎 | 0 |
| S5 反馈 | 打回精修，最多 3 轮 | Hermes 调度 | ≤3×S3 |

## 关键设计

### 角色隔离
每个阶段独立 Agent，不共享 LLM 上下文。仅通过 JSON 数据协议通信。
- `data_protocol.py`：6 个 dataclass（NovelConfig/Character/WorldSetting/ChapterOutline/ChapterDraft/ReviewResult/PipelineState）

### 单一真相源
Markdown 草稿文件落盘 = 唯一真实来源。不依赖数据库。

### 崩溃恢复
每章完成后写快照 → `latest.json`。`cli.py continue` 从快照恢复。

### 防死循环
- 评审打回最多 3 轮（保护 Token 费用）
- UTF8 坏字节过滤（`errors=replace`）

## 技术栈

| 组件 | 选型 |
|------|------|
| LLM | 通义千问 qwen-max（DashScope compatible-mode） |
| 语言 | Python 3.11 |
| 持久化 | 文件系统（Markdown + JSON） |
| 无外部依赖 | 仅需 `openai` SDK |

## 成本
- 3 章微小说：~1.5 元
- 40 章长篇：~15 元

## 文件结构
```
ai-novel-engine/
├── core/          # data_protocol, orchestrator, resume
├── stages/        # s1~s5 五阶段
├── rules/         # 评审规则引擎
├── novel_output/  # 小说输出
└── cli.py         # 命令行入口
```

## 教训
1. JSON 解析必须兼容 LLM 输出异常（多个 JSON 对象/额外文本）→ `json.JSONDecoder.raw_decode`
2. 精修阶段 LLM 调用密集（N×3），可能触发 API 限流
3. 时间线检查目前依赖 LLM，准确性有限
4. 评审阶段纯规则打分可行，但关键词密度阈值需要调参
