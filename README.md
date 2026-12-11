<p align="center"><img src="assets/app-icon.png" width="132" height="132" alt="AutoTaTa" /></p>
<h1 align="center">AutoTaTa</h1>
<p align="center">《塔塔冒险队》的非官方桌面自动化工具，配合 Windows 安卓模拟器使用。<br />通过 ADB 或 MuMu SDK 连接模拟器，辅助一键上阵、自动钓鱼、寻宝辅助与漂流大赛。</p>
<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="#交互演示">交互演示</a> &nbsp;·&nbsp; <a href="#设计与工程取舍">设计与工程取舍</a> &nbsp;·&nbsp; <a href="#快速启动与限制">快速启动与限制</a> &nbsp;·&nbsp; <a href="docs/KNOWN_ISSUES.md">已知问题</a></p>
<p align="center">
  <img src="https://img.shields.io/badge/Version-0.2.36-4285F4" alt="Version: 0.2.36" />
  <img src="https://img.shields.io/badge/Maintenance-Stopped-71717A" alt="Maintenance: Stopped" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-4CAF50" alt="License: PolyForm Noncommercial 1.0.0" /></a>
  <img src="https://img.shields.io/badge/Stack-Python%20%7C%20PySide6-18181B" alt="Stack: Python | PySide6" />
  <img src="https://img.shields.io/badge/Platform-Windows-526075" alt="Platform: Windows" />
</p>

<p align="center"><a href="docs/media/home.png"><picture><source media="(max-width: 600px)" srcset="docs/media/window-home.svg" /><img src="docs/media/cover-zh.svg" width="75%" alt="AutoTaTa 主页，完整展示一键上阵、自动钓鱼、寻宝辅助和漂流大赛四个入口" /></picture></a></p>

## 为什么做 AutoTaTa

照着攻略排阵，往往要在截图和模拟器之间来回切换，逐只翻库存、核对站位。钓鱼要守着浮漂，漂流每轮又要从相同的奖励里挑一次。AutoTaTa 让玩家用一张图指定阵容，提前排好想要的奖励、定好消耗上限——少查几遍攻略，少点几轮重复按钮，把时间留给真正的冒险。

