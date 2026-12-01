# MP4 转换器

把桌面上的 `MP4转换器.py`（Python + tkinter + Pillow）重写为 **C# / .NET 10 / WPF** 原生 Windows 桌面工具。
当前用途：**把番剧视频整理成可导入大疆相机的素材**（现有 `DJI_..._D.MP4` + `.LRF`），并在旁边生成说明图。视觉/材质/字体/图标体系保持；本轮只改工作流语义与标注图能力。

![主界面 100%：父目录多部番剧，表格含番剧列](docs/screens/after-main-100.png)

> 纹理拆解（参照 / 200% 前后 / A-B / 字体 A/B / 配方 / Mica spike）：[docs/texture-teardown.md](docs/texture-teardown.md)  
> 材质决策（Auto/Mica/Solid、force 开关、ClearType 架构、真机补验）：[docs/material-decision.md](docs/material-decision.md)  
> 字体 A/B、图标表、app.ico 九帧与 200% 组件裁切：[docs/screens/texture/](docs/screens/texture/)；许可：[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)

> 工作流规格与待确认项：[docs/workflow-spec.md](docs/workflow-spec.md)  
> 说明图证据（100/200/缩略图/输出目录）：[docs/screens/annotation/](docs/screens/annotation/)  
> 入库走查截图：[docs/screens/workflow/](docs/screens/workflow/)  
> 交互规格（焦点地图 / 密度预算 / 状态机表 / 键盘走查）：[docs/interaction-spec.md](docs/interaction-spec.md)  
> 发布与签名：[docs/release.md](docs/release.md)  
> 构建/测试/焦点/密度实测：[docs/verification.md](docs/verification.md)  
> 设计 token 与状态矩阵：[docs/design-system.md](docs/design-system.md)。所有截图均来自真实运行程序。

---

## 番剧 → 大疆相机入库（本轮）

| 步骤 | 界面 | 产物 |
|---|---|---|
| 1 选择父目录/番剧 | 视频入库页 / 目录 | 父目录下每个一级子文件夹 = 一部番剧 |
| 2 核对 DJI 命名 | 预览表（含「番剧」列） | 每部番剧独立序号 + LRF/MP4 名 |
| 3 生成素材 | 「生成素材」 | 每部番剧各生成 N 组 MP4+LRF，写回各自子文件夹 |
| 4 说明图 | 「2 说明图」标签 | 每部番剧一张片头说明图，1200×675 PNG/JPG 92 |
| 5 导入相机 | 手动 | **camera-import=unverified**，不自动写 DCIM |

- 标题栏步骤提示：选择番剧 → 核对 DJI 命名 → 生成素材 → 说明图 → 导入相机。
- **父目录模式**：选择父目录后，一级子文件夹各视为一部番剧；表格显示番剧列；每部番剧独立从「编号」开始，输出写回该番剧文件夹。
- **片头说明图**：每部番剧各 1 张，写入该番剧文件夹，`0000_` 排在 DJI 素材前。
- 说明图按**每部番剧一张**，默认命名 `0000_<番剧名>_说明.<ext>`，`0000_` 排在 DJI 素材前；可选番剧/季/日期；生成前预览；有冲突先确认。
- 不转码、不修改视频内容；不猜测相机规则。
- 相机导入未实测，**不写「已导入相机」**；当前只提供输出目录。

### 已知限制
- 相机是否识别 PNG/JPG、相册排序/缩略图规则：待确认。
- 父目录模式只扫一层子文件夹；更深层嵌套、多级分类不自动进入。
- 未做 DCIM/可移动盘自动导入。
- 1200×675 是保守默认；1920×1080 待确认。

---

## 纹理升级

