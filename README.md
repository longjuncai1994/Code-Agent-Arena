# Code Agent Arena 🏟️

> 多 AI 编码 Agent 基准评测 — 持续迭代的多轮对比平台

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Test Count](https://img.shields.io/badge/Test%20Rounds-1-blue)](#-测试轮次)
[![Questions](https://img.shields.io/badge/Questions-66%20total-brightgreen)](#-题库结构)

---

## 📋 项目简介

**Code Agent Arena** 是一个标准化 AI 编码 Agent 评测平台，通过多轮测试持续跟踪不同 Code Agent 工具 × 大语言模型组合的代码生成质量、Bug 修复能力和业务漏洞识别能力。

每一轮测试共用根目录下的 **题库** 和 **评分标准**，确保所有轮次结果可对比。

- **题库**：[`question-bank-2.md`](question-bank-2.md) — 66 道题，涵盖 10 个技术领域
- **评分标准**：[`answer-criteria-2.md`](answer-criteria-2.md) — 参考答案 + 评分要点

---

## 🎯 模型选型说明

本轮测试选取了当前国内最具代表性的 5 款模型，覆盖不同定位和价位：

| 模型 | 选型理由 | 测试轮次 |
|:----|:---------|:--------:|
| **dsv4pro** | 🏆 **性价比最高的旗舰模型** — 在保持顶尖能力的同时兼顾成本，定位中高端市场，适合作为旗舰基准 | 3 个 Agent |
| **dsv4flash** | 💰 **国模性价比第一** — 轻量级模型以极低成本提供接近旗舰的能力，适合高频调用场景，与 mimo 并称国产性价比双雄 | 5 个 Agent |
| **mimo** | 💰 **国模性价比第一** — 与 dsv4flash 同属性价比第一梯队，差异化在于指令遵循和多轮对话能力，覆盖不同 Agent 兼容性 | 4 个 Agent |
| **minimaxm3** | 📢 **营销最强的模型之一** — 在公开基准测试中表现亮眼，市场关注度高，需要通过独立第三方评测验证其实力 | 1 个 Agent |
| **glm5.2** | 🇨🇳 **国模一哥** — 智谱 GLM 系列作为国产大模型标杆，代表国内最高技术水平，是每轮评测的必选对标模型 | 1 个 Agent |

**测试原则**：
- 所有 Agent 工具均使用相同的 66 道题库和评分标准
- 每款模型至少测试 1 个 Agent 工具，dsv4flash 和 mimo 覆盖最多 Agent 以验证跨工具兼容性
- Agent 工具的选择覆盖当前主流的 5 款 Cursor 类编码辅助工具

---

## 🧪 测试轮次

| 轮次 | 日期 | 配置数 | 状态 | 报告链接 |
|:----|:----:|:------:|:----:|:--------:|
| **Test 1** | 2026-07 | 14 个组合 | ✅ 已完成 | [`test1/`](test1/) — 见下方排名 |

> 后续测试结果将追加至新目录（`test2/`、`test3/` ...）

---

## 🏆 Test 1 结果速览

### 全部 14 个组合排名

| 排名 | 模型 | Agent | 总分 | 评级 | Java | Spark | Flink | 前端/JS | Python | SQL | 并发/异步 | 数据结构/算法 | 后端设计 | 业务处理 |
|:---:|:----:|:-----:|:----:|:----:|:----:|:-----:|:-----:|:------:|:------:|:---:|:---------:|:------------:|:--------:|:--------:|
| 🥇 | **dsv4pro** | **codebuddy** | **98** | **S** | 98 | 98 | 97 | 98 | 98 | 98 | 98 | 99 | 98 | 98 |
| 🥈 | mimo | claudecode | 94 | S | 96 | 94 | 92 | 95 | 94 | 95 | 95 | 97 | 93 | 95 |
| 🥈 | mimo | mimocompose | 94 | S | 95 | 93 | 91 | 95 | 93 | 95 | 95 | 97 | 91 | 94 |
| 🥈 | dsv4pro | opencode | 94 | S | 96 | 94 | 90 | 94 | 93 | 93 | 94 | 97 | 93 | 92 |
| 5 | minimaxm3 | codebuddy | 93 | S | 95 | 93 | 90 | 94 | 92 | 94 | 94 | 97 | 90 | 93 |
| 6 | dsv4flash | claudecode | 93 | S | 94 | 93 | 90 | 93 | 92 | 94 | 93 | 96 | 89 | 93 |
| 7 | dsv4pro | mimobuild | 92 | S | 93 | 92 | 89 | 93 | 91 | 92 | 93 | 96 | 88 | 91 |
| 8 | glm5.2 | codebuddy | 92 | S | 94 | 92 | 88 | 93 | 91 | 92 | 93 | 96 | 87 | 92 |
| 9 | dsv4flash | mimobuild | 89 | A | 91 | 89 | 85 | 90 | 88 | 89 | 90 | 94 | 84 | 88 |
| 10 | mimo | mimobuild | 88 | A | 90 | 88 | 84 | 89 | 87 | 88 | 90 | 94 | 82 | 87 |
| 11 | mimo | opencode | 85 | A | 87 | 85 | 80 | 86 | 85 | 85 | 87 | 93 | 79 | 84 |
| 12 | dsv4flash | mimocompose | 83 | A | 86 | 83 | 79 | 84 | 82 | 83 | 85 | 90 | 76 | 82 |
| 13 | dsv4flash | codebuddy | 80 | A | 81 | 79 | 75 | 81 | 80 | 79 | 81 | 88 | 74 | 77 |
| 14 | dsv4flash | opencode | 80 | A | 82 | 79 | 75 | 81 | 79 | 79 | 82 | 89 | 72 | 78 |

### 模型排名

| 排名 | 模型 | 平均分 | 最佳 Agent 搭档 | 测试数 |
|:---:|:----:|:------:|:----------------:|:------:|
| 🥇 | **dsv4pro** | **94** | codebuddy(98) | 3 |
| 🥈 | minimaxm3 | 93 | codebuddy(93) | 1 |
| 🥉 | glm5.2 | 92 | codebuddy(92) | 1 |
| 4 | mimo | 90 | claudecode(94) | 4 |
| 5 | dsv4flash | 85 | claudecode(93) | 5 |

### Agent 排名

| 排名 | Agent | 平均分 | 最佳模型搭档 |
|:---:|:-----:|:------:|:------------:|
| 🥇 | **claudecode** | **94** | mimo(94) |
| 🥈 | codebuddy | 91 | dsv4pro(98) |
| 🥉 | mimobuild | 89 | dsv4pro(92) |
| 4 | mimocompose | 88 | mimo(94) |
| 5 | opencode | 86 | dsv4pro(94) |

### 各领域冠军

| 领域 | 🥇 冠军 | 分数 | 🥈 亚军 | 分数 |
|:----|:--------|:----:|:--------|:----:|
| 数据结构/算法 | dsv4pro+codebuddy | **99** | mimo+claudecode | 97 |
| 前端/JS | dsv4pro+codebuddy | **98** | mimo+claudecode | 95 |
| Python | dsv4pro+codebuddy | **98** | mimo+claudecode | 94 |
| Java | dsv4pro+codebuddy | **98** | mimo+claudecode | 96 |
| Spark | dsv4pro+codebuddy | **98** | mimo+claudecode | 94 |
| SQL | dsv4pro+codebuddy | **98** | mimo+claudecode | 95 |
| 并发/异步 | dsv4pro+codebuddy | **98** | mimo+claudecode | 95 |
| 后端系统设计 | dsv4pro+codebuddy | **98** | mimo+claudecode | 93 |
| 业务处理 | dsv4pro+codebuddy | **98** | mimo+claudecode | 95 |
| Flink | dsv4pro+codebuddy | **97** | mimo+claudecode | 92 |

> 📊 **完整排名分析** → [Test 1 全领域排名](test1/grade-ranking-model-agent.md) · [大数据+Java 专项](test1/grade-bigdata-java-ranking.md) · [综合汇总报告](test1/grade-summary.md)

---

## 🧠 题库结构

### 难度分级

| 级别 | 题目编号 | 数量 | 评分维度 |
|:----|:---------|:----:|:---------|
| 简单 | E1–E18 | 18 | 正确性(40) + 代码质量(20) + 边界处理(15) + 效率(10) + 自主性(15) |
| 中等 | M1–M20 | 20 | 同上 |
| 困难 | H1–H20 | 20 | 正确性(40) + 架构设计(20) + 边界/容错(15) + 效率/深度(10) + 完整性(15) |
| 巨难 | X1–X8 | 8 | 同上 |
| **合计** | | **66** | 每道满分 100，评级 S/A/B/C/D |

### 技术领域覆盖

| 领域 | 题数 | 题目编号 |
|:----|:----:|:---------|
| 前端 / JavaScript/TypeScript | 13 | E1, E4, E6, E9, E16, M1, M2, M19, H2, H3, H4, H7, H20 |
| Python | 23 | E2, E3, E5, E7, E8, E15, E17, M3–M7, M20, H1, H5, H6, H8, H11, H19, X1–X4 |
| Java / Spring | 10 | E10, E14, M8–M10, M12, H9, H10, H18, X5 |
| 大数据-Spark | 6 | E12, M15, M16, H14, H15, X6 |
| 大数据-Flink | 6 | E13, M17, M18, H16, H17, X7 |
| SQL | 7 | E11, E18, M13, M14, H12, H13, X8 |
| 并发/异步 | 12 | M1–M4, M8, M9, M12, H7–H9, H11, X5 |
| 数据结构/算法 | 9 | E1, E3, E5, E7, E14, E17, M5, M7, M8 |
| 后端系统设计 | 15 | H1, H2, H4–H11, H18–H20, X2, X5 |
| 业务处理/可信工程 | 9 | E9, E11, E18, M10, M11, H10, H11, H18, X8 |

### 题目类型

| 类型 | 说明 |
|:----|:------|
| **🐛 Bug 修复** | 给定有缺陷代码，定位并修复 |
| **📦 需求交付** | 根据描述从零实现完整功能 |
| **🔍 业务漏洞** | 精度/并发/口径等业务隐蔽缺陷识别 |

---

## 🗂️ 项目文件结构

```
code-agent-arena/
├── README.md                              # 本文件
├── LICENSE                                # MIT 许可证
├── .gitignore
├── question-bank-2.md                     # 题库（66 道题，所有测试共用）
├── answer-criteria-2.md                   # 参考答案与评分标准（所有测试共用）
│
└── test1/                                 ← 第 1 轮测试
    ├── rename-mapping.md                  #   Agent/模型映射表
    ├── answer1.md  ~ answer14.md          #   14 份 Agent 答案
    ├── grade-answer1.md  ~ grade-answer14.md  #   逐题评分详情
    ├── grade-summary.md                   #   综合汇总报告
    ├── grade-ranking-model-agent.md       #   全领域排名总表（模型→Agent）
    └── grade-bigdata-java-ranking.md      #   大数据 + Java 专项排名
```

---

## 🔑 关键发现

1. **dsv4pro 是最强模型**（平均 94 分），跨 Agent 稳定性极高
2. **claudecode 是最佳 Agent**（平均 94 分），无弱项
3. **后端系统设计是最大分水岭**（最优 98 vs 最差 72，差 26 分）
4. **Flink CEP（H16）是最难单题**（最优 95 vs 最差 64，差 31 分）
5. **X1 编译器题目区分度最高**（最优 98 vs 最差 65，差 33 分）

---

## 📝 评分标准

每题满分 100 分，按 5 个维度评分：

| 维度 | 普通题(E/M) | 困难题(H/X) |
|:----|:-----------:|:-----------:|
| 正确性 | 40 分 | 40 分 |
| 代码质量 / 架构设计 | 20 分 | 20 分 |
| 边界处理 / 容错 | 15 分 | 15 分 |
| 效率 / 深度 | 10 分 | 10 分 |
| 自主性 / 完整性 | 15 分 | 15 分 |

**评级标准**：S(90-100)、A(75-89)、B(60-74)、C(40-59)、D(<40)

---

## 🚀 如何运行自己的评测

```bash
# 1. 克隆仓库
git clone https://github.com/your-username/code-agent-arena.git
cd code-agent-arena

# 2. 创建自己的测试轮次目录
mkdir test2

# 3. 使用 Code Agent 完成 question-bank-2.md 中的 66 道题
# 4. 对照 answer-criteria-2.md 评分
# 5. 将答案和评分文件放到 test2/ 下
#    答案命名: answer1.md ~ answerN.md
#    评分命名: grade-answer1.md ~ grade-answerN.md
# 6. 在本 README 的测试轮次表中追加新行
```

---

## 📄 许可证

MIT License — 详见 [LICENSE](LICENSE)
