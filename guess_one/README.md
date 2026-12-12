# 班级抽签 · Guess One

教室管理系统（核心：随机抽取学生）。**Electron 外壳 + Python 后端 + Vite/React 前端** 三层架构，Windows 桌面应用，支持触摸屏与主题定制。

- 当前版本：**1.0.8**
- 安装包：`release/GuessOne-Setup-1.0.8.exe`（独立 NSIS 脚本生成；含许可证页、可自定义安装目录，安装时自动静默卸载旧版 electron-builder 安装程序；目录内含 `LICENSE.txt`）
- 主题制作：见 [docs/主题制作指南.md](docs/主题制作指南.md)
- 外部地址清单：见 [docs/外部地址清单.md](docs/外部地址清单.md)（应用会访问的全部远端地址、备用通道与测试用环境变量）

## 架构

```
┌─────────────────────────────────────────────────────────┐
│ 纯 Electron 外壳（Chromium 渲染，不依赖 WebView2 / pywebview）│
│  · 主窗口（无边框 + 应用内窗口按钮）/ 边缘页签 / 托盘        │
│  · 开机自启 / UAC 提权 / 开发者页窗口                       │
├──────────────────────────┬──────────────────────────────┤
│ Python 后端（独立进程）     │ 前端（Vite + React + TS 构建） │
│  · http.server + REST API │  · 使用窗口：抽取 + 记录        │
│  · SQLite 单文件库 (WAL)   │  · 数据窗口：学生/导入/日志/设置 │
│  · Win32：提权/自启/输入设备│  · 主题引擎 / 页签 / 过渡动画    │
└──────────────────────────┴──────────────────────────────┘
```

