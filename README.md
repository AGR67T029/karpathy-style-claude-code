# 三层级AI协作框架

> 外包思考，但不外包理解 - 让Claude Code成为你的高效协作伙伴

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Made with Claude Code](https://img.shields.io/badge/Made_with-Claude_Code-blue.svg)](https://claude.ai/code)

## 📖 什么是这个框架？

这是一个**系统化的方法论**，帮助你在使用Claude Code时：

1. **避免"盲目执行"** - 让AI理解真正目标，而非字面指令
2. **解决"上下文丢失"** - 跨会话工作时，AI能记住项目背景
3. **提供"质量保障"** - 多维度评审代码质量

### 核心理念

**外包思考，但不外包理解** - 在AI时代，最需要专注的是"理解"。AI可以帮助我们思考、编码、优化，但**对全局的掌握是成功的关键**。

```
用户意图 → [需求规范层] → AI执行 → [验证机制层] → 输出 → [工作环境层]
              ↑                              ↓
              └──────── 反馈循环 ←───────────┘
```

---

## 🚀 快速开始（3步完成）

### 前置要求

- 已安装 [Claude Code CLI](https://claude.ai/code)
- 一个需要AI协助的项目

### 步骤1：克隆本仓库

```bash
git clone https://github.com/WindOfTheSouth/ai-collaboration-framework.git
cd ai-collaboration-framework
```

### 步骤2：复制配置文件到你的项目

```bash
# 复制项目配置文件（根据你的项目修改内容）
cp CLAUDE.md /path/to/your/project/

# 复制技能文件
cp -r .claude/skills /path/to/your/project/.claude/
```

### 步骤3：开始使用

在你的项目目录下运行Claude Code，使用三个核心技能：

```bash
# 新项目启动时
/interview

# 完成一个模块后
/check-in

# 关键代码修改后
/multi-review
```

---

## 🛠️ 三个核心技能

### 1. /interview - 需求访谈技能

**何时使用：** 新项目启动、重大功能开发前

**如何使用：** 运行 `/interview`，AI会询问5个关键问题：

1. **真正目标是什么？** - 区分"任务"和"目标"
2. **成功标准是什么？** - 可衡量的具体标准
3. **约束条件有哪些？** - 不可触碰的底线
4. **模块如何拆分？** - 优先级和实施顺序
5. **如何协作？** - 确认频率、决策权、沟通偏好

**效果：** 生成结构化的需求访谈记录，创建TodoList，避免AI盲目执行。

---

### 2. /check-in - 进度审核技能

**何时使用：** 完成一个模块后、遇到重大决策时

**如何使用：** 运行 `/check-in`，AI会生成审核报告：

- ✅ 进度回顾（已完成/进行中/待开始）
- ✅ 上下文同步（Memory是否最新）
- ✅ 质量检查（是否经过代码审查）
- ✅ 下一步确认（需要用户决策的事项）

**效果：** 保持AI与用户对齐，及时发现和解决问题。

---

### 3. /multi-review - 多模型评审技能

**何时使用：** 关键代码修改后、架构决策后

**如何使用：** 运行 `/multi-review`，AI会从5个维度评审：

1. **正确性** - 逻辑是否正确？边界条件是否处理？
2. **安全性** - 是否有安全漏洞？输入验证是否充分？
3. **性能** - 时间复杂度是否合理？是否有不必要的计算？
4. **可维护性** - 代码是否易于理解？结构是否合理？
5. **规范性** - 是否遵循编码规范？注释是否充分？

**效果：** 区分"必须修复"和"建议优化"，提供具体的改进方案。

---

## 📋 实施方案

完整实施方案文档请查看：[ai-collaboration-framework.md](docs/ai-collaboration-framework.md)

### 四阶段部署路径

| 阶段 | 内容 | 时间 |
|-----|------|------|
| 阶段一 | 基础环境搭建（CLAUDE.md、权限、Memory） | 30分钟 |
| 阶段二 | 工作流技能开发（部署三个核心技能） | 可选 |
| 阶段三 | 验证机制建立（配置Hooks自动化） | 可选 |
| 阶段四 | 迭代优化（持续改进） | 持续 |

---

## 💡 最佳实践

### 1. 新项目启动流程

```
1. 运行 /interview 明确目标
2. 填充 CLAUDE.md 和 MEMORY.md
3. 根据项目需求调整权限规则
4. 开始开发，定期 /check-in
```

### 2. Karpathy思想的应用

本框架融合了Andrej Karpathy的软件工程最佳实践：

- **Think Before Coding** - 先思考再编码
- **Simplicity First** - 简单至上
- **Surgical Changes** - 外科手术式修改
- **Goal-Driven Execution** - 目标驱动执行

---

## ❓ 常见问题

**Q1: 必须一次性部署所有三层吗？**
A: 不需要。建议从需求规范层开始，逐步添加验证机制和工作环境配置。

**Q2: 技能触发不准确怎么办？**
A: 检查SKILL.md的description字段是否清晰，确保包含明确的使用场景关键词。

**Q3: Memory内容太多会影响性能吗？**
A: 一般不会。Memory采用分层加载，只有相关的记忆会被加载到上下文。

---

## 🤝 贡献

欢迎贡献！请通过GitHub Issues反馈问题或建议。

---

## 📚 致谢

本框架的灵感来源于：

- **Andrej Karpathy** 的软件工程最佳实践 - [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)
- **Claude Code官方技能库** - 提供了技能编写的最佳实践
- **awesome-claude-code社区** - [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)

---

## 📄 License

本项目采用 [MIT License](LICENSE) 开源协议。

---

**如果这个框架帮助了你，请给个⭐️Star支持一下！**
