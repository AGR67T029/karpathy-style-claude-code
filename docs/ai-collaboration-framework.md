---
name: ai-collaboration-framework
description: 三层级AI协作框架实施方案 - 需求规范层、验证机制层、工作环境层的完整部署指南。适用于需要系统化改进Claude Code协作效率的项目。
metadata: 
  node_type: memory
  type: project
  originSessionId: c2a77c98-9bbe-429c-a4ab-38e37a4d5341
---

# 三层级AI协作框架实施方案

## 核心理念

**外包思考，但不外包理解** - 在AI时代最需专注的是"理解"，对全局的掌握是成功的关键。

---

## 框架架构

```
用户意图 → [需求规范层] → AI执行 → [验证机制层] → 输出 → [工作环境层]
              ↑                              ↓
              └──────── 反馈循环 ←───────────┘
```

---

## 第一层：需求规范层 (The Spec)

### 目标
让AI理解真正目标，避免字面执行导致偏差。

### 核心原则

#### 1. 明确目标（区分任务vs目标）
- **任务**：表面指令（如"写个登录功能"）
- **目标**：真正要解决的问题（如"让用户安全地访问个人数据"）

#### 2. 敏捷工作方式
- 拆分模块，定期审核
- 每完成一个模块，强制用户确认
- 在Memory中记录进度和决策

#### 3. 精准上下文传递
- 项目启动时：自动读取CLAUDE.md + MEMORY.md
- 关键决策时：使用AskUserQuestion明确确认
- 跨会话时：Memory自动加载上次上下文

### 实现方式

**创建 `/interview` 技能**，项目启动时主动提问5个关键问题：

1. 这个项目的真正目标是什么？（区分任务vs目标）
2. 成功的标准是什么？如何验证？
3. 有哪些约束和不可触碰的底线？
4. 需要分哪些模块？优先级如何？
5. 你希望我如何与你协作？（确认频率、决策权）

**配置CLAUDE.md强制规则**：
```markdown
## 新项目启动流程
1. 必须先运行 /interview 技能
2. 将访谈结果保存到 MEMORY.md
3. 拆分任务并创建TodoList
4. 每完成一个模块，要求用户明确确认
```

---

## 第二层：验证机制层 (Verification)

### 目标
确保AI输出质量，避免错误累积。

### 核心原则

#### 1. 提前设定评估标准
在CLAUDE.md中定义质量检查清单：
- 代码质量：是否遵循项目规范？
- 功能完整性：是否满足需求？
- 安全性：是否有潜在风险？
- 可维护性：是否易于理解和修改？

#### 2. 使用第二个AI模型评审
通过Hooks在关键操作后触发评审：
- 配置 `PostToolUse` hook
- 检测关键文件修改时，生成评审报告
- 将评审结果返回给用户

#### 3. 引入外部信号验证
- 运行测试：`/verify` 技能
- 代码检查：`/code-review` 技能
- 用户反馈：每次关键决策后要求确认

### 实现方式

**利用现有技能**：
- `/code-review` - 代码质量审查
- `/verify` - 功能验证
- `/simplify` - 代码简化

**配置Hooks自动化**（在settings.json中）：
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": {"toolName": "Write"},
        "hooks": [
          {
            "type": "prompt",
            "prompt": "文件已修改，是否需要运行/code-review检查代码质量？"
          }
        ]
      }
    ]
  }
}
```

---

## 第三层：工作环境层 (Env)

### 目标
搭建优化环境，让AI自动遵循规则。

### 核心组件

#### 1. CLAUDE.md 项目配置
项目根目录的指令文件，包含：
- 项目概述
- 技术栈和工具
- 开发工作流
- 代码规范
- 规则（必须做/绝不做）
- 关键文件说明

**模板位置**：`templates/CLAUDE.md.template`

#### 2. Memory 知识库
跨会话记忆系统：
- `MEMORY.md` - 项目级记忆（在项目根目录）
- `.claude/projects/<project>/memory/` - 持久化记忆文件

**记录内容**：
- 项目目标、约束、进度
- 用户偏好和反馈
- 重要决策和原因

#### 3. 权限规则配置
在 `.claude/settings.json` 中配置三级权限：

**允许（Allow）**：
```json
{
  "permissions": {
    "allow": [
      "Read(**)",
      "Bash(git status)",
      "Bash(ls *)",
      "Bash(npm test)",
      "Bash(pytest)"
    ]
  }
}
```

**先问再做（Soft Deny）**：
```json
{
  "permissions": {
    "soft_deny": [
      "Bash(rm *)",
      "Edit(CLAUDE.md)",
      "Edit(.env*)",
      "Bash(git push*)"
    ]
  }
}
```

**禁止（Deny）**：
```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf /)",
      "Bash(rm -rf ~)",
      "Bash(git push --force*)",
      "Read(**/.env)",
      "Read(**/secrets*)"
    ]
  }
}
```

#### 4. Hooks 自动化规则
配置关键事件钩子：

**PreToolUse**：
- 写文件前检查是否在禁止列表
- 执行命令前验证安全性

**PostToolUse**：
- 修改关键文件后触发评审
- 记录操作日志到Memory

**UserPromptSubmit**：
- 检测是否需要运行 `/interview`
- 检测是否需要更新Memory

#### 5. 自定义技能库
创建项目专用技能：
- `/interview` - 需求访谈
- `/check-in` - 定期审核
- `/multi-review` - 多模型评审

---

## 部署步骤

### 阶段一：基础环境搭建（30分钟）

#### 1. 创建项目配置文件
```bash
# 创建 CLAUDE.md（基于模板）
cp templates/CLAUDE.md.template ./CLAUDE.md