- **纯 Electron（1.0.7）**：所有窗口（主窗口 / 边缘页签 / 开发者页）均由 Electron `BrowserWindow` + Chromium 渲染，不使用系统 WebView2 运行时，也不依赖 `pywebview`；后端 exe 打包时显式排除 `webview` 模块。
- **通信**：前端 `fetch` 调用 `http://127.0.0.1:<随机端口>/api/*`，本机回环 + 一次性 Token（Set-Cookie 注入，兼容 CSP）双重限制。
- **数据目录**：`%APPDATA%\Wang\MyClass\Guess\one`
  - `myclass.db` — SQLite（WAL）
  - `logs\app.log`、`imports\`、`exports\`、`runtime.json`
- **升级不影响数据**：安装包只覆盖程序目录，数据始终留在 `%APPDATA%`。

## 统一数据结构

所有业务表共用：`id`(uuid) / `created_at` / `updated_at` / `deleted_at`(软删) / `extra`(JSON)。

| 表 | 用途 |
|---|---|
| `classes` | 班级 |
| `students` | 学生（学号/姓名/性别/小组/标签/权重/累计抽中/最近抽中） |
| `draw_sessions` / `draw_items` | 抽取批次与明细（保留姓名快照） |
| `settings` | 键值设置（JSON value） |
| `events` | 审计日志（操作、错误、更新、权限等） |

## 功能（1.0.8）

### 抽取
- **随机源**：WCCS（加权信用冷却取样器，[GitHub](https://github.com/Yuanyuan5510/WCCS) / `pip install wccs`）——加权采样 + 冷却去重 + 长期信用校正，同一次多抽不重复、连续两次不抽同一人。
- **三种模式**（在「使用」窗口直接切换）：
  - **均衡**：全体参与；抽中次数少者优先，并尽量避开最近刚抽中的同学；**内置“近期回避”**（45 分钟窗口，刚抽中者权重降到 0.25）。
  - **不放回**：奖池只含本轮未抽中的人；抽完自动重置并提示；切换模式即重置奖池。
  - **纯随机**：全体等概率。
- **权重**：学生权重 1–99，三种模式下都生效；均衡模式对“抽得少的人”最多放大 4 倍，保证权重仍是主导因素（99:1 时高权重约占 96%）。
- 一次抽 1/2/3/5 人；揭晓动画可选 **滚动 / 老虎机 / 翻牌 / 无动画**，时长 0.6–4s；撒花 + 提示音。
- **点击抽取结果或记录里的姓名** → 查看该学生信息并直接修改（姓名/学号/性别/小组/标签/权重/状态）。
- 快捷键：`Alt+Enter` 快速抽取，`Ctrl+Alt+G` 全局显示/隐藏主界面。

### 界面
- **四视图**：`使用`（抽取 + 记录）/ `数据`（学生 / 导入 / 批量制作）/ `更多`（设置 / 页签设置 / 日志 / 关于）/ `组件`（开发中），带切换过渡动画。
- **无边框窗口**：最小化 / 最大化 / 关闭为应用内纯图标按钮。
- **沉浸布局**：抽取舞台居中最大化（只影响抽取页，设置页仍可正常滚动与退出）。
- **屏幕边缘页签**：可拖动、磁吸左右屏幕边缘、展开/收回动画；样式支持 经典 / 胶囊 / 气泡；显示当前班级 + 一键抽取（不再显示轮次与在池人数）。
- **触摸优化**：
  - 判定：**有鼠标一律按非触摸**；无鼠标且检测到触摸点才进入触摸模式（也可手动“始终开启/关闭”）。
  - 触摸模式下**点击页签展开**，点/移到离页签较远的位置自动收起（20 秒无操作也会收起）。
  - 只扩大**命中区域**（伪元素外扩 7–8px），不改变按钮视觉尺寸。

### 数据
- **学生名单**：逐个增删改、权重与「参与抽取」状态；停用学生保留在名单中，可随时重新启用（学生总数与参与人数分开统计）。
- **批量导入**：粘贴/拖入 JSON，支持对象+班级、对象数组、字符串数组与中英文键名；合并 / 仅新增 / 覆盖三种策略。
- **学生批量制作工具（1.0.8 重做）**：名单库 = 创建名单 + 旧名单。
  - 步骤：① 初始化名单（学生数量、名单名称）→ ② 列表式生成学生名单（可直接填写，空白格留浅色提示）→ ③ 校验各列表必要数据并导入 / 导出 JSON。
  - 可选栏：**自动填充栏**（学号规则、自动分组规则；每份名单只能运行一次，除非清空名单，运行后规则生效）、**补充栏**（按规则增加指定数量学生）、**统一设置栏**（性别只能选男/女、小组、权重、标签）；每份名单可添加注释。
  - 保留「写入」与「预览去重」：批内重复标记、目标班级已有名单比对、仅新增 / 合并更新。
  - 名单库以班级名命名，显示状态（已导入 / 未导入 / 未完成，未完成不可导出 JSON），可删除、直接导出、继续编辑；离开页面默认保存退出，编辑页可保存退出 / 不保存退出。
  - 存储采用 SQL：`数据目录/drafts/index.db` 为旧名单统计系统，每份名单使用**独立的 SQLite 文件**；改动自动保存，关机 / 突然中断由安全退出机制 flush 落盘。

### 个性化
- 主题色、背景（默认 / 纯色 / 渐变 / 图片 + 遮罩）、抽取动画、页签样式、整体布局、自定义文字（应用名/副标题/抽取按钮/提示语）。
- 背景自动对比度：亮色背景自动切深色文字，深色背景用浅色文字；非法渐变/图片会回退默认背景而不是整页空白。
- **主题包**：导出/导入 `.json`，格式与制作方法见 [docs/主题制作指南.md](docs/主题制作指南.md)。

### 系统
- **托盘常驻**：关闭窗口 = 隐藏到托盘；菜单可抽取、开关页签（与页签实际状态同步）、打开数据目录、退出。
- **开机自启**：默认开启（`--hidden` 后台启动）。
- **权限自愈**：权限不足时弹窗引导 UAC 提权，确认后整个应用以管理员身份自动重启。
- **运行日志**：抽取、导入、班级/学生增删改、设置变更、更新、权限、异常全部写入 `events` 表；「数据 → 日志」可按级别/类别筛选，并**一键导出**为文本文件（`数据目录\exports`）。
- **自动更新（固定通道，不可手动切换；入口在「更多 → 关于」）**：
  - 版本：`https://raw.githubusercontent.com/Yuanyuan5510/My_Class/main/guess_one/version.txt`（主备多通道）
  - 安装包清单：`https://raw.githubusercontent.com/Yuanyuan5510/My_Class/main/guess_one/download.txt`
  - 校验值：`https://raw.githubusercontent.com/Yuanyuan5510/My_Class/main/guess_one/GuessOne-Setup-<版本>.exe.sha256`（每次打包生成同名校验文件）
  - 启动 6 秒后自动检查；发现新版本可选 **取消 / 后台更新 / 立即更新**，下载时显示进度与实时速度。
  - 后台更新：弹窗收起，进度显示在标题栏「组件」右侧图标上，完成后点击安装。
  - 下载通道（主备自动切换）：原版 `https://raw.githubusercontent.com/...`，国内加速 `https://gh.gh-proxy.cn/github/<完整 GitHub 链接>`，另有 v4 / v6.gh-proxy.org 备用节点。
  - 安装包下载完成后校验 SHA-256（读取版本专属 `.sha256` 文件）；不匹配会删除并提示重试，缺失校验文件时标注「未校验」。
  - 下载地址暂不可用时会给出明确提示（当前 download.txt 为占位地址）。
