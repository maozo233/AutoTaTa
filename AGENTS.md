# AGENTS.md

## 1. 项目定位与归档状态

AutoTaTa 是《塔塔冒险队》的非官方 Windows 自动化工具，官方维护已停止，最后功能版本为 `v0.2.36`。
历史开发环境为 Windows x64、Python 3.12、PySide6/QML 和 MuMu 模拟器。
视觉逻辑使用 OpenCV、NumPy 和 RapidOCR/ONNX Runtime，设备路径涉及 MuMu SDK、ADB/MaaTouch 和 Windows 窗口捕获。

- 游戏或模拟器更新后，优先重采截图，重新核对模板、识别区域、画面裁剪和输入坐标。
- 当前仓库是非商业源码展示。GitHub Release 安装包已移除，`v0.2.36` 为历史源码标签。
- 公开快照省略部分运行资源、Android 适配文件和私有回放样本。先查资源清单，再判断启动、测试和打包条件。
- 上游 Issues 已关闭。Fork 应记录自己的游戏版本、模拟器版本、分辨率、DPI 与验证范围。

## 2. 目录与模块地图

| 路径 | 职责和入口 |
| --- | --- |
| `main.py` | 统一入口，调用 `autotata.app.main()`。 |
| `autotata/` | `app.py` 管理壳窗口和功能导航，`runtime.py` 初始化 Qt 图形环境，`paths.py` 和 `log_policy.py` 管理路径和日志，`smoke.py` 检查桌面 UI。 |
| `assets/ui/` | `AutoTaTa.qml` 为主页与页面壳，`Main.qml` 为钓鱼窗口；其余功能使用 `LineupPage.qml`、`RaftingPage.qml`、`TreasurePage.qml`。 |
| `fishing/` | `__main__.py` 为独立入口，`gpu_app.py` 为 Qt 桥接，`runner.py` 编排会话，`vision.py` 识别，`engine.py` 决策。设备接入由 `adb_session.py`、`generic_adb.py`、`windows.py` 等提供。 |
| `lineup/` | `__main__.py` 为独立入口，`backend.py` 负责导入、编辑和启动，`recognition.py` 识别阵容图，`vision.py` 读游戏画面，`engine.py` 规划，`runner.py` 执行和确认，`diagnostics.py` 记录现场。 |
| `rafting/` | `__main__.py` 为独立入口，`backend.py` 桥接配置与任务，`runner.py` 编排，`vision.py`、`controls.py`、`inventory.py` 读取画面和状态，`engine.py` 决策。 |
| `treasure/` | `__main__.py` 为独立入口，`backend.py` 管理棋盘和求解，`capture.py` 监看画面，`vision.py` 提取棋盘和宝物，`inference.py`、`solver.py` 处理推断与求解。 |
| `packaging/` | `AutoTaTa.spec` 定义 PyInstaller 统一包的入口、依赖与资源。 |
| `scripts/` | `setup.bat` 建环境，`start.bat` 启动统一应用，`start-*.bat` 启动单功能，`build.bat` 构建统一包。 |
| `tools/` | `check_source_assets.py` 检查资源，`build.py` 打包，`verify_release.py` 核验产物，`release_policy.py` 管理本地产物保留。 |
| `tests/` | `test_*.py` 覆盖算法、回放、Qt 交互和打包规则，`ui_helpers.py` 提供实际弹窗的测试操作。 |

## 3. 核心架构与数据流

### Qt 与功能边界

- `autotata.app.Shell` 创建 Qt 应用和 `QQmlApplicationEngine`，向 QML 注入 `nav`、`assetBase` 和 `popupWindows` 等上下文。
- `Navigation` 按需加载功能，通过上下文注入 `lineup`、`rafting` 和 `treasure`。
- 钓鱼窗口由 `fishing.gpu_app.GpuApp` 管理，独立的 QML 引擎使用 `backend`。
- QML 通过 `QObject` 的 `Property`、`Slot`、`Signal` 与后端交互。改状态字段、信号或槽时同时检查 QML 调用点。
- 识别、设备发现、输入循环和求解按功能放在后台线程。结果沿现有队列与 `QTimer` 轮询，或通过 Qt 信号回到 UI。

### 设备、图像与动作

- 钓鱼、上阵和漂流按模式选取截图与输入通道。MuMu 路径查 `fishing/adb_session.py`，通用 ADB/MaaTouch 查 `fishing/generic_adb.py`，窗口路径查 `fishing/windows.py`。
- 跟踪问题时沿设备和显示区选择 → 原始帧 → 裁剪与识别 → 引擎判断 → 输入 → 新帧确认排查。
- 上阵有两条图像路径。导入图生成目标阵容，实时帧确认现有棋盘、候选列表、拖拽结果和最终阵容。
- 上阵支持识别结果经 `FormationStream` 逐步进入部署。导入可能直接触发上阵，复现 UI 时使用离线样本，真机验证前先检查目标设备。
- 寻宝的 `capture.Watcher` 探测 MuMu 显示区，稳定棋盘观测后通知后端，再更新推断和求解状态。

### 配置、资源与日志

