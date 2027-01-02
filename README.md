# PhotoCullRE

**低功耗桌面摄影工作流 · BC.12 Pilot 02**

[PhotoCull 总路线图](https://github.com/Hastin-moe/PhotoCull-Roadmap)将 PhotoCullRE 定位为面向整机 ≤ 140 W 笔记本的 macOS / Windows 产品，无独显为设计目标。功耗和 Windows 真机验证尚未完成。

同一次连拍中，最清晰的一帧可能恰好闭眼。RE 把技术分、连拍代表和摄影师的决定分开记录，让你能放大核对眼睛、比较表情、保留人工改星，再把确认过的结果带入 Capture One。

[C4 人工复评与推送流程图](docs/C4.md) · [试用指南](docs/TESTING.md) · [技术路线](docs/ROADMAP.md) · [修正记录](CHANGELOG.md) · [版本与附件](https://github.com/Hastin-moe/PhotoCullRE/releases)

## macOS Pilot 02 · 部分测试

从主程序打开 Capture One Link，先同步 RE 评分，勾选照片后点击 **复评与拣回**。可预览原分、调整名单或转手工。新版默认只向空白且可写的变体推送，真实目录写入和撤销仍待独立副本验证。

[本轮测试说明](docs/TESTING.md) · [保留的 Pilot 01](https://github.com/Hastin-moe/PhotoCullRE/releases/tag/bc.12-pilot.1)

## 当前可验证的流程

| 步骤 | 试用内容 | 边界 |
| --- | --- | --- |
| 导入 | 用照片副本建立索引，核对同名 RAW 与 JPEG 配对 | 不把报告或成品写回相机卡 |
| 筛选 | 按连拍组比较候选，检查对焦、曝光和神态 | 技术分用于排序，手动调整单独记录 |
| 复核 | 改星后重开报告，核对当前照片和评分 | 缺少有效预览时需人工复核 |
| 接力 | 从移动端导入 Schema 2，核实素材身份 | 单向导入，生成独立报告副本 |
| Capture One | 在 Mac 打开专用测试目录，核对 Link 显示的选区 | 首轮先只读，避免操作工作图库 |

首批应用面向 **macOS Apple Silicon**。Windows 仍待原生设备验证。编辑和导出已有原型，正式工作流安排在筛片与接力之后。源码未开源，仓库不授予开源许可。应用的可获取范围以 GitHub Releases 中可见的版本为准。

## 阅读顺序

- [摄影师的选片过程](docs/CONCEPT.md)用三帧人像解释人工判断和分组。
- [架构与数据流](docs/ARCHITECTURE.md)说明报告、文件身份、跨端接力、取消和写回保护。
- [验证记录](docs/ENGINEERING.md)列出千张负载、真实目录验证、历史编辑实验及其适用范围。
- [AI 评审设计](docs/REVIEW.md)比较五组案例，说明分歧如何处理、何时需要人工核对。
- [研发计划](docs/ROADMAP.md)区分待实测项目和拟新增功能。[补测表](docs/PENDING.csv)和[功能表](docs/FEATURES.csv)可下载跟踪。
- [测试与反馈](docs/TESTING.md)说明安装、复现、回退及隐私要求。

## 项目沿革

[项目发展记录](https://github.com/Hastin-moe/PhotoCull-Roadmap/blob/main/docs/zh-CN/04-chronicle-and-decisions.md)收录了系列产品的演进与架构决策。当前桌面原型由 GPT-6.3 Astra 主导。移动端、独立工作室版本及胶片冲印工具各自维护。