- **开发者页**：设置 → 关于 → 开发者，打开独立窗口播放 60 秒 3D 介绍动画（`about/` 目录，字体与样式全部本地化，离线可用；需点「开始播放」）。

### 实验性 Beta（已打包，默认关闭，需测试）

入口：**更多 → 实验性 Beta**。开关 `settings.betaAria3` 默认 `false`，参数存于 `settings.betaAria3Config`。

- **使用 aria3 作为下载器**：开启且依赖可用时，由 `aria3`（PyPI `aria3==0.1.1`，实测导入名 `aria3`，兼容旧称 `aget`）接管**全部远端拉取**：
  检查更新（`version.txt`）、安装包清单（`download.txt`）、更新说明（`update.md`）、校验文件（`<exe>.sha256`）、
  Action 提示（`action.json`）与更新安装包（多源 + 动态源优先级 + 断点续传）。
- **失败自动回退**：aria3 0.1.1 尚不成熟，任何异常都会回退到标准库 `urllib`，不中断原有更新流程；
  回退原因记录在 `/api/system/beta` 的 `lastError` 与页面「最近一次回退原因」。
- **需测试**：页面提供「运行测试」，可在**不开开关**的情况下只试跑一次（`POST /api/system/beta/test`），
  显示耗时、字节数、响应预览与失败原因，并写入 `beta.test` / `beta.error` 事件日志。
- **可调参数**：线程数（1–10）、分块大小（256KB–8MB）、超时（5–120s）、重试（0–10）、慢源阈值；
  后端 `aria3_bridge.config()` 统一钳制范围。
- **依赖**：`.venv/Scripts/python.exe -m pip install --index-url https://pypi.org/simple aria3`
  （传递依赖 `requests`、`tqdm`、`fastapi`、`uvicorn` 等，实际安装 18 个包；文档所说「只有 requests 和 tqdm」并不准确）。
  未安装时页面会显示「依赖未安装」，开关打开也不会生效。安装后需**重启后端/应用**（探测结果有缓存）。
- **服务进程适配**：aria3 的 `download()` 会在 `signal.signal(SIGINT, ...)` 里装 CLI 中断钩子，
  这在后端 HTTP 工作线程会报错；桥接层禁用实例级信号钩子，并传空进度回调避免 tqdm 输出。
- **实测发现（已修）**：aria3 按 HEAD 的 `Content-Length` 预分配文件；`raw.githubusercontent.com` 对
  `version.txt` 的 HEAD 报 25 字节、GET 实际只有 5 字节，文本尾部会留下 `\x00` 填充。
  桥接层已裁掉文本源的 NUL 填充（否则 `update.md` 乱码、`action.json` 解析失败）；
  安装包仍以 SHA-256 校验兜底，不匹配会删除并提示重试。
