<div align="center">

# 🍅 NeonPomo

**接入 Google Gemini API 的莫奈美学原生 Android 智能番茄钟**

[![Release](https://img.shields.io/github/v/release/huztr/NeonPomo-?color=ff5a4e&style=flat-square)](https://github.com/huztr/NeonPomo-/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/huztr/NeonPomo-/releases)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Built with Gemini](https://img.shields.io/badge/Built%20with-Google%20Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

[下载最新安装包 (Releases)](https://github.com/huztr/NeonPomo-/releases/latest) · [反馈建议 (Issues)](https://github.com/huztr/NeonPomo-/issues)

</div>

---

## ✨ 项目简介

**NeonPomo** 是一款基于 Kotlin 与 Jetpack Compose（Material 3）打造的原生 Android 番茄钟应用。它将**经典番茄工作法**、**Google Gemini AI 任务规划与专注教练**、**本地专注音乐播放**以及**莫奈动态取色与自定义壁纸美学**融为一体，帮助你低阻力进入高效专注。

## 🚀 核心功能

- **⏱️ 智能番茄计时**：支持深度专注、短休息、长休息自动轮转（每 4 个番茄自动长休）与时长自定义，提供环形动态进度条、结束通知/提示音/震动提醒、今日统计以及 Gemini 专注贴士。
- **🤖 Gemini AI 自动制定任务 & 目标拆解**：
  - 结合目标描述或 5 种快捷场景预设、当前时段、可用时长（自动换算番茄预算）、精力状态及现有待办，自动生成带规划思路、优先级、分类标签与执行建议的番茄清单，支持预览微调或自动加入。
  - 支持将单个大目标一键拆解为 3~6 个可执行番茄子步骤。
- **💬 AI 专注教练**：支持感知当前计时状态与待办的多轮对话，内置开工建议、克服拖延、休息放松与基于当日数据的「今日复盘」。
- **🎵 本地专注音乐播放**：支持多选导入本地音频（MP3 / FLAC / M4A / WAV 等）或一键扫描手机媒体库批量添加，提供进度拖动、独立音量、列表循环 / 单曲循环 / 随机播放、番茄钟页迷你控制条，以及「开始专注自动播放 / 暂停或休息自动暂停」联动。
- **🎨 莫奈动态取色与自定义壁纸**：支持相册导入自定义壁纸并自动提取 5 组莫奈主色板（Android 8.0+ 通用），兼容 Android 12+ 系统动态取色与默认霓虹配色；支持调节壁纸遮罩浓度、毛玻璃模糊度与浅/深色外观。
- **🔒 本地隐私与灵活配置**：Gemini API Key、任务、音乐列表与专注记录仅保存在本机 DataStore；支持预设与自定义模型名称、可选自定义 API Base URL（代理/中转地址）与一键连通性测试。

## 📦 安装与快速上手

1. 前往 [**Releases 页面**](https://github.com/huztr/NeonPomo-/releases/latest) 下载最新的 `NeonPomo-v1.0.0-debug.apk` 并安装（支持 Android 8.0 及以上）。
2. （可选）打开应用进入 **设置 → Gemini API 配置**，填入从 Google AI Studio 获取的 `API Key`，按需配置模型或 Base URL 并点击 **测试连接**。
3. 在 **设置** 中选择喜欢的壁纸与莫奈主色，在 **音乐** 页添加本地音频，在 **任务** 页点击 **「AI 自动制定任务」** 即可开始专注！

## 🛠️ 技术栈与本地构建

- **核心技术**：Kotlin 2.0.21 · Jetpack Compose (Material 3) · Navigation Compose · DataStore Preferences · OkHttp · Coroutines · Android MediaPlayer
- **编译环境**：JDK 17+ · Android SDK API 35（`minSdk = 26`，`compileSdk = 35`，`targetSdk = 35`）

```bash
# 运行单元测试并构建 Debug APK
./gradlew testDebugUnitTest assembleDebug
```

## 🤖 开发声明

本项目的设计、代码编写、测试验证与文档整理工作均由 **Google Gemini** 完成。

## 👥 贡献者

- [@huztr](https://github.com/huztr) — 项目发起与产品规划
- **Google Gemini** (`gemini-code-assist[bot]`) — 架构设计、代码实现、测试与文档编写

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。
