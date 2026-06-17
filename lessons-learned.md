# 经验教训

## 技巧
- JSON 解析必须用 `json.JSONDecoder.raw_decode` 兜底 LLM 输出异常
- 精修阶段 N×3 LLM 调用密集型任务需要超时保护
- 纯 Python 规则评审完全可行（五维打分，零 LLM 成本）

## 陷阱
- `json.loads` 遇到 LLM 输出多个 JSON 对象会报 "Extra data" → `raw_decode` 只取第一个
- Python stdout 缓冲导致后台进程无输出 → 用文件时间戳追踪进度
- throughput 受限时精修可能超 8 分钟 → 加 `timeout` 保护 + 快照恢复