| 维度 | 交付 |
| --- | --- |
| 材质 | 方向 B「冷黑」：`#08090B` 底 / `#16181D` 卡片 / `#1E2025` 抬升 / `#0D0E12` 输入；1px 发丝线 + 顶部内高光；Mica 仅在 Win11 22H2+透明开+非远程/高对比/省电时启用；**Mica 只透标题栏，正文/页脚始终不透明**；本机走纯色回退 |
| 字体 | Noto Sans SC（系统，不嵌入）+ Microsoft YaHei UI 回退；正文 14/21、次级 12/17、caption 11/15、H1 20/30；真实 400/500/600 |
| 图标 | Lucide ISC 单一族，24 grid / 1.5 stroke / 16·20 使用；标题栏、标签页、工具栏、命令面板、对话框、空/成功态一致 |
| keycap | 18px 高、11px/Medium、4px 圆角；底部四组上下文提示、命令面板、对话框 Enter/Esc、帮助窗均使用 |
| 焦点 | 1px accent + 3px/24% 外光；列表 1px 内嵌 + 2px/20%；仅键盘显示，鼠标点击不亮 |
| 动效 | hover 140 / enter 180 / page 220 / press 90ms / scale .98；tab 指示器 200ms；尊重 `ClientAreaAnimation` |
| 图标 | 16/32/256 等九帧 app.ico；16px 单独简化，不把 256 缩到 16 |
| 回退 | 无 Mica / 透明关闭 / Win10 / 远程 → 不透明 `#08090B`；全部文本窗口 `AllowsTransparency=False`，保 ClearType |
| 体积/启动 | 单文件 `publish\MP4转换器.exe` 489,384 字节；冷启动到可见窗口实测 **683ms**（外部 Stopwatch，含 shell 启动开销） |
| 颜色纪律 | 主界面 accent 像素 **0.929%**（预算 <5%）；单一 `#4C8DFF` |
| 窗口边框 | DWM attr 34 只接受不透明 RGB，令牌改为 `#23252B`；修复了整窗 1px 白边 |
| 材质开关 | `MP4CONVERTER_MATERIAL=auto|mica|solid`；`solid` 为确定性截图/回滚开关 |
| 状态措辞 | 本机 `requested=not_requested / painted=no / visual=unverified`；Mica 代码路径 requested=ok 只在 spike 的 attr 成功，不等于视觉通过 |

完整证据与未完成项见 [docs/texture-teardown.md](docs/texture-teardown.md)。本轮没有改动信息架构、状态机、焦点地图、命令矩阵或 21 项测试。

---

## 上一轮交互升级

| 维度 | 交付 |
| --- | --- |
| 焦点 | 全键盘可完成 选目录 → 扫描 → 开始 → 确认 → 取消/完成；焦点环由 `FocusVisualStyle` 驱动，**只对键盘显示**，鼠标点击不出现；对话框/命令面板有焦点陷阱，关闭后回焦触发控件 |
| 密度 | 1120×900 首屏 **17 行**；900×620 **10 行**；行高 36；标题栏 40 / 页头 52 / 工具栏 52 / 列表头 40 / 状态栏 43；列表高度 > 窗口 50% |
| 状态 | 纯逻辑 `UiStateMachine`（13 个互斥状态、`ProcessingKind`），集中在 `Mp4Converter.Interaction`，无 WPF 依赖；`UI = f(State)` 渲染面板、命令、文案、进度、焦点 |
| 命令 | 全部按钮绑定 `ICommand`；`Ctrl+K` 命令面板的 10 个命令与按钮/快捷键共用同一实例；禁用命令显示原因；`Ctrl+/` 快捷键帮助 |
| 选中 | 列表行选中后：`Enter` 在资源管理器定位源文件，`Ctrl+C` 复制 LRF 名；底部提示条同步显示动作 |
| 无障碍 | UIA Name 完整；`StatusText` 标记 `LiveSetting=Polite`，状态变化触发 `LiveRegionChanged` 与 UIA Notification；错误聚焦可修复字段 |

### 键盘

