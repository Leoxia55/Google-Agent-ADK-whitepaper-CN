# 🤖 Google ADK 智能体开发 - 5天实战课程（中文版）

<div align="center">

**欢迎来到老夏AI自习室** 📚

一起探索 AI Agent 开发的精彩世界！

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

---

## ✨ 项目特色

- 🌍 **双语资源**：完整的中英文对照白皮书（AI翻译 + 人工校对）
- 💻 **实战导向**：10个渐进式Jupyter教程，从零到部署
- ✅ **本地验证**：所有代码已在本地环境调试通过
- 🎓 **系统学习**：覆盖Agent开发全流程（工具、记忆、质量、部署）
- 🛠️ **现代工具链**：使用 UV 包管理器 + Python 3.12

---

## 🎯 为什么选择这个课程？

本课程基于 Google 官方 **Agent Development Kit (ADK)** 白皮书，经过：

1. **专业翻译**：AI 初步翻译，确保术语一致性
2. **人工校对**：逐句核对技术概念，保证准确性
3. **本地调试**：所有示例代码实际运行通过
4. **中文优化**：补充中文注释，降低学习门槛

适合希望系统学习 AI Agent 开发的中文开发者！

---

## 📚 课程大纲

### 📖 学习资源（三套材料配套学习）

| 类型 | 英文原版 | 中文翻译 | PPT演示 |
|------|---------|---------|---------|
| **第1课** | Introduction to Agents | 智能体导论 | AI_Agent_Blueprint_ppt.pdf |
| **第2课** | Agent Tools & MCP | 智能体工具与MCP互操作 | MCP_Agent_Tools_Risk_Control_ppt.pdf |
| **第3课** | Context Engineering | 上下文工程：会话与记忆 | Context_Session_Memory_ppt.pdf |
| **第4课** | Agent Quality | 智能体质量 | Agent_Quality_ppt.pdf |
| **第5课** | Prototype to Production | 从原型到产品 | Prototype_to_Production_ppt.pdf |

### 💻 实战教程（10个 Jupyter Notebook）

#### Day 1: Agent 基础 🏗️
- **[day-1a-from-prompt-to-action.ipynb](day-1a-from-prompt-to-action.ipynb)**
  从提示词到行动 - 创建你的第一个 AI Agent
- **[day-1b-agent-architecture.ipynb](day-1b-agent-architecture.ipynb)**
  多智能体架构 - 工作流模式（串行/并行/循环）

#### Day 2: Agent 工具 🔧
- **[day-2a-agent-tools.ipynb](day-2a-agent-tools.ipynb)**
  工具开发 - 自定义函数、Agent作为工具
- **[day-2b-agent-tools-best-practices.ipynb](day-2b-agent-tools-best-practices.ipynb)**
  工具最佳实践 - 错误处理、重试策略

#### Day 3: 记忆管理 🧠
- **[day-3a-agent-sessions.ipynb](day-3a-agent-sessions.ipynb)**
  会话管理 - InMemorySessionService
- **[day-3b-agent-memory.ipynb](day-3b-agent-memory.ipynb)**
  持久化记忆 - DatabaseSessionService

#### Day 4: 质量保障 📊
- **[day-4a-agent-observability.ipynb](day-4a-agent-observability.ipynb)**
  可观测性 - 日志、追踪、指标
- **[day-4b-agent-evaluation.ipynb](day-4b-agent-evaluation.ipynb)**
  Agent 评估 - 测试与质量保证

#### Day 5: 生产部署 🚀
- **[day-5a-agent2agent-communication.ipynb](day-5a-agent2agent-communication.ipynb)**
  A2A协议 - Agent之间的通信
- **[day-5b-agent-deployment.ipynb](day-5b-agent-deployment.ipynb)**
  部署实践 - 从原型到生产

---

## 🚀 快速开始

### 环境要求

