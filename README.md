# Blender 插件汉化合集

> 精选 Blender 插件的简体中文汉化版本合集

[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![Blender](https://img.shields.io/badge/Blender-5.3-orange?style=flat-square&logo=blender)](https://www.blender.org/)

---

## 📖 项目简介

**Blender 插件汉化合集** 是一个精选 Blender 插件的简体中文汉化版本集合。每个插件均提供原始版本和汉化版本，方便中文用户使用。所有插件均以 .zip 形式提供，可直接通过 Blender 的「安装插件」功能导入。

## 📦 插件列表

| 插件 | 版本 | 说明 | 原始版 | 汉化版 |
|------|------|------|--------|--------|
| [BlenderMCP](Blender-mcp_v2.3/) | v2.3 | 通过 MCP 协议连接 Claude AI，实现 AI 辅助 3D 建模 | ✅ `Blender-mcp.zip` | ✅ `Blender-mcp_ZH.zip` |
| [BlenderGIS](BlenderGIS_GIS数据文件导入_v2.2.15/) | v2.2.15 | GIS 数据文件导入 | ✅ `BlenderGIS.zip` | ✅ `BlenderGIS_ZH.zip` |
| [Blendkit](Blenderkit_3D素材库_v3.21.12.261213/) | v3.21.12 | 3D 素材库 | ✅ `Blenderkit.zip` | ✅ `Blenderkit_ZH.zip` |
| [Blosm](Blosm_真实地形数据_v2.9.0/) | v2.9.0 Pro | 真实地形数据 | ✅ `Blosm.zip` | ✅ `Blosm_ZH.zip` |
| [LoopTools](LoopTools_网格建模工具集_v4.7.7/) | v4.7.7 | 网格建模工具集，包含多种辅助建模工具 | ✅ `LoopTools.zip` | ✅ `LoopTools_ZH.zip` |
| [Quicksnap](Quicksnap_快速吸附_v1.5.1/) | v1.5.1 | 快速吸附 | ✅ `Quicksnap.zip` | ✅ `Quicksnap_ZH.zip` |
| [Step-importer](Step-importer_STEP文件导入_v1.2.1/) | v1.2.1 | STEP 文件导入 | ✅ `Step-importer.zip` | ✅ `Step-importer_ZH.zip` |
| [Super-io](Super-io_万能导入导出_v2.2.1/) | v2.2.1 | 万能导入导出 | ✅ `Super-io.zip` | ✅ `Super-io_ZH.zip` |

## 🗂 项目结构

```
Blender-plugin-to-ZH/
├── Blender-mcp_v2.3/
│   ├── Blender-mcp.zip
│   └── Blender-mcp_ZH.zip
├── BlenderGIS_GIS数据文件导入_v2.2.15/
│   ├── BlenderGIS.zip
│   └── BlenderGIS_ZH.zip
├── Blenderkit_3D素材库_v3.21.12.261213/
│   ├── Blenderkit.zip
│   └── Blenderkit_ZH.zip
├── Blosm_真实地形数据_v2.9.0/
│   ├── Blosm.zip
│   └── Blosm_ZH.zip
├── LoopTools_网格建模工具集_v4.7.7/
│   ├── LoopTools.zip
│   └── LoopTools_ZH.zip
├── Quicksnap_快速吸附_v1.5.1/
│   ├── Quicksnap.zip
│   └── Quicksnap_ZH.zip
├── Step-importer_STEP文件导入_v1.2.1/
│   ├── Step-importer.zip
│   └── Step-importer_ZH.zip
├── Super-io_万能导入导出_v2.2.1/
│   ├── Super-io.zip
│   └── Super-io_ZH.zip
├── LICENSE
└── README.md
```

## 🚀 安装方法

### 方法一：通过 Blender 界面安装（推荐）

1. 打开 Blender，进入 **编辑（Edit）→ 偏好设置（Preferences）→ 插件（Add-ons）**
2. 点击 **安装（Install...）** 按钮
3. 选择对应的 `.zip` 文件（原始版或汉化版）
4. 在插件列表中勾选启用该插件
5. 重启 Blender

### 方法二：手动复制

1. 解压 `.zip` 文件
2. 将解压后的文件夹复制到 Blender 的插件目录：
   - **Windows**: `%APPDATA%\Blender Foundation\Blender\<版本>\scripts\addons\`（传统插件）  
     或 `%APPDATA%\Blender Foundation\Blender\<版本>\extensions\user_default\`（扩展插件）
   - **macOS**: `~/Library/Application Support/Blender/<版本>/scripts/addons/`
   - **Linux**: `~/.config/blender/<版本>/scripts/addons/`
3. 重启 Blender，在插件列表中启用

### BlenderMCP 特殊说明

BlenderMCP 插件需要额外的 Python 环境配置，详见 [Blender-mcp 安装说明](Blender-mcp_v2.3/)。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建功能分支（`feature/描述`）
3. 提交更改
4. 推送到分支
5. 提交 Pull Request

## 📄 许可证

本项目基于 **MIT** 许可证分发。详见 [LICENSE](LICENSE) 文件。

> **注意**：各插件本身遵循其原始许可证，汉化版仅对界面文本进行翻译，不改变原始功能与许可证。