- **打包状态**：已随安装包交付。桥接层用 `__import__` 动态导入，PyInstaller 静态分析扫不到，
  故 `scripts/package.py` 用 `--collect-all aria3` + `--hidden-import requests/tqdm` 收集依赖与 dist-info；
  `requirements.txt` 中列为可选实验项 `aria3==0.1.1`。开关仍默认关闭，关闭时完全走标准下载器。
  `/api/system/update-info` 与检查更新结果会返回当前 `engine`（`aria3` / `urllib`）。
- 完整外部地址与通道见 [docs/外部地址清单.md](docs/外部地址清单.md)。

## 变更记录

### 1.0.8 打包增量（实验性 Beta）
- 「更多」新增「实验性 Beta」：aria3 多源下载器开关（默认关闭）、参数配置、依赖状态、覆盖范围/通道展示与一键试跑。
- 新增 `backend/core/aria3_bridge.py`，接通 `updater.py`（文本源 + 安装包）与 `actions.py`（action.json）；失败自动回退 urllib。
- 新增 `GET /api/system/beta` 与 `POST /api/system/beta/test`；`/api/system/update-info`、检查更新结果增加 `engine` 字段，更新弹窗显示实验性下载器。
- 文档：新增 [docs/外部地址清单.md](docs/外部地址清单.md)，README / 发行说明同步实验性 Beta 说明。

### 1.0.8
- 重做「学生批量制作工具」：创建名单 / 旧名单库、三步创建流程、列表式填写与空值提示、校验并导入 / 导出 JSON；保留「写入」与「预览去重」。
- 名单采用独立 SQL 存储：每份名单一个 SQLite 文件，`index.db` 提供旧名单统计系统（状态、完整度、重复数）。
- 新增自动填充栏（学号 / 分组规则，仅运行一次）、补充栏、统一设置栏、名单注释；离开页面默认保存退出，编辑页可保存退出 / 不保存退出。
- 新增安全退出机制：自动保存 + `sendBeacon` + Electron 关机/休眠/退出前 flush + 后端 WAL checkpoint；优化自主退出（托盘退出、更新安装、重启、提权）。
- 校验文件改为每次打包生成 `GuessOne-Setup-<版本>.exe.sha256` 并回读校验，不再生成根目录 `sha256.txt`。
- 下载通道增加 `https://gh.gh-proxy.cn/github/<完整 GitHub 链接>` 与 `raw.githubusercontent.com` 原版，保留 v4/v6 备用节点。

### 1.0.7
- 修复：取消「参与抽取」后总人数减少（1.0.6 末修复并入本版）。名单改为全量加载，学生总数与参与人数分开统计；停用学生保留在名单中，可在编辑弹窗里重新启用；抽取页分别显示参与人数 / 全班人数 / 停用人数。
- 新增「数据 → 学生批量制作工具」：粘贴名单或按学号规则批量生成，统一补齐性别/小组/权重/标签，实时预览去重后一键写入班级。
- 明确为**纯 Electron** 架构：移除 `.venv` 中残留的 `pywebview`，PyInstaller 显式 `--exclude-module webview/pywebview`，安装包不含 WebView2 运行时；更新架构图与 `package.json` 描述。
- 安装包升级为 1.0.7（NSIS + 许可证页 + 自动卸载旧 electron-builder 安装）。

### 1.0.6
- 安装包改为由独立 NSIS 脚本（`scripts/installer.nsi`）生成：MUI 向导含《非商业原版授权协议》许可页、可自定义安装目录、开始菜单/桌面快捷方式与标准卸载入口。
- 安装时自动枚举注册表，检测并静默卸载由 electron-builder 创建的旧版安装程序（按 DisplayName / 卸载器名匹配，兼容自定义安装目录），避免新旧共存。
- 开发/验收开关：`GUESS_SKIP_OLD_UNINSTALL=1` 跳过旧版卸载、`GUESS_DRY_RUN_OLD_UNINSTALL=1` 只检测不卸载、`GUESS_NO_SHORTCUTS=1` 不创建快捷方式。
- 引导升级为 8 步：新增抽取动画现场演示、数据导入说明、方向转场、进度条、聚光呼吸、逐条淡入与 ← → / Esc 键盘操作。
- 修复：「老虎机」动画抽取 1 人时姓名不显示（黑框里只剩蓝色光晕）。
- 修复：取消「参与抽取」后总人数减少。名单改为全量加载（含停用学生），`学生总数` 按全班统计、`参与抽取` 单独统计；停用学生保留在名单中可随时重新启用；抽取页分别显示参与人数 / 全班人数 / 停用人数，动画滚动与奖池仍只取参与者。

