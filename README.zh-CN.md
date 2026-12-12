[English](README.md) | [日本語](README.ja.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md)

<p align="center">
  <img src="https://img.shields.io/badge/VRChat_SDK-3.10.7-00b4d8?style=for-the-badge" alt="VRChat SDK" />
  <img src="https://img.shields.io/badge/UdonSharp-C%23_%E2%86%92_Udon-5C2D91?style=for-the-badge&logo=csharp&logoColor=white" alt="UdonSharp" />
  <img src="https://img.shields.io/badge/AI_Agent-Skills_%26_Rules-ff6b35?style=for-the-badge" alt="AI Agent 技能" />
  <img src="https://img.shields.io/github/license/niaka3dayo/agent-skills-vrc-udon?style=for-the-badge" alt="许可证" />
</p>

<p align="center">
  <img src="https://img.shields.io/npm/v/agent-skills-vrc-udon?style=flat-square&label=npm" alt="npm 版本" />
  <img src="https://img.shields.io/npm/dm/agent-skills-vrc-udon?style=flat-square&label=downloads" alt="npm 下载量" />
  <img src="https://img.shields.io/github/actions/workflow/status/niaka3dayo/agent-skills-vrc-udon/ci.yml?branch=dev&style=flat-square&label=CI" alt="CI" />
</p>

<h1 align="center">Agent Skills for VRChat UdonSharp</h1>

<p align="center">
  <b>帮助 AI 编码代理生成正确 UdonSharp 代码的技能、规则和验证钩子集</b>
</p>

<p align="center">
  <a href="#about">简介</a> &bull;
  <a href="#install">安装</a> &bull;
  <a href="#structure">项目结构</a> &bull;
  <a href="#skills">技能</a> &bull;
  <a href="#rules">规则</a> &bull;
  <a href="#hooks">钩子</a> &bull;
  <a href="#contributing">参与贡献</a> &bull;
  <a href="#disclaimer">免责声明</a>
</p>

---

<h2 id="about">简介</h2>

使用 **UdonSharp**（C# &rarr; Udon Assembly）进行 VRChat 世界开发时，存在与标准 C# 截然不同的严格编译限制。在 Udon runtime 中执行的代码里，`List<T>`、`async/await`、`try/catch`、LINQ 和 lambda 表达式等特性都会导致**编译错误**。由 Editor 求值的字段初始化式属于独立的 C# 执行上下文，可以使用其中部分特性来生成最终由 Udon 支持的字段值。

本仓库为 AI 编码代理提供必要的知识，使其从一开始就能生成正确的 UdonSharp 代码。

| 问题 | 解决方案 |
|------|----------|
| AI 在 Udon runtime 代码中生成 `List<T>`、`async/await` 等不兼容代码 | 规则 + 钩子自动检测并发出警告 |
| 同步变量膨胀 | 决策树 + 数据预算 |
| 错误的网络模式 | 模式库 + 反模式集 |
| SDK 版本间的功能差异 | 版本表 + 功能映射 |
| 后加入者的状态不一致 | 同步模式选择框架 |

