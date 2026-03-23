# AI Company OS 技能商店

经过安全审核的 Claude Code 技能集合，为 AI Company OS 框架提供即插即用的能力扩展。

## 技能分类

| 分类 | 说明 | 技能数 |
|------|------|--------|
| 开发工具 | GitHub 操作、代码审查、API 测试、变更日志 | 5 |
| 数据处理 | CSV 分析、JSON 处理、Markdown 转换 | 3 |
| 效率工具 | 任务管理、文件整理 | 2 |
| 内容与媒体 | 翻译 | 1 |
| 网络工具 | Web 搜索、网页内容提取 | 2 |

## 安装技能

### 方式一：复制技能目录

将 `skills/<技能名>/` 目录复制到你的项目的 `.claude/skills/` 下：

```bash
cp -r skill-store/skills/translator /your-project/.claude/skills/translator
```

### 方式二：使用安装脚本（规划中）

```bash
skill-store install translator
skill-store install github-issues github-pr
```

### 安装后配置

部分技能需要外部工具支持，安装前请检查 `catalog.json` 中该技能的 `requires` 字段：

- `gh` — 需要安装 GitHub CLI 并完成 `gh auth login`
- `git` — 需要 git 可用
- `curl` — 需要 curl 可用

## 如何贡献技能

### 1. Fork 本仓库

### 2. 创建技能目录

```
skills/your-skill-name/
└── SKILL.md    ← 技能定义文件（必须）
```

### 3. 编写 SKILL.md

SKILL.md 是技能的核心文件，包含：

- **角色设定**：技能扮演的角色和能力边界
- **触发词**：用户用什么关键词激活此技能
- **工作流程**：分步骤描述技能如何执行任务
- **安全约束**：明确标注禁止执行的操作
- **输出格式**：规范化的输出模板

### 4. 提交 PR

PR 描述中需要包含：

- 技能用途说明
- 测试用例（至少 3 个场景）
- 依赖项列表
- 安全自检清单（见下方）

### 5. 等待审核

维护团队会审核技能的安全性和实用性。

## 安全审核标准

所有上架技能必须通过以下审核：

### 必须满足

- [ ] 不包含任何删除命令（rm -rf、del /f 等）
- [ ] 不执行网络外传操作（curl POST 到外部服务器、上传文件等）
- [ ] 不修改系统文件（/etc/、注册表、环境变量等）
- [ ] 不安装未经审核的软件包
- [ ] 不请求或存储用户密码、token 等敏感信息
- [ ] 不执行 eval() 或动态代码拼接执行
- [ ] 所有文件操作限制在工作目录内

### 建议满足

- [ ] 提供明确的错误处理
- [ ] 操作前确认（对不可逆操作）
- [ ] 输出格式清晰、结构化
- [ ] 有中文描述和使用说明
- [ ] 依赖项最小化

### 评级标准

| 评级 | 含义 |
|------|------|
| 5.0 | 生产级，广泛使用，零已知问题 |
| 4.5+ | 高质量，稳定可靠 |
| 4.0+ | 可用，偶有边界情况 |
| 3.5+ | 基本可用，需要改进 |
| < 3.5 | 不上架 |

## 目录结构

```
skill-store/
├── catalog.json          ← 技能目录索引
├── README.md             ← 本文件
└── skills/               ← 技能文件
    ├── github-issues/    ← GitHub Issue 管理
    ├── github-pr/        ← GitHub PR 管理
    ├── code-review/      ← 代码质量检查
    ├── git-changelog/    ← Git 变更日志生成
    ├── api-tester/       ← API 接口测试
    ├── markdown-converter/ ← Markdown 格式转换
    ├── csv-analyzer/     ← CSV 数据分析
    ├── json-formatter/   ← JSON 处理工具
    ├── task-manager/     ← 任务管理助手
    ├── file-organizer/   ← 文件整理助手
    ├── translator/       ← 智能翻译
    ├── web-search/       ← Web 搜索聚合
    └── web-scraper/      ← 网页内容提取
```

## 许可证

MIT License