| 按键 | 行为 |
| --- | --- |
| `Tab` / `Shift+Tab` | 移动焦点；首次 `Tab` 进入目录字段 |
| `Ctrl+O` | 浏览工作目录 |
| `F5` | 刷新文件列表 |
| `Ctrl+Enter` | 生成 DJI 素材 |
| `Esc` | 关闭对话框/命令面板；处理中取消（焦点不在输入框） |
| `Ctrl+1` / `Ctrl+2` | 视频入库 / 说明图标签页 |
| `Ctrl+K` | 命令面板 |
| `Ctrl+/` | 快捷键帮助 |
| `↑ / ↓` / `Home` / `End` | 列表或命令面板选择 |
| `Enter` | 执行选中命令 / 按钮 / 列表定位源文件；目录字段内重新扫描；编号字段内开始 |
| `Ctrl+C` | 复制选中行的 LRF 文件名 |

### 布局方案决策

密度目标与双列布局冲突，按要求比较两个方案：

- **A. 保留双列**：设置卡与列表同屏，首屏约 8–10 行；功能同时可见，但列表不是主画布。
- **B. 标签页（已采用）**：视频入库页把目录/编号/开始收成单行工具栏，列表独占剩余空间；说明图成为 `Ctrl+2` 可切换的步骤，并保留工具栏命令面板入口。

选择 **B**：首屏行数从约 4 提升到 17，说明图有标签、快捷键、命令面板三处入口，满足“隐藏但有可发现替代”的约束。

---

## 为什么是 C# / .NET + WPF

| 候选 | 结论 |
| --- | --- |
| **C# + .NET 10 + WPF** | ✅ 采用。Windows 原生编译、单文件分发、无 Python/Pillow 运行时；矢量渲染 / DPI / 无障碍成熟；`async/await` + BCL 处理复制、取消、原子写入 |
| Python + Tkinter（原版） | 需解释器与 Pillow；Tk 高 DPI 模糊；线程模型脆弱 |
| Electron / Tauri | 附带浏览器内核或 WebView，体积/内存与本地小工具不符 |
| C++ / Qt / Rust + egui | 表格、输入法、无障碍等 UI 细节成本过高 |

---

## 功能

- **视频入库**：扫描工作目录顶层 `.mp4`（不区分大小写，自动跳过本工具生成的 `..._D.MP4` 副本），按起始编号预览输出名；
  每个源文件复制为 `DJI_20250606195652_0001_D.MP4`，并把原片重命名为 `..._0001_D.LRF`。
- **安全预检**：目标已存在、目标与源文件重名、目标是同名目录时整批停止，绝不覆盖。
- **进度与取消**：逐文件进度、当前文件、百分比、已用时；取消后已完成文件完整，当前文件回滚；剩余文件按上次编号之后继续。
- **说明图**：每部番剧一张片头图，1200×675 PNG/JPG 92；可选番剧/季/日期；输出 `0000_<番剧名>_说明.<ext>`；原子写入、冲突确认、Esc 取消。
- **完整状态**：初始化 / 扫描 / 就绪 / 空 / 错误 / 确认 / 处理中 / 取消中 / 成功 / 部分失败 / 取消完成 / 图片完成 / 图片错误。

### 前后对比

| 之前 | 之后 |
| --- | --- |
| ![before main](docs/screens/before-main-100.png) | ![after main](docs/screens/after-main-100.png) |
| ![before empty](docs/screens/before-empty-100.png) | ![after empty](docs/screens/after-empty-100.png) |
| ![before processing](docs/screens/before-processing-100.png) | ![after processing](docs/screens/after-processing-100.png) |
| ![before confirm](docs/screens/before-confirm-dialog-100.png) | ![after confirm](docs/screens/after-confirm-dialog-100.png) |

更多证据：