**本项目不是：**
- VRChat SDK 或 UdonSharp 的分发包
- Unity 项目（不包含可执行代码）
- [VRChat 官方文档](https://creators.vrchat.com/) 的替代品
- 对所有 AI 行为的保证

> **Issues**：欢迎通过 [GitHub Issues](https://github.com/niaka3dayo/agent-skills-vrc-udon/issues) 提交 Bug 报告和知识请求。
> **PRs**：不接受 Pull Request。详情请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

<h2 id="install">安装</h2>

> **从 fork/clone 迁移？** &mdash; 你不再需要 fork 或 clone 本仓库，只需在你的 VRChat Unity 项目中执行以下任一安装命令即可。如果你之前 clone 过本仓库，切换后可以删除该目录。

### 方式一：skills CLI（推荐）

```bash
npx skills add niaka3dayo/agent-skills-vrc-udon
```

通过 [skills.sh](https://skills.sh) 生态系统将技能安装到你的项目中。skills CLI 需要 Node.js 22.20 或更高版本。

### 方式二：Claude Code 插件

```bash
claude plugin install vrc-udon-skills --marketplace niaka3dayo/agent-skills-vrc-udon
```

在早于 2.1.292 的 Claude Code 版本中，请先执行 `claude plugin marketplace add niaka3dayo/agent-skills-vrc-udon`，再执行 `claude plugin install vrc-udon-skills@agent-skills-vrc-udon`。

### 方式三：git clone

```bash
git clone https://github.com/niaka3dayo/agent-skills-vrc-udon.git
```

### 安装特定版本

所有已发布的版本都会永久保留在 npm 和 git 标签中，不会被删除。

```bash
# skills CLI（指定 git 标签）
npx skills add https://github.com/niaka3dayo/agent-skills-vrc-udon/tree/v2.3.0

# npm（v1.0.0 及以后的任意已发布版本）；技能位于 node_modules/agent-skills-vrc-udon/skills/
npm install --save-exact agent-skills-vrc-udon@2.3.0

# git 标签
git clone --branch v2.3.0 https://github.com/niaka3dayo/agent-skills-vrc-udon.git
```

---

<h2 id="structure">项目结构</h2>

```text
skills/                                  # 所有技能
  unity-vrc-udon-sharp/                 # UdonSharp 核心技能
    SKILL.md                              # 技能定义 + frontmatter
    LICENSE.txt                           # MIT 许可证
    CHEATSHEET.md                         # 速查表（1 页）
    rules/                               # 约束规则
      udonsharp-constraints.md
      udonsharp-networking.md
      udonsharp-sync-selection.md
    hooks/                               # PostToolUse 验证
      validate-udonsharp.sh
      validate-udonsharp.ps1
    assets/templates/                    # 代码模板（17 个文件）
    references/                          # 详细文档（25 个文件）
  unity-vrc-world-sdk-3/                # VRC World SDK 技能
    SKILL.md, LICENSE.txt, CHEATSHEET.md, references/（8 个文件）
templates/                               # AI 工具配置模板
  CLAUDE.md  AGENTS.md  GEMINI.md        # 项目指令模板（手动复制）
.claude-plugin/marketplace.json         # Claude Code 插件注册
hooks/hooks.json                        # Claude Code 插件钩子注册
CLAUDE.md                               # 开发指南（仅限本仓库）
```

---

<h2 id="skills">技能</h2>

### unity-vrc-udon-sharp

UdonSharp 脚本核心技能。涵盖编译约束、网络同步、事件和模板。

| 领域 | 内容 |
|------|------|
| **约束** | Udon runtime 中被禁用的 C# 特性及替代方案（`List<T>` &rarr; `DataList`、`async` &rarr; `SendCustomEventDelayedSeconds`），以及 Editor 字段初始化式的边界 |
| **网络同步** | Ownership 模型、Manual/Continuous 同步、FieldChangeCallback、反模式 |
| **NetworkCallable** | SDK 3.8.1 引入的参数化网络事件（最多 8 个参数） |
| **持久化** | SDK 3.7.4 引入的 PlayerData/PlayerObject API |
| **动态组件** | SDK 3.10.0 引入的 PhysBones、Contacts、VRC Constraints for Worlds |
| **网络加载** | String/Image 下载、VRCJson、VRCUrl 约束 |
| **模板** | 17 个模板（交互、同步模式、持久化、编辑器工具等） |

### unity-vrc-world-sdk-3

世界级别的场景设置、组件配置和性能优化。

| 领域 | 内容 |
|------|------|
| **场景设置** | VRC_SceneDescriptor、出生点、Reference Camera |
| **组件** | VRC_Pickup、Station、ObjectSync、Mirror、Portal、CameraDolly |
| **层级** | VRChat 预留层和碰撞矩阵 |
| **性能** | FPS 目标、Quest/Android 限制、优化清单 |
| **光照** | 烘焙光照最佳实践 |
| **音频/视频** | 空间音频、视频播放器选择（AVPro vs Unity） |
| **上传** | 上传前检查清单、AI 使用情况披露、构建和发布流程 |

---

<h2 id="rules">规则</h2>

规则是在 AI 代理生成代码之前对其进行引导的约束文件。

| 规则文件 | 内容 |
|----------|------|
| `udonsharp-constraints` | 被禁用的 C# 特性、代码生成规则、特性标注、可同步类型 |
| `udonsharp-networking` | Ownership 模型、同步模式、反模式、NetworkCallable 约束 |
| `udonsharp-sync-selection` | 同步决策树、数据预算目标、6 条最小化原则 |

**网络规则：** 名称不以 `_` 开头的无参数 `public` 方法会暴露给旧式网络调用。为仅限本地或自定义的 `public` 方法添加 `_`，只通过 `[NetworkCallable]` 显式公开所需入口。判断调用者权限时，应先确认 `NetworkCalling.InNetworkCall`，再读取 `NetworkCalling.CallingPlayer`，并与接收端所有权分开检查。不要将实例 Master 作为安全或访问控制边界。

### 同步决策树

```text
Q1: 其他玩家需要看到吗？
    否  --> 无需同步（0 字节）
    是  --> Q2

Q2: 后加入者需要获取当前状态吗？
    否  --> 仅使用事件（0 字节）
    是  --> Q3

Q3: 是否持续变化？（位置/旋转）
    是  --> Continuous 同步
    否  --> Manual 同步（最少量的 [UdonSynced]）
```

**目标**：每个 Behaviour < 50 字节。中小型世界：总计 < 100 字节。

---

<h2 id="hooks">验证钩子</h2>

每当代理写入或编辑 `.cs` 文件时，PostToolUse 钩子都会检查其内容，并将检查结果反馈给代理。

**Claude Code 插件** &mdash; 自动注册。插件运行的是 Bash 验证器，因此 `bash` 必须位于 `PATH` 中。在 Windows 上只需 Git Bash 即可，无需 `jq`。

**skills CLI 或 git clone** &mdash; 需自行注册钩子。对于 Claude Code，请将以下内容添加到 `.claude/settings.json`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/skills/unity-vrc-udon-sharp/hooks/validate-udonsharp.sh\""
          }
        ]
      }
    ]
  }
}
```

如需使用 PowerShell 验证器，请将 command 设置为 `pwsh -NoProfile -File "$CLAUDE_PROJECT_DIR/.claude/skills/unity-vrc-udon-sharp/hooks/validate-udonsharp.ps1"`。

| 类别 | 检查项 | 严重级别 |
|------|--------|----------|
| 依赖上下文的特性 | `List<T>`、LINQ、lambda 表达式（在 Udon runtime 中禁用；由 Editor 求值的字段初始化式中可能有效） | WARNING |
| Runtime 禁用特性 | `async/await`、`try/catch`、协程 | ERROR |
| 被禁用的模式 | `AddListener()`、`StartCoroutine()` | ERROR |
| 网络同步 | `[UdonSynced]` 缺少 `RequestSerialization()` | WARNING |
| 网络同步 | `[UdonSynced]` 缺少 `Networking.SetOwner()` | WARNING |
| 同步膨胀 | 单个 Behaviour 中同步变量超过 6 个 | WARNING |
| 同步膨胀 | 同步 `int[]`/`float[]`（建议使用更小的类型） | WARNING |
| 配置冲突 | `NoVariableSync` 模式下使用了 `[UdonSynced]` 字段 | ERROR |
| 配置冲突 | `None` 模式下使用了 `[NetworkCallable]`，或对自身调用 `SendCustomNetworkEvent`（事件不会送达） | WARNING |

同时支持 **Bash**（`validate-udonsharp.sh`）和 **PowerShell**（`validate-udonsharp.ps1`）。

检查结果会作为该次编辑的附加上下文传递给代理，手动运行时相同内容也会输出到 stderr。钩子不会阻止编辑。

当验证器无法执行（例如无法读取钩子输入或文件）时，会报告 `VALIDATOR-WARNING: validation skipped (<原因>)`，而不会将其视为验证成功。

Codex 使用 `apply_patch` 编辑文件，传给钩子的是补丁内容而不是文件路径。两个验证器都支持这种输入，并逐一检查补丁中涉及的 `.cs` 文件。

---

## SDK 版本

**当前支持 / 最后验证**：VRChat SDK 3.10.7

从 v4.0.0 起，本项目只支持最新的稳定版 SDK；只有在本仓库完成验证后，支持目标才会切换到新的稳定版本。目前最后验证的目标是 3.10.7。

下表保留了便于迁移参考的功能引入历史。SDK 3.7.1-3.10.6的条目仅供历史参考，不属于本 Skill 的支持或验证目标。这是本 Skill 的支持边界，并不代表 VRChat 自身的 SDK 政策。

| SDK 版本 | 主要特性 | 状态 |
|:--------:|:---------|:----:|
| **3.7.1** | `StringBuilder`、`Regex`、`System.Random` | 历史 |
| **3.7.4** | Persistence API（PlayerData / PlayerObject） | 历史 |
| **3.7.6** | 多平台构建与发布（PC + Android） | 历史 |
| **3.8.0** | PhysBone 依赖排序、Force Kinematic On Remote | 历史 |
| **3.8.1** | `[NetworkCallable]` 参数化事件、`Others`/`Self` 目标 | 历史 |
| **3.9.0** | Camera Dolly API、Auto Hold 拾取 | 历史 |
| **3.10.0** | VRChat Dynamics for Worlds（PhysBones、Contacts、VRC Constraints） | 历史 |
| **3.10.1** | Bug 修复、稳定性改进 | 历史 |
| **3.10.2** | EventTiming.PostLateUpdate/FixedUpdate、PhysBones 修复、着色器时间全局变量 | 历史 |
| **3.10.3** | `VRCPlayerApi.isVRCPlus`、VRCRaycast（头像）、Mirror 渲染顺序修复 | 历史 |
| **3.10.4** | VRCTween、Box 形 Contacts、Global Avatar PhysBone Colliders、世界 `VRCPhysBoneCollider` Udon 访问、DataList/DataDictionary 容量 API | 历史 |
| **3.10.5** | WorldQualitySettings、VRCQualitySettings 写入、Assembly Version Defines、Pickup Outline Renderers、Pipeline Manager 验证 | 历史 |
| **3.10.6** | VRCBillboard、VRCVelocityTracker、VRCPlacementZone、Constraint source 操作方法与 Smoothing Factor、Interact Outline Renderers、UdonSharp 枚举比较与命名参数修复 | 历史 |
| **3.10.7** | 上传世界时需披露 AI 使用情况。更新已有世界时，发布前请点击“Save Changes”保存所选项。 | 当前支持 / 最后验证 |

> **注意**：发布前，请确认项目使用的是 VRChat 当前支持的 SDK 版本。

---

## 官方资源

| 资源 | 链接 |
|------|------|
| VRChat 创作者文档 | https://creators.vrchat.com/ |
| UdonSharp API 参考 | https://udonsharp.docs.vrchat.com/ |
| VRChat 论坛（问答） | https://ask.vrchat.com/ |
| VRChat Canny（Bug/功能请求） | https://feedback.vrchat.com/ |
| VRChat 社区 GitHub | https://github.com/vrchat-community |

---

<h2 id="community-contributors">社区贡献者</h2>

感谢这些提交具体 Issue、参与验证并帮助完善修正方案的贡献者。

<!-- community-contributors:start -->
<p>
<a href="https://github.com/KatanoShingo" title="@KatanoShingo"><img src="https://github.com/KatanoShingo.png?size=64" width="64" height="64" alt="@KatanoShingo"></a>
<a href="https://github.com/Guribo" title="@Guribo"><img src="https://github.com/Guribo.png?size=64" width="64" height="64" alt="@Guribo"></a>
<a href="https://github.com/haru0416-dev" title="@haru0416-dev"><img src="https://github.com/haru0416-dev.png?size=64" width="64" height="64" alt="@haru0416-dev"></a>
<a href="https://github.com/Yodokoro" title="@Yodokoro"><img src="https://github.com/Yodokoro.png?size=64" width="64" height="64" alt="@Yodokoro"></a>
<a href="https://github.com/tetradice" title="@tetradice"><img src="https://github.com/tetradice.png?size=64" width="64" height="64" alt="@tetradice"></a>
<a href="https://github.com/owlboy" title="@owlboy"><img src="https://github.com/owlboy.png?size=64" width="64" height="64" alt="@owlboy"></a>
<a href="https://github.com/nomlasvrc" title="@nomlasvrc"><img src="https://github.com/nomlasvrc.png?size=64" width="64" height="64" alt="@nomlasvrc"></a>
<a href="https://github.com/ureishi" title="@ureishi"><img src="https://github.com/ureishi.png?size=64" width="64" height="64" alt="@ureishi"></a>
<a href="https://github.com/irucaVRC" title="@irucaVRC"><img src="https://github.com/irucaVRC.png?size=64" width="64" height="64" alt="@irucaVRC"></a>
</p>
<!-- community-contributors:end -->

---

<h2 id="contributing">参与贡献</h2>

**欢迎提交 Issues** -- Bug 报告和知识请求有助于改进本项目。

**不接受 Pull Request** -- 所有修复和更新均由维护者完成。

详情请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

<h2 id="disclaimer">免责声明</h2>

> **本项目与 VRChat Inc. 无关。不存在任何官方认可、合作或关联关系。**
>
> "VRChat"、"UdonSharp"、"Udon" 及相关名称/标识是 VRChat Inc. 的商标。所有商标归其各自所有者所有。
>
> 本仓库是一个**个人知识库**，旨在帮助 AI 编码代理生成正确的 UdonSharp 代码。不分发 VRChat SDK 或 UdonSharp 编译器的任何部分。

### 准确性

- 内容以 **"按原样"（AS IS）** 提供，不附带任何保证。请参阅 [LICENSE](LICENSE)。
- 这是一个个人项目。**可能存在错误、过时信息或不完整的内容。** 请始终以 [VRChat 官方文档](https://creators.vrchat.com/) 为准进行验证。
- 作者不对因使用本仓库而导致的任何问题（构建错误、上传被拒、意外的世界行为等）承担责任。
- 当前支持的 SDK 仅为最后验证过的 3.10.7。较旧版本的条目只是迁移历史信息，并不承诺对这些 SDK 进行验证或修复。VRChat 新版本发布后，行为可能会发生变化。

### AI 辅助创建

本知识库在 AI 工具（Claude、Gemini、Codex）的辅助下创建和维护。所有内容均已经过审核，但 AI 生成的部分可能包含细微错误。使用风险自负。

---

## 许可证

本项目采用 **MIT 许可证** 授权。详情请参阅 [LICENSE](LICENSE)。

你可以在 MIT 许可证条款下自由地 fork、修改和再分发。此许可证适用于本仓库中的文档、规则、模板和钩子，**不**授予对 VRChat SDK、UdonSharp 编译器或其他 VRChat 知识产权的任何权利。