- `autotata.paths.ROOT` 在源码运行时为项目根目录，在打包运行时为 EXE 所在目录。
- `ASSETS` 指向源码的 `assets/` 或 PyInstaller 解包目录中的 `assets/`。冻结入口会切换工作目录，路径通过 `ROOT` 或 `ASSETS` 构造。
- 保留 `settings.json`（钓鱼）、`lineup-settings.json`、`rafting-settings.json` 和 `lineup-reference.png` 的读取兼容性。
- 共用日志位于 `ROOT/logs/session.log`。上阵最近 20 次记录位于 `ROOT/logs/lineup-runs/`，包括阵容原图、识别结果和关键帧。
- 诊断文件留在本机。需要外发时先检查截图、设备地址和路径，再由用户导出。

## 4. 关键约束与避坑红线

- **Qt 线程**：QML、窗口和 UI 属性更新走 GUI 线程。沿用队列或信号交接结果，保留取消、会话代次和停止后的清理。
- **界面桥接**：改对象名、槽签名或状态键前搜索 Python、QML、冒烟和 Qt 测试的调用。测试弹窗点击时核对事件实际发送到的窗口。
- **坐标**：分别记录 QML 逻辑坐标、桌面像素、截图裁剪坐标与设备显示坐标。对照 `lineup/overlay.py`、`treasure/overlay.py` 的 DPR 与屏幕原点换算。
- **模板**：先验证截图来源、画幅、缩放、遮挡、留边和网格完整性，再调整阈值。对范围过大、缺行和身份不明的输入保留拒绝或待确认路径。
- **上阵**：保持空格与未知格语义、识别流取消，以及滑动和拖拽后的新帧确认。验证身份、位置、数量和已确认项是否保持。
- **寻宝**：变更棋盘、托盘或完成状态的识别时，分开验证画面观察与求解器。连续帧覆盖棋盘切换和识别不稳定的情况。
- **实机副作用**：首次排查用离线回放或测试替身。真实输入和关机相关验证需明确授权，保留现有停止热键和关机主动选择机制。
- **已知缺口**：0.2.36 的真实游戏完整上阵未复测。候选筛选与下拉点击穿透尚有反馈；寻宝仍有误识别，缺少真实高等级关卡连续验收。
- **授权**：作者可授权的人工及 AI 辅助产出适用 PolyForm Noncommercial 1.0.0。保留署名和许可，第三方依赖与游戏素材按各自条款处理。
- **仓库边界**：保留依赖版本、便携配置和诊断布局的兼容性。提交前排除运行配置、私有日志、测试原图、游戏素材和二进制产物。

## 5. 常用运行与验证命令

以下为 Windows PowerShell，从仓库根目录执行。先安装能被 `py -3.12` 找到的 Python 3.12 x64。历史运行依赖见 `requirements.txt`。

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 检查公开快照与完整运行资源的差距
.\.venv\Scripts\python.exe tools/check_source_assets.py
.\.venv\Scripts\python.exe tools/check_source_assets.py --strict

# 统一入口
.\.venv\Scripts\python.exe main.py

# 单功能入口
.\.venv\Scripts\python.exe -m fishing
.\.venv\Scripts\python.exe -m lineup
.\.venv\Scripts\python.exe -m rafting
.\.venv\Scripts\python.exe -m treasure
```

完整环境下运行桌面冒烟，通过 `main.py` 调用 `autotata/smoke.py`。使用有图形会话的 Windows 桌面，检查新输出的 `smoke.json` 中 `passed` 和 `errors`，并核对截图。

```powershell
.\.venv\Scripts\python.exe main.py --smoke-test validation/smoke
```

先运行不连接游戏的求解测试。补齐相关资源和图形环境后，按改动范围扩展到全量发现。

```powershell
.\.venv\Scripts\python.exe -m unittest tests.test_treasure_solver tests.test_treasure_enumeration
.\.venv\Scripts\python.exe -m unittest discover -s tests -p 'test_lineup*.py' -v
.\.venv\Scripts\python.exe -m unittest discover -s tests -p 'test_*.py' -v
```

仅在具备完整且可用的资源后打包。`build.bat` 安装构建依赖并调用 `tools/build.py`，只支持 `all`。

```powershell
.\scripts\build.bat all
.\.venv\Scripts\python.exe tools/verify_release.py validation/release
```

默认输出为 `dist/all/AutoTaTa.exe` 和 `releases/<版本>/all/AutoTaTa-<版本>-windows-x64.zip`。
构建成功后会清理较旧的本地版本，只保留最近三个。核验报告和桌面冒烟仅覆盖相应测试范围，实机验收另行记录。

## 6. 延伸文档索引

- 查当前缺陷、已知触发条件与验收缺口：[KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md)。
- 查设计取舍、Figma 与 AI 协作流程：[DESIGN_AND_AI.md](docs/DESIGN_AND_AI.md)。
- 查归档状态和历史支持范围：[MAINTENANCE.md](docs/MAINTENANCE.md)。
- 查历史操作、模拟器设置和诊断导出：[USAGE.md](docs/USAGE.md)。
- 查非商业授权及第三方权利边界：[LICENSE_SCOPE.md](docs/legal/LICENSE_SCOPE.md)。
- 查缺失资源与可复现范围：[SOURCE_DISTRIBUTION.md](docs/SOURCE_DISTRIBUTION.md)、[RESOURCE_MANIFEST.json](docs/RESOURCE_MANIFEST.json)。
- 查 197 项上阵历史回归与证据范围：[VALIDATION_SUMMARY.md](docs/VALIDATION_SUMMARY.md)。
