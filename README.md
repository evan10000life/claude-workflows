# Claude Code GitHub Actions

Claude Code 自动化工作流配置仓库，基于 `anthropics/claude-code-action@v1`。

## 工作流一览

| 工作流 | 触发条件 | 功能 |
|--------|----------|------|
| **PR Review** | PR 打开或更新 | 自动代码审查，聚焦 bug、安全、性能 |
| **Issue to PR** | Issue 评论包含 `@claude` | 读取 Issue，实现代码，自动创建 PR |
| **Docs Update** | push 到 main 且 src/ 目录变更 | 检测 API 变更，自动更新文档 |
| **Test Generation** | PR 打开且 src/ 有源码变更 | 为缺少测试覆盖的代码生成测试 |
| **Release Notes** | 创建 Release | 分析提交记录，生成分类 release notes |

## 配置步骤

1. 在仓库 Settings → Secrets and variables → Actions 中添加 `ANTHROPIC_API_KEY`
2. 复制 `.github/workflows/` 下的工作流到目标仓库
3. 根据项目结构调整 `paths` 过滤器

## 使用方式

### 自动 PR Review
每次提交 PR 自动触发，无需手动操作。

### Issue 转 PR
在 Issue 评论中输入 `@claude`，Claude 会读取 Issue 并自动创建修复 PR。

### 成本控制
- 所有工作流都加了 `workflow_dispatch` 支持手动触发
- PR Review 使用 `concurrency` 取消重复运行
- `paths` / `paths-ignore` 过滤不必要的工作流触发