| 场景 | 截图 |
| --- | --- |
| 焦点：目录字段（仅键盘） | ![focus folder](docs/screens/after-focus-folder.png) |
| 焦点：列表选中行 | ![focus list](docs/screens/after-focus-list.png) |
| 焦点：完成态按钮 | ![focus button](docs/screens/after-focus-button.png) |
| 命令面板 | ![palette](docs/screens/after-palette.png) |
| 命令面板空结果 | ![palette empty](docs/screens/after-palette-empty.png) |
| 快捷键帮助 | ![help](docs/screens/after-help.png) |
| 处理中 | ![processing](docs/screens/after-processing-100.png) |
| 空态 | ![empty](docs/screens/after-empty-100.png) |
| 错误态 | ![error](docs/screens/after-error-inline-100.png) |
| 危险确认 | ![danger](docs/screens/after-danger-dialog-100.png) |
| 父目录多部番剧 | ![multi ready](docs/screens/workflow/multi-ready-100.png) |
| 多部番剧说明图 | ![multi covers](docs/screens/workflow/multi-covers-100.png) |
| 每个子文件夹：说明图在素材前 | ![multi folder](docs/screens/workflow/multi-series-folder-100.png) |
| 说明图工作流 | ![annotation tab](docs/screens/after-image-tab-100.png) |
| 说明图 100/200/缩略图 | `docs/screens/annotation/annotation-100.png` / `annotation-200.png` / `annotation-thumbnail-160.png` |
| 输出目录（1 张说明图 + 20 组素材） | `docs/screens/annotation/output-folder-100.png` |
| 900×620 最小窗口（10 行） | ![min](docs/screens/after-main-min-900x620.png) |
| 150% 等效渲染 | ![150](docs/screens/after-main-150.png) |

---

## 目录结构

```text
MP4Converter/
├─ src/
│  ├─ Mp4Converter.Core/             # 命名、扫描、冲突、事务转换、图片渲染、配置（无 UI）
│  ├─ Mp4Converter.Interaction/      # UiState / UiStateMachine / UiCommandPolicy / FuzzyMatcher（无 WPF）
│  └─ Mp4Converter/                  # WPF 界面
│     ├─ Themes/Tokens.xaml          # 颜色 / 字号 / 间距 / 圆角 / 密度 token
│     ├─ Themes/Controls.xaml        # 控件模板、FocusVisualStyle、标签页、表格
│     ├─ MainWindow.xaml(.cs)        # 视频入库/说明图工作区、ICommand、RenderState、焦点
│     ├─ CommandPaletteWindow.xaml   # Ctrl+K 命令面板（焦点陷阱、模糊过滤）
│     ├─ MessageDialog.xaml(.cs)     # 统一对话框（焦点陷阱、回焦、危险确认）
│     └─ RelayCommand.cs / PaletteEntry.cs
├─ tests/
│  ├─ Mp4Converter.SelfTest/         # 21 项：17 原有 + 状态机/命令矩阵/模糊匹配
│  └─ Mp4Converter.UiSnapshot/       # 150% DPI 等效离屏渲染（仅测试）
├─ tools/                            # build / test / publish / make-icon
├─ docs/
│  ├─ interaction-spec.md            # 焦点地图 / 密度预算 / 状态机 / 键盘走查
│  ├─ design-system.md               # token、类型、状态矩阵、交互规则
│  └─ screens/
├─ publish/                          # 单文件 MP4转换器.exe
└─ README.md
```

---

## 快速开始

双击 `publish\MP4转换器.exe`。

**环境**：Windows 10（1809+）/ Windows 11 x64，以及 .NET 10 Desktop Runtime。
免运行时版本：`tools\publish.ps1 -SelfContained`。

### 使用流程

1. 选择或拖入包含 MP4 的工作目录（首次默认桌面），确认起始编号。
2. 在「待处理文件」中核对目标名称；`↑↓` 选行，`Enter` 定位源文件，`Ctrl+C` 复制 LRF 名。
3. `Ctrl+Enter` 开始处理，确认后执行；`Esc` 可取消。
4. `Ctrl+2` 进入「2 标注图」，填写标题/副标题与可选番剧/季/日期；勾选按当前列表生成，默认每部番剧一张片头说明图，文件以 `0000_` 排到 DJI 素材前。

