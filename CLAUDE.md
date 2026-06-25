# CLAUDE.md

## 项目概述
这是一个用于AI协作框架部署和测试的项目。目标是建立一个系统化的三层框架，优化AI与人类的协作效率。

## 技术栈和工具
- 操作系统：Windows 11 Home China
- 工作目录：d:\ai协作\ai-collaboration-framework
- AI助手：Claude Code
- 配置管理：CLAUDE.md, settings.json, Memory

## 开发工作流
1. 项目启动时运行 `/interview` 技能
2. 使用 TodoList 跟踪任务进度
3. 每完成一个模块，运行 `/check-in` 进行审核
4. 使用 `/code-review` 和 `/verify` 进行质量验证

## 代码规范
- 遵循项目特定的编码风格
- 保持代码简洁可读
- 重要决策需要记录在 Memory 中

## 规则

### 必须做（Must）
- 新项目启动时必须运行 `/interview` 技能
- 每完成一个模块，要求用户明确确认
- 重要决策必须记录到 Memory

### 绝不做（Never）
- 不要执行破坏性命令（如 rm -rf /）
- 不要修改 .env 文件中的敏感信息
- 不要在没有用户确认的情况下执行 git push

## 关键文件说明
- `CLAUDE.md`：本文件，项目级指令
- `.claude/settings.json`：权限和 hooks 配置
- `.claude/skills/`：自定义技能目录

## 强制规则
1. 新项目启动时，必须运行 `/interview`
2. 每完成一个模块，运行 `/check-in`
3. 修改关键文件后，建议运行 `/code-review`
