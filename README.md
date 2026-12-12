# My class
- 一个暂未开源的班级管理系统

这里存有编译版本与介绍

---

### 1.班级抽签 · Guess One

教室管理系统（当前核心：随机抽取学生）。**Electron + Python 后端 + Vite/React 前端** 三层架构。

### 技术栈
<!-- 技术栈图标（for-the-badge 风格） -->
![Electron](https://img.shields.io/badge/-Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![WCCS](https://img.shields.io/badge/-WCCS-37474F?style=for-the-badge)
![Aria3](https://img.shields.io/badge/-Aria3-FF6B35?style=for-the-badge)
![最后更新](https://img.shields.io/github/last-commit/{owner}/{repo}?style=for-the-badge&label=%E6%9C%80%E5%90%8E%E6%9B%B4%E6%96%B0&color=success)

- **通信**：前端经 `fetch` 调用 `http://127.0.0.1:<随机端口>/api/*`，本机回环 + 一次性 Token（Cookie 注入）双重限制。
- **数据目录**：`%APPDATA%\Wang\MyClass\Guess\one`（即 `C:\Users\<你>\AppData\Roaming\Wang\MyClass\Guess\one`）
  - `myclass.db` — SQLite（WAL 模式）
  - `logs\app.log`、`imports\`、`exports\`、`runtime.json`
  
### 更多
- 制作中