### 1.0.5
- 修复：页签关闭后再打开，面板内容被裁切（窗口已收窄但渲染层仍是展开态）。
- 修复：触摸屏无法拖动页签（改为按指针屏幕坐标移动窗口，不再依赖鼠标光标）。
- 修复：触摸屏点页签展开时，同一次点击误触「设置」按钮。
- 抽取随机源升级到 **WCCS 1.0.2**（官方源）。
- 调整：页签关闭菜单的「取消」改为「收起」，点击只收起面板、不关闭页签。
- 调整：窗口最小尺寸 980×570。
- 新增：页签面板透明度设置（50%–100%）。
- 新增：自动更新支持「取消 / 后台更新 / 立即更新」，显示进度与速度；后台下载收进标题栏图标；
  下载完成后校验 SHA-256（`sha256.txt`）。
- 调整：「自动更新」从设置页移到「关于」页。
- 暂停：远端 Action 提示（`action.json`）暂时禁用，代码保留。

### 1.0.4
- 导航改为「使用 / 数据 / 更多 / 组件」，设置、页签设置、日志、关于集中到「更多」。
- 新增页签设置（独立抽取模式、显示开关、样式）；页签「刷新」改为「设置」，关闭支持永久/暂时/取消。
- 抽取随机源切换为 WCCS：同一次多抽不重复、连续两次不抽同一人，权重仍然生效。
- 自动更新弹窗展示 `update.md` 说明；新增 `action.json` 提示（首次启动 / 打开设置 / 版本匹配）。
- 窗口大小与位置记忆（首次为最小尺寸），布局随窗口实时自适应。
- 新增首次启动引导、关于页更新日志与隐私声明、「组件」页占位。
- 详细说明见 [docs/发行说明.md](docs/发行说明.md)。

### 1.0.3
- 修复：自定义背景选「纯色」不生效（背景挂在 `background-image` 上，纯色改为同色渐变表达）。
- 修复：切到「渐变」/「图片」但尚未选择时报错 —— 渐变自动套用默认预设，图片直接弹出文件选择框。
- 修复：开启「沉浸」布局后设置页被垂直居中裁切、无法滚动退出 —— 沉浸只作用于抽取页。
- 修复：均衡模式下高权重被“抽得少优先”冲淡（99:1 仅 63%）→ 公平放大封顶 4 倍，现约 96%。
- 修复：抽取结果姓名不可点击 —— 结果与多人结果、历史记录均可点击查看/修改学生信息。
- 修复：触摸判定不可靠 —— 改为 Win32 设备探测（有鼠标即非触摸）。
- 修复：触摸界面把按钮整体放大 → 改为只扩大命中区域，视觉尺寸不变。
- 新增：触摸模式下点击页签展开、点击远处自动收起。
- 新增：视图/页面切换过渡动画。
- 新增：日志类别筛选与一键导出。
- 调整：设置页移除重复的“抽取模式”（已在使用窗口），补充权重说明。
- 调整：页签面板移除“在池人数/当前轮次”。
- 文档：新增《主题制作指南》，README 全面更新。

### 1.0.2
- 触摸屏优化、日志功能、管理员提权重启修复、历史记录清空。
- 无边框窗口 + 应用内窗口按钮；使用/数据双视图。
- 个性化：背景/主题色/抽取动画/页签样式/布局/自定义文字/主题包。
- 抽取算法重构（均衡 / 不放回 / 纯随机，取消有限奖池）。
- 自动更新（version.txt 检查）。
- 点击学生姓名查看/修改；性能与结构拆分（draw_engine / theme / updater 独立模块）。