- Python 3.12+
- UV 包管理器（推荐）或 pip
- Google API Key（[获取地址](https://makersuite.google.com/app/apikey)）

### 安装步骤

#### 方法1：使用 UV（推荐）⚡

```bash
# 1. 克隆仓库
git clone https://github.com/Leoxia55/Google-Agent-ADK-whitepaper-CN.git
cd Google-Agent-ADK-whitepaper-CN

# 2. 创建虚拟环境
uv venv --python 3.12

# 3. 激活虚拟环境
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

# 4. 安装依赖
uv sync

# 5. 配置环境变量
cp .env.example .env
# 编辑 .env 文件，填入你的 GOOGLE_API_KEY
```

#### 方法2：使用传统 pip

```bash
# 创建虚拟环境
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 安装依赖
pip install google-adk[a2a] jupyterlab
```

### 启动学习环境

```bash
# 启动 JupyterLab
jupyter lab

# 然后在浏览器中打开对应的 notebook 文件开始学习
```

### 运行测试

```bash
# 测试环境是否配置正确
python main.py
# 应该看到: "Hi there, welcome to 老夏AI自习室，一起学习AI 技术"
```

---

## 📂 项目目录说明

```
Google-Agent-ADK-whitepaper-CN/
├── 01 白皮书_英文/              # Google官方英文白皮书（5个PDF）
├── 02 白皮书_中文/              # 中文翻译版本（AI翻译+人工校对）
├── 03 ppt_noteboolLM/           # 配套PPT演示文稿（5个PDF）
│
├── day-*.ipynb                  # 10个Jupyter教程笔记本
│   ├── day-1a-*.ipynb           # Day 1: 从提示词到行动
│   ├── day-1b-*.ipynb           # Day 1: Agent架构
│   ├── ...                      # 其他教程
│   └── day-5b-*.ipynb           # Day 5: 部署实践
│
├── main.py                      # 主程序入口（测试环境）
├── pyproject.toml               # UV项目配置
├── CLAUDE.md                    # Claude Code项目指南
├── README.md                    # 本文件
│
├── .env.example                 # 环境变量模板
└── .gitignore                   # Git忽略配置
```

### 学习建议 📖

1. **第一遍学习**：阅读中文白皮书 + 运行 notebook 代码
2. **第二遍深入**：对照英文原版理解技术术语
3. **动手实践**：使用 PPT 中的案例进行扩展练习
4. **参考文档**：遇到问题查阅 CLAUDE.md 获取详细技术说明

---

## 🛠️ 技术栈

- **框架**: Google Agent Development Kit (ADK) v1.21.0+
- **语言**: Python 3.12
- **包管理**: UV（现代Python包管理器）
- **开发环境**: JupyterLab 4.5.1+
- **模型**: Google Gemini 2.5 Flash Lite
- **数据库**: SQLite（用于会话持久化）

---

## 🤝 贡献指南

我们欢迎任何形式的贡献！

### 如何贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 贡献类型

- 🐛 修复bug
- 📝 改进文档
- ✨ 添加新功能
- 🎨 优化代码结构
- 💬 添加中文注释
- 🌐 翻译改进

### 报告问题

如果你发现任何问题或有改进建议，请在 [Issues](../../issues) 中提出。

---

## 📜 许可证

本项目基于 Google 原始白皮书的 Apache 2.0 许可证。

- 教学材料：© 2025 Google LLC
- 中文翻译：© 2025 老夏AI自习室
- 代码示例：Apache 2.0 License

---

## 🙏 致谢

- 感谢 **Google** 提供的 ADK 框架和官方白皮书
- 感谢所有为 AI Agent 开发生态做出贡献的开发者
- 特别感谢中文AI社区的分享精神

---

## 📞 联系方式

- 👤 **作者**: 老夏AI自习室
- 💬 **讨论**: [Issues](../../issues)
- 🌟 **Star一下**: 如果你觉得这个项目对你有帮助，请给它一个星标！

---

## 🌟 项目特点

- ✅ **本地验证通过**：所有代码都经过实际测试
- ✅ **双语对照**：中英文材料齐全，方便理解
- ✅ **渐进式学习**：从基础到高级，循序渐进
- ✅ **实战导向**：每个概念都有可运行的代码示例
- ✅ **社区支持**：欢迎提问和讨论

---

<div align="center">

**Made with ❤️ by 老夏AI自习室**

一起学习 AI，探索未来技术！

[⬆ 返回顶部](#-google-adk-智能体开发--5天实战课程中文版)

</div>