> [!IMPORTANT]
> **前置依赖与维护状态**：本项目运行期需配合 Windows 上的安卓模拟器，通过 [Android Platform Tools ADB](https://developer.android.com/tools/releases/platform-tools) 或 [MuMu 模拟器](https://mumu.163.com/) SDK 连接游戏画面。项目已于 **2026-10-28** 停止维护并冻结于 `0.2.36`，仅作为源码与设计工程记录保留；不提供整合安装包，也不保证兼容后续游戏与模拟器版本。详见 [维护记录](docs/MAINTENANCE.md)。

**Windows · 0.2.36 · 已停止维护**　点击任一窗口可查看原图。

<table>
  <tr>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/lineup.png"><img src="docs/media/preview-lineup.svg" width="75%" alt="一键上阵" /></a></div><strong>一键上阵</strong><br />照着分享的阵容图自动排阵，支持逐格更正。</td>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/fishing.png"><img src="docs/media/preview-fishing.svg" width="75%" alt="自动钓鱼" /></a></div><strong>自动钓鱼</strong><br />自动抛竿、控鱼，并与队友配合补饵。</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/treasure.png"><img src="docs/media/preview-treasure.svg" width="75%" alt="寻宝辅助" /></a></div><strong>寻宝辅助</strong><br />读取模拟器棋盘，比较未挖格的命中概率。</td>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/rafting.png"><img src="docs/media/preview-rafting.svg" width="75%" alt="漂流大赛" /></a></div><strong>漂流大赛</strong><br />调整用船倍率，拖动奖励卡决定优先级。</td>
  </tr>
</table>

## 交互演示

以下四段演示录自 `0.2.36` 实机窗口，每段先展示完整界面，再跟随指针完成一次操作（开启系统「减少动态效果」时自动回退为静态窗口图）。阵容与棋盘使用示例数据，全程未连接游戏。

### 一键上阵 · 从一张阵容图排好队伍

把攻略截图或朋友分享的阵容图粘贴进来，AutoTaTa 会按外观识别不同进化阶段的塔塔并读出目标站位。部署时自动保留已站对位置的塔塔、移位并从库存补齐缺口；缺少指定阶段时，可用同一进化链中的塔塔替代。

预览里的问号表示身份待确认。本轮操作停止后，点开格子即可重新选择塔塔或设为空位。下面演示的是把第十格更正为空位。

<p align="center"><a href="docs/media/interaction-lineup.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-lineup.svg" /><img src="docs/media/interaction-lineup.svg" width="383" alt="点开第二行最右侧的问号，在修正窗口选择设为空位，返回后该格已清空" /></picture></a></p>

截图范围影响站位。5×5 和 3×4 阵容都要保留完整己方场地；大截图可框掉敌方和底部按钮，但如果五行棋盘已经截掉一整行，即使缺的是空行，也要重新截图。[阵容导入说明](docs/USAGE.md#一键上阵第一版)

### 寻宝辅助 · 看清下一铲的命中概率

开启自动识别后，助手通过 MuMu SDK 持续读取模拟器画面，根据宝物剪影判断形状和尺寸，再结合已挖出的空地和宝物占格，计算每个未挖格命中宝物的概率。棋盘变化后，确认新画面就会重新计算，玩家可以直接看着概率选下一铲。

也可以手动修正棋盘或宝物配置。演示中把中央推荐格标为「空地」，四周格子的概率随即更新，推荐位置也跟着改变。

<p align="center"><a href="docs/media/interaction-treasure.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-treasure.svg" /><img src="docs/media/interaction-treasure.svg" width="510" alt="中心格从推荐的 44% 变为空地，附近四格重新计算为 45%" /></picture></a></p>

### 漂流大赛 · 调整用船倍率，排好奖励顺序

运行中也能调整用船倍率，新设置会在下一轮转盘前应用。奖励按偏好从左到右排列——像演示里这样把第三项拖到最前，之后遇到三选一，助手就会自动挑选在场选项中排名最高的奖励。设好用船预算即可让转盘和领奖自动进行；免费转盘不占预算，遇到购船提示会自动停止。

<p align="center"><a href="docs/media/interaction-rewards.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-rafting.svg" /><img src="docs/media/interaction-rewards.svg" width="428" alt="按住第三张奖励卡拖到最左侧，松手后前两项顺次后移" /></picture></a></p>

### 自动钓鱼 · 控制用竿消耗，与队友配合打窝

助手自动抛竿、控鱼，也能配合队友补饵。开启自动补饵后，会结合鱼竿等级与当前幸运值判断是否撒饵；幸运值不足时先等待队友补满，超时仍不足再按本机鱼饵库存和预算决定是否补饵。

鱼竿和鱼饵分别计数。演示把「本次用竿预算」从 `0` 不限改为 `30`，下方「已用钓竿」随即显示 `0 / 30`。

<p align="center"><a href="docs/media/interaction-fishing.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-fishing.svg" /><img src="docs/media/interaction-fishing.svg" width="424" alt="钓鱼完整窗口中，将本次用竿预算从 0 不限改为 30，状态区同步显示 0 / 30" /></picture></a></p>

## 设计与工程取舍

- **把不确定与失败态做成正式交互，而不是盲目继续点击。** 一键上阵明确区分「空位 / 已确认 / 未知」三态，未知格保留问号并支持就地修正；寻宝棋盘同样允许直接标注空地或宝物并实时重算。遇到缺行截图、未知页面或购船弹窗时主动停机交还控制权，避免误消耗游戏资源。[阵容编辑器](docs/media/lineup-editor.png) · [寻宝全图](docs/media/treasure.png)
- **按任务组织单一窗口，把预算和优先级前置到操作现场。** 主页仅保留四个明确入口，进入任务后在同一页收拢设备状态、核心参数与显式停止按钮；钓鱼页将用竿预算与实时计数并置，漂流页用横向拖拽卡片直接表达奖励排序，减少多级跳转与记忆负担。[主页全图](docs/media/home.png) · [钓鱼全图](docs/media/fishing.png)
- **精确枚举与采样回退并用，并诚实标注估算边界。** 寻宝求解器优先按已确认格精确枚举所有合法布局；当搜索空间超出本地实时计算预算时自动降级为采样估算，并在界面明确标注「估算」状态，兼顾桌面端响应速度与结果透明度。

## 架构与实现

产品范围、信息层级、Figma 视觉与组件系统、交互规范以及 Windows 端到端验收均由本人主导；从 AI 初稿出发在 Figma 中重构布局、字号与组件状态，再通过 **AI-Assisted Engineering** 加速 Qt Quick / Python 实现、失败样本回放与回归测试验证，最终由本人裁定识别可信边界与停机策略。[设计与 AI 协作记录](docs/DESIGN_AND_AI.md)

```mermaid
flowchart LR
    Emu["Windows 安卓模拟器<br/>ADB / MuMu SDK"] --> CV["本地视觉采集与识别<br/>图像匹配 + OCR"]
    CV --> Core["任务执行与求解引擎<br/>上阵 · 钓鱼 · 漂流 · 寻宝求解器"]
    Core --> UI["Qt Quick / PySide6 桌面界面<br/>实时状态 · 就地修正"]
    UI -. "人工修正 / 预算上限 / 显式停止" .-> Core
```

界面采用 **Qt Quick + PySide6** 组件化实现，运行期逻辑全部基于本地计算机视觉、OCR 与组合求解器，不依赖在线大模型。关键源码与记录入口：[界面组件](assets/ui) · [上阵实现](lineup) · [寻宝求解器](treasure/solver.py) · [验证摘要](docs/VALIDATION_SUMMARY.md)

## 快速启动与限制

仓库公开源码与设计资料，不提供整合安装包；游戏图包、识别模板、现场诊断图及部分运行依赖未随库分发。按 [环境与复现说明](docs/SOURCE_DISTRIBUTION.md) 准备好 Python 环境后，可在仓库根目录检查资源清单或独立运行寻宝求解单元测试：

```powershell
python tools/check_source_assets.py
python -m unittest tests.test_treasure_solver tests.test_treasure_enumeration
```

在两台机器收集的 40 条记录去重后的 25 张原图回放中，一键上阵未确认格子从 **12 格降至 8 格**，且原先已确认身份保持一致；`0.2.36` 通过了 **197 项一键上阵回归检查**（游戏内从导入到完成上阵的端到端流程在停维时仍待复测）。

- **一键上阵**仍可能漏认或认错角色；手动搜索修正时，输入关键词有时无法收窄候选列表。
- **寻宝辅助**仍存在棋盘误识别；1–24 关包含预设，高等级关卡缺少连续实战验证。
- **部分下拉菜单**在特定窗口状态下会出现点击穿透，误触下方控件。[完整已知问题](docs/KNOWN_ISSUES.md)

<details>
<summary>常见问题 Troubleshooting</summary>

- **为什么仓库里没有 `.exe` 安装包和游戏识别模板？** 为遵守版权与第三方素材边界，游戏美术资源、识别模板、现场截图样本与部分闭源运行依赖未随仓库分发；仓库仅公开源码、QML 组件体系与可独立运行的寻宝求解测试。
- **一键上阵提示截图不完整怎么办？** 5×5 与 3×4 阵容图必须保留完整己方场地。大截图可裁掉敌方与底部按钮，但若五行棋盘已经缺少整行，哪怕该行为空行，也需重新截取完整场地。
- **还能在最新版游戏或模拟器上继续使用吗？** 项目最后一次功能维护为 `2026-10-24`，`2026-10-28` 停止维护并冻结于 `0.2.36`；兼容性仅以当时版本为限，Issues 已关闭且无后续修复排期。

</details>

## 许可与边界

作者有权授权的人工与 AI 协作创作部分均采用 **PolyForm Noncommercial 1.0.0**（非商业源码可见许可，非 OSI 开源协议）。商业性使用须另获许可，使用或再分发时须保留许可原文及 `Required Notice: Copyright 2026 maozo (https://github.com/maozo233)`。本项目为非官方个人工具且已冻结于 `0.2.36`，不提供安装包、兼容性保证或技术支持；第三方软件、字体、商标及截图中的游戏美术均保留各自权利。

[许可证](LICENSE) · [声明](NOTICE.md) · [授权范围](docs/legal/LICENSE_SCOPE.md) · [第三方说明](docs/legal/THIRD_PARTY_NOTICES.md) · [免责声明](docs/legal/DISCLAIMER.md)

<!-- 如恢复作品集与联系入口，请在此另起二级标题。 -->