### 转换规则

- 源文件：`<工作目录>/*.mp4`（仅顶层，忽略大小写），按名称排序。
- 编号 `N` 与第 `i` 个文件对应：
  - `DJI_20250606195652_{N+i:0000}_D.LRF`（原片重命名）
  - `DJI_20250606195652_{N+i:0000}_D.MP4`（副本）
- 编号超过四位不截断；目标冲突时整批停止。
- 取消/部分失败后，剩余文件从本次已用编号之后继续，避免与已有输出冲突。

### 说明图规则

- 固定 1200 × 675；默认 PNG，可选 JPG（质量 92）；首行主标题 64/600，其余行副标题 32/400；自动字号。
- 左侧 96px 边距 + 48 × 4 Accent 短线；1px 内边框；极轻石墨渐变背景。
- **每部番剧一张片头说明图**；命名 `0000_<番剧名>_说明.<ext>`；可选番剧/季/日期；可存入「说明图」子目录。
- 生成前预览；原子写入；已存在时确认；Esc 取消；不自动写相机。

---

## 构建、测试与发布

需要 [.NET 10 SDK](https://dotnet.microsoft.com/)（Windows）。

```powershell
# 构建
powershell -ExecutionPolicy Bypass -File tools\build.ps1

# 自测（21 项：17 原有 + 4 组交互逻辑）
powershell -ExecutionPolicy Bypass -File tools\test.ps1

# 材质能力矩阵（11 例；与 21 项核心自测分开）
powershell -ExecutionPolicy Bypass -File tools\material-test.ps1

# 说明图工作流（8 例）
powershell -ExecutionPolicy Bypass -File tools\image-workflow-test.ps1

# 材质探针（不修改系统设置）
powershell -ExecutionPolicy Bypass -File tools\material-probe.ps1

# 发布单文件 exe（依赖已安装的 .NET 10 Desktop Runtime）
powershell -ExecutionPolicy Bypass -File tools\publish.ps1

# 自包含单文件 exe
powershell -ExecutionPolicy Bypass -File tools\publish.ps1 -SelfContained
```

手动等价命令：

```powershell
dotnet build MP4Converter.slnx -c Release
dotnet exec tests\Mp4Converter.SelfTest\bin\Release\net10.0-windows\Mp4Converter.SelfTest.dll
dotnet publish src\Mp4Converter\Mp4Converter.csproj -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o publish
```

### 150% DPI 等效截图

```powershell
dotnet exec tests\Mp4Converter.UiSnapshot\bin\Release\net10.0-windows\Mp4Converter.UiSnapshot.dll \
  "<工作目录>" "docs\screens\after-main-150.png" "1.5"
```

---

## 实现与安全细节

- **纯状态机**：`UiStateMachine` 与 `UiCommandPolicy` 在 `Mp4Converter.Interaction`；UI 只订阅/触发事件并 `RenderState()`。
- **事务化转换**：临时副本 → 校验字节数 → 源改名 LRF → 临时副本落 MP4；任一步失败回滚并清理。
- **冲突检测**：目标已存在、目标与源重名、同名目录都拦截；路径按 Windows 大小写不敏感比较。
- **原子写入**：图片与设置使用同目录临时文件 + 原子替换。
- **UI 线程**：复制 / PNG 编码 / 保存后台执行；文字排版在 UI 线程（毫秒级）。
- **取消**：`CancellationToken` 贯穿复制流；当前文件回滚、已完成文件保持完整。
- **DPI / 窗口**：PerMonitorV2；`WM_GETMINMAXINFO` 修正无边框最大化；150% 等效渲染无裁切。
- **设置**：`%LOCALAPPDATA%\Mp4Converter\settings.json`。

---

## 验证记录

- `tools\test.ps1`：**21/21 通过**（17 项原有核心逻辑 + 状态机合法/非法转移、命令矩阵、模糊匹配）。
- `tools\material-test.ps1`：**11/11**（Win10/22000/22621、透明关闭、远程、高对比、省电、force solid、force mica 不支持回退、parse）。
- `tools\image-workflow-test.ps1`：**8/8**（片头说明命名/标题/数量、命名关联、E01/第01集、父目录两子文件夹扫描/各自编号、JPG、冲突、取消）。
- 状态机：覆盖扫描 / 确认 / 处理 / 取消 / 图片 / 完成转移，以及非法转移状态不变、UI 不变化。
- UI 自动化：键盘 Tab/焦点、列表选中与 Ctrl+C、Ctrl+K 面板/焦点陷阱/回焦、Esc 取消、确认/危险对话框、覆盖确认回焦。
- 密度实拍：1120×900 = **17 行**；900×620 = **10 行**；150% 等效渲染 17 行、无裁切。
- 焦点实拍：目录字段、列表行、完成态按钮、命令面板搜索框；鼠标点击字段无焦点环；任意时刻只有一个焦点环。
- 150% 因当前会话系统 DPI=96，使用 `tests/Mp4Converter.UiSnapshot` 对真实 MainWindow 做 1.5× 离屏渲染。

---

> 工作流规格、5 个待确认问题与相机导入边界：[docs/workflow-spec.md](docs/workflow-spec.md)。

## 已知限制与风险

- 当前会话为 96 DPI，125% / 150% / 200% 以等效渲染验证，未在真实高 DPI 会话截图。
- 本机 DWM 能接受 `DWMWA_SYSTEMBACKDROP_TYPE=38`，但不绘制 Mica；最终截图是纯色回退。代码保留 Mica 路径（标题栏透出、正文不透明），需在真实支持的 Win11 桌面上补验，绝不伪造。
- 单文件 exe 已实测可启动；`Start-Process -PassThru` 在本会话工具链下会挂起，直接 `&` 启动正常，记录的是后者。
- 焦点 200% 只有真实 100% 屏幕裁切（WPF adorner 不进入离屏 2×）；其余 7 组组件为真实 2× 渲染。
- Inter 仅用于 A/B 证据，不嵌入、不发布；原因是本机无法完成授权的字体子集化。
- 说明图生成在后台写盘；状态栏显示进度，Esc 可取消；已生成的张数保留。
- 批量字段（目录/编号）的校验错误使用红色边框 + 状态栏可行动文案；受 52px 工具栏预算限制，没有额外行内错误行。
- UIA `LiveSetting` 与 `LiveRegionChanged`/Notification 已实现；本会话未接入真实屏幕阅读器做人工听测。
- 命令面板按主屏工作区定位；多显示器下主窗口不在主屏时需后续按显示器定位。
- 默认发布依赖 .NET 10 Desktop Runtime；可用 `-SelfContained`。
- 仅 Windows / 仅深色主题 / 仅中文。
- 发布 exe 当前为**自签名 Authenticode**（不受系统信任）；正式分发需提供 PFX/EV 证书重签，见 [docs/release.md](docs/release.md)。
- 相机导入未实测：`camera-import=unverified`；不要写「已验证可导入」。
- 说明图 PNG/JPG 是否被相机相册识别未确认；默认 PNG 只为保守回退。

## 排障提示

- **双击没反应/缺运行时**：安装 .NET 10 Desktop Runtime，或执行 `tools\publish.ps1 -SelfContained`。
- **长路径失败**：建议把工作目录放到较短路径下。
- **中断后出现 `.xxx.copy.tmp`**：复制临时文件，可安全删除；源文件不会被删除，重跑即可。
- **需要手动回滚**：若看到 `DJI_..._D.LRF` 却没有对应 `.MP4`，把它重命名回源 `.mp4` 名称后重试。