# 编辑 CLAUDE.md，填充项目信息
```

#### 2. 配置权限规则
```bash
# 创建 .claude 目录
mkdir -p .claude

# 创建 settings.json
cp templates/settings.json.template .claude/settings.json

# 根据项目需求调整权限规则
```

#### 3. 建立 Memory 结构
```bash
# 创建 MEMORY.md
cp templates/MEMORY.md.template ./MEMORY.md

# 创建持久化记忆目录
mkdir -p .claude/projects/$(basename $(pwd))/memory
```

#### 4. 配置 Hooks
```bash
# 将 hooks 配置合并到 settings.json
# 或创建独立的 hooks.json
```

---

### 阶段二：工作流技能开发（可选）

#### 1. 创建 `/interview` 技能
```bash
# 创建技能目录
mkdir -p .claude/skills/interview

# 创建 SKILL.md
# 参考：templates/interview/SKILL.md.template
```

#### 2. 创建 `/check-in` 技能
```bash
# 用于定期审核和进度同步
mkdir -p .claude/skills/check-in
```

#### 3. 配置CLAUDE.md强制使用
```markdown
## 强制规则
- 新项目启动时，必须运行 `/interview`
- 每完成一个模块，运行 `/check-in`
```

---

### 阶段三：验证机制建立（可选）

#### 1. 配置 PostToolUse Hook
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": {
          "toolName": "Write",
          "if": "file_path matches 'src/**/*.py'"
        },
        "hooks": [
          {
            "type": "prompt",
            "prompt": "检测到Python文件修改，建议运行 /code-review 检查代码质量"
          }
        ]
      }
    ]
  }
}
```

#### 2. 创建 `/multi-review` 技能
用于多角度评审输出质量。

---

### 阶段四：迭代优化（持续）

#### 1. 根据使用反馈调整配置
- 修改 CLAUDE.md 中的规则
- 调整 settings.json 权限
- 优化技能触发描述

#### 2. 完善 Memory 内容
- 记录重要决策和原因
- 保存用户偏好和反馈
- 更新项目进度和状态

#### 3. 添加新的 Skills
- 根据项目需求创建新技能
- 优化现有技能的描述
- 测试技能触发准确性

---

## 文件结构

```
d:\job\
├── CLAUDE.md                    # 项目级指令
├── MEMORY.md                    # 跨会话记忆
└── .claude\
    ├── settings.json            # 项目权限和hooks
    ├── settings.local.json      # 本地覆盖（git忽略）
    └── skills\
        ├── interview\
        │   └── SKILL.md         # 需求访谈技能
        ├── check-in\
        │   └── SKILL.md         # 定期审核技能
        └── multi-review\
            └── SKILL.md         # 多模型评审技能

全局配置（已有）：
C:\Users\12532\.claude\
├── settings.json                # 全局配置
├── skills\
│   └── anthropics-skills\       # 官方技能库（已安装）
└── projects\
    └── d--job\
        └── memory\              # 持久化记忆目录
```

---

## 验证方式

### 1. 功能测试
- 运行 `/interview`，验证问题流程
- 修改关键文件，验证权限和hook触发
- 跨会话重启，验证Memory加载

### 2. 质量验证
- 使用 `/code-review` 检查生成的代码
- 使用 `/verify` 验证功能实现
- 对比有无框架的输出质量差异

### 3. 用户反馈
- 记录使用中的问题和改进点
- 定期回顾Memory内容准确性

---

## 最佳实践来源

### 1. andrej-karpathy-skills
- **Think Before Coding**：先思考再编码
- **Simplicity First**：简单至上
- **Surgical Changes**：外科手术式修改
- **Goal-Driven Execution**：目标驱动执行

**来源**：[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)

### 2. 官方技能最佳实践
- **Progressive Disclosure**：三层加载系统（元数据→主体→资源）
- **Principle of Lack of Surprise**：技能内容不应让用户惊讶
- **Writing Patterns**：使用祈使句，解释"为什么"而非强制"MUST"

**来源**：`C:\Users\12532\.claude\skills\anthropics-skills\skills\skill-creator\SKILL.md`

### 3. awesome-claude-code
- Skills、Hooks、Plugins的精选列表
- 社区最佳实践和工具

**来源**：[hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)

---

## 风险与应对

| 风险 | 应对措施 |
|------|---------|
| 配置过于复杂 | 渐进式实施，先核心后完善 |
| 技能触发不准确 | 优化description，增加测试用例 |
| Hooks性能影响 | 只对关键操作设置hook |
| Memory内容过期 | 定期清理和更新机制 |

---

## 使用建议

### 新项目启动
1. 运行 `/interview` 明确目标
2. 填充 CLAUDE.md 和 MEMORY.md
3. 根据项目需求调整权限规则
4. 开始开发，定期 `/check-in`

### 遇到问题时
1. 检查 CLAUDE.md 规则是否清晰
2. 查看 Memory 是否记录了相关上下文
3. 调整 settings.json 权限配置
4. 优化技能的触发描述

### 持续改进
1. 记录使用中的问题和解决方案
2. 定期回顾和优化配置
3. 分享最佳实践给团队

---

## 相关资源

- **本方案文档**：`C:\Users\12532\.claude\projects\d--job\memory\ai-collaboration-framework.md`
- **官方技能库**：`C:\Users\12532\.claude\skills\anthropics-skills\`
- **andrej-karpathy-skills**：[GitHub仓库](https://github.com/multica-ai/andrej-karpathy-skills)
- **awesome-claude-code**：[GitHub仓库](https://github.com/hesreallyhim/awesome-claude-code)

---

## 更新记录

- **2026-06-24**：创建初始版本，包含完整的三层框架实施方案
