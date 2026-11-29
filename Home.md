# LemonLime-ng 用户手册

<img src="https://raw.githubusercontent.com/wiki/Seather-XS/LemonLime-ng/images/icon.png" align="right" width="96" />

[Project LemonLime](https://github.com/Project-LemonLime/Project_LemonLime) 的一个分支，面向 gengen 风格的比赛：在原有评测能力之上，补齐了**赛区**、**题面**与**一键打包**，并把比赛组织成“比赛 → 比赛日”的结构。

需要 **Qt 6.8 或更高版本**，主要在 Windows + MinGW 上开发和验证。

## 目录

| 章节 | 内容 |
| --- | --- |
| [历史](历史) | Lemon → LemonPlus → LemonLime → LemonLime-ng 的来龙去脉 |
| [开源与许可](开源与许可) | GPLv3 与自由软件的意志 |
| [安装](安装) | 版本兼容性、从源码构建、生成分发目录 |
| [设置](设置) | 常规设置、编译器设置与高级选项 |
| [比赛与比赛日](比赛与比赛日) | 新建比赛、比赛日、目录结构、比赛日设置 |
| [试题](试题) | 试题设置、自定义校验器、自动添加试题 |
| [测试点](测试点) | 输入输出、分值与限制、子任务依赖、批量添加 |
| [数据生成](数据生成) | `gen.cpp` / `sol.cpp`、生成选项、错解对拍 |
| [题面](题面) | Markdown 题面、模板、PDF 导出与预览 |
| [评测](评测) | 选手列表、评测详情、进度、CCF 规范、导出成绩 |
| [统计](统计) | 总览与按题统计、导出统计信息 |
| [导出](导出) | 选手目录 / 测试数据 / 选手代码 / 洛谷打包 |
| [命令行](命令行) | `--repair-day`、`--judge-day`、`--export-reports`、`--self-test` |
| [常见问题](常见问题) | 常见故障与排查方法 |

## 快速上手

Windows 上需要 Qt 6.8+、MinGW 与 Ninja。仓库根目录的 `build.ps1` 默认使用：

- Qt：`D:\Qt\6.8.3\mingw_64`
- MinGW：`D:\Qt\Tools\mingw1310_64\bin`
- CMake：`C:\mingw64\bin\cmake.exe`

路径不同时，用 `-QtDir`、`-ToolchainBin`、`-CmakeBin` 指定。

```powershell
.\build.cmd              # 构建到 build\，产物为 build\lemon.exe
.\build.cmd -NoLto       # 关闭 LTO，链接更快
.\build.cmd -Package     # 同时打包带 Qt 运行库的 zip，输出到 dist\
```

构建完成后运行 `build\lemon.exe`，然后：

1. 新建比赛（填写比赛标题、保存文件名、比赛目录）；
2. 新建比赛日（填写比赛日标题和目录名）；
3. 把数据放进 `problem/<题>/data/`，用「从 problem/ 添加试题」登记试题与测试点；
4. 切换到「选手」选项卡，点击「测试全部」开始评测。

更完整的分步说明见 [安装](安装) 与 [比赛与比赛日](比赛与比赛日)。

## 相关链接

- 源码仓库：<https://github.com/Seather-XS/LemonLime-ng>
- 构建说明：仓库根目录的 `BUILD.md`
- 上游项目：<https://github.com/Project-LemonLime/Project_LemonLime>
- 上游用户手册：<https://project-lemonlime.github.io/Project_LemonLime/>
