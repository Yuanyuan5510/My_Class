# 班级抽签 Guess One · 发行说明

> 版本：**1.0.8**

---

### 实验性 Beta · aria3 下载器

- 「更多」新增「实验性 Beta」：aria3 多源下载器开关（默认关闭）、参数配置、依赖状态、覆盖范围/通道展示与一键试跑。
- 新增 `backend/core/aria3_bridge.py`，接通 `updater.py`（文本源 + 安装包）与 `actions.py`（action.json）；失败自动回退 urllib。
- 新增 `GET /api/system/beta` 与 `POST /api/system/beta/test`；`/api/system/update-info`、检查更新结果增加 `engine` 字段，更新弹窗显示实验性下载器。
- 文档：新增 [docs/外部地址清单.md](docs/外部地址清单.md)，README / 发行说明同步实验性 Beta 说明。
- 重做「学生批量制作工具」：创建名单 / 旧名单库、三步创建流程、列表式填写与空值提示、校验并导入 / 导出 JSON；保留「写入」与「预览去重」。
- 名单采用独立 SQL 存储：每份名单一个 SQLite 文件，`index.db` 提供旧名单统计系统（状态、完整度、重复数）。
- 新增自动填充栏（学号 / 分组规则，仅运行一次）、补充栏、统一设置栏、名单注释；离开页面默认保存退出，编辑页可保存退出 / 不保存退出。
- 新增安全退出机制：自动保存 + `sendBeacon` + Electron 关机/休眠/退出前 flush + 后端 WAL checkpoint；优化自主退出（托盘退出、更新安装、重启、提权）。
- 校验文件改为每次打包生成 `GuessOne-Setup-<版本>.exe.sha256` 并回读校验，不再生成根目录 `sha256.txt`。
- 下载通道增加 `https://gh.gh-proxy.cn/github/<完整 GitHub 链接>` 与 `raw.githubusercontent.com` 原版，保留 v4/v6 备用节点。
- 修复：取消「参与抽取」后总人数减少（1.0.6 末修复并入本版）。名单改为全量加载，学生总数与参与人数分开统计；停用学生保留在名单中，可在编辑弹窗里重新启用；抽取页分别显示参与人数 / 全班人数 / 停用人数。
- 新增「数据 → 学生批量制作工具」：粘贴名单或按学号规则批量生成，统一补齐性别/小组/权重/标签，实时预览去重后一键写入班级。
- 明确为**纯 Electron** 架构：移除 `.venv` 中残留的 `pywebview`，PyInstaller 显式 `--exclude-module webview/pywebview`，安装包不含 WebView2 运行时；更新架构图与 `package.json` 描述。
- 安装包升级为 1.0.7（NSIS + 许可证页 + 自动卸载旧 electron-builder 安装）。