### 1.0.1
- 修复页签悬停抖动（改为主进程光标轮询 + 防抖）。
- 展开/收回分步 `setBounds` 动画；页签可拖动并磁吸屏幕边缘。
- 修复页签 CSP 内联脚本报错（改 Cookie 鉴权）。
- 版本号单一来源 `backend/core/version.py`。

### 1.0.0
- 首个发布版本。

## 开发

```bash
npm run build:web                          # 构建前端到 frontend/dist
.venv\Scripts\python.exe backend\main.py   # 仅启动后端（浏览器可访问 API）
python tests\api_test.py                   # 后端端到端测试（84 项）
python tests\encoding_test.py              # .bat 编码回归测试
python scripts\seed_demo.py <数据目录>      # 灌演示数据
.venv\Scripts\python.exe -m pip install --index-url https://pypi.org/simple aria3   # 可选：实验性 Beta 下载器依赖
```

- 启动 Electron 前需清除 `ELECTRON_RUN_AS_NODE` / `NODE_OPTIONS`（`run.bat` 已处理）。
- 验收截图：`electron.exe . --screenshot=test.png`（主窗口 + 页签）；加 `GUESS_SHOT_DEV=1` 会同时验证页签样式联动与开发者页。

## 打包发布

```bat
scripts\package.bat                 rem 一键：前端 -> PyInstaller 后端 -> 免安装目录 -> NSIS 安装包
scripts\package.bat --backend       rem 只重建后端 exe
scripts\package.bat --setup         rem 只重建安装包（跳过前端/后端，需已有 build\py-dist）
scripts\package.bat --stage <目录>  rem 用已有免安装目录直接打 NSIS 包
```

- 产物：`release\GuessOne-Setup-<版本>.exe`（安装程序）与 `build\nsis-stage-N\win-unpacked`（免安装目录）。
- 每次打包会自动换用全新的 `nsis-stage-N` 目录：旧目录里的 `app.asar` 可能被系统句柄占用，electron-builder 清理已存在目录时会被本环境的 safe-delete 拦截。脚本会 best-effort 回收旧目录，删不掉的会在下次启动后继续尝试。
- 打包结构：`app.asar`（外壳）+ `resources\{frontend-dist, backend, assets, about}`（Python 读不了 asar，前端/后端/about 放外部）；`LICENSE.txt` 同时放在安装目录根与 `resources\`。
- 安装程序由 `scripts/installer.nsi` 用 `makensis.exe` 编译（需 NSIS 3，Unicode）；electron-builder 只负责生成免安装目录，不再生成 NSIS 安装包。
- 旧流程（electron-builder 自带 NSIS）仍保留：`python scripts\package.py --setup`，输出目录可用 `GUESS_RELEASE_DIR` 覆盖。
- 安装包未签名，首次运行 SmartScreen 会提示“未知发布者”，选择“更多信息 → 仍要运行”。
- 每次打包生成 `release/GuessOne-Setup-<版本>.exe.sha256`（`<hash>  <文件名>`），打包脚本会回读校验一次；旧的根目录 `sha256.txt` 不再生成（下载端仍兼容读取）。

## 发布新版本（自动更新）

1. 改版本号：`package.json` 与 `backend/core/version.py` 的 `APP_VERSION` 保持一致。
2. 打包，上传 `GuessOne-Setup-X.Y.Z.exe` 到可直链下载的位置。
3. 把 `release/GuessOne-Setup-X.Y.Z.exe` 与同名的 `.exe.sha256` 一起上传 / 提交到仓库。
4. 更新仓库里两个文本文件：
   - `guess_one/version.txt` → 新版本号（如 `1.0.8`）
   - `guess_one/download.txt` → 安装包直链（一行 http(s) 地址，GitHub Release 链接会自动尝试 gh.gh-proxy.cn 加速）
5. 已安装的客户端下次启动 6 秒后自动检查 → 自动下载（校验 SHA-256）→ 自动安装重启。

## 脚本编码约定（重要）

`scripts\*.bat` **只允许纯 ASCII + CRLF（无 BOM）**；所有中文提示交给 Python 打印（`backend/core/console.py` 会按控制台代码页输出）。`tests/encoding_test.py` 为此提供回归守卫。
