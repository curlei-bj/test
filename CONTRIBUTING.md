# 贡献指南（模板）

## 1. 分支与提交
- 从主分支拉取最新代码后创建功能分支：`feature/<topic>`。
- 提交信息建议使用：`type(scope): summary`
  - 常见 type：`feat`、`fix`、`docs`、`refactor`、`test`、`chore`

## 2. Pull Request 要求
每个 PR 建议包含：
- 背景与目标
- 变更内容
- 测试说明
- 风险与回滚方案（如有）

## 3. 代码评审约定
- 小步提交，单个 PR 聚焦单一主题。
- reviewer 关注：正确性、可维护性、可测试性。
- 作者需对 review comment 逐条回应。

## 4. 合并前检查清单
- [ ] 本地测试通过
- [ ] 文档已更新（如涉及行为变化）
- [ ] 无无关文件改动
