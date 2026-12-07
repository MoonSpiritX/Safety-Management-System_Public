# 斜月安全管理系统

![License](https://img.shields.io/badge/license-MIT-green) ![Platform](https://img.shields.io/badge/platform-Windows%2010%2B-0078D6)

单机桌面版安全管理系统，面向**实体行业**（建筑、制造、生产等）企业的日常安全管理：安全巡查隐患记录与人员信息管理。数据全部保存在本机。

## 关于本仓库

本仓库是项目的**对外展示仓**，由内部主干按白名单生成：只提供面向使用者的文档、界面截图与部分代码示例文件，**不含可编译源码**，也不附带开发历史，因此不能独立编译，请配合官方安装包使用。

> **文档为简介版**：这里只保留必要信息，不随每次版本更新同步，个别细节可能落后于当前软件。若与主仓库文档或软件实际界面有出入，**以软件实际行为为准**。

## 功能一览

| 模块 | 说明 |
|---|---|
| 隐患管理 | 巡查隐患记录与追踪（类型/等级/责任单位/整改措施/期限/状态），每条记录最多 6 张照片（隐患 3 + 整改 3） |
| 人员管理 | 人员档案与证件照附件；**局域网录入**：手机扫码拍照，离线识别身份证自动填表 |
| 批量身份证识别 | 一张照片平铺多张身份证时自动切分并逐张识别，确认后批量写入指定单位与部门 |
| 图片查看与处理 | 内置看图器（全屏/缩放/旋转/翻转/幻灯片/EXIF信息查看）；方向转换与多种标注工具（矩形/圆形/直线/箭头/文字/马赛克） |
| 导入导出与统计 | 可基于用户使用的 Word/Excel 模板，智能匹配导出与导入；按月隐患/人员统计分析图表 |
| 手机原图传输 | 手机与电脑连接同一网络（含热点），可进行原图传输 |

完整操作说明见 [`docs/用户手册.md`](docs/用户手册.md)。

## 界面截图

> 截图中的项目、单位、责任人、证件号与局域网地址均为演示数据。

<p>
  <img src="docs/screenshots/01_main.png" width="420" alt="隐患管理 — 主界面" />
  <img src="docs/screenshots/02_personnel.png" width="420" alt="人员管理" />
</p>
<p>
  <img src="docs/screenshots/04_lan-entry-desktop.png" width="420" alt="局域网录入 — 电脑端二维码" />
  <img src="docs/screenshots/06_statistics.png" width="420" alt="月度统计分析" />
</p>
<p>
  <img src="docs/screenshots/03_lan-entry-phone.png" width="180" alt="局域网录入 — 手机端页面" />
</p>

## 技术栈

桌面端 **.NET 10 + WPF**，界面基于 **WPF-UI**（Fluent Design 风格），数据存储在本地数据库 **SQLite**，文字识别离线完成，内置自研图片查看器（独立版为“斜月图片查看器/MSpirit”），局域网录入由内置 Kestrel 提供，日志用 **Serilog**。

## 获取与安装

正式安装包通过以下平台提供，系统要求：Windows 10 1809（17763）及以上，64 位。
* Microsoft Store（微软应用商店）

## 文档

* [`docs/用户手册.md`](docs/用户手册.md) — 面向日常使用者的操作说明
* [`FAQ.md`](FAQ.md) — 常见问题
* [`docs/PRIVACY_POLICY.md`](docs/PRIVACY_POLICY.md) — 隐私政策（中英双语）
* [`CONTRIBUTING.md`](CONTRIBUTING.md) — 问题反馈方式与联系方式
* [`SECURITY.md`](SECURITY.md) — 安全问题报告流程

## 维护状态

本项目由作者 **一人独立开发与维护**（斜月Spirit），利用业余时间推进，因此更新**不定期**。

欢迎通过 [Issues](https://github.com/MoonSpiritX/Safety-Management-System_Public/issues) 提交 Bug 报告与功能建议。**现阶段不吸纳其他开发者，也暂不接受外部提交的 Pull Request**；如有具体改进想法，请先开 Issue 说明方案。

## 许可与品牌

本项目以 **MIT 许可证**发布，版权归 斜月Spirit 所有，全文见 [`LICENSE`](LICENSE)。可自由使用、修改与再分发（包括商业用途与闭源项目），再分发时需保留版权声明与许可文本。

「斜月Spirit」「MSpirit」「斜月安全管理系统」为本项目作者的名称与产品名称，标识与图标亦同。**MIT 许可仅授权代码本身，不包含这些名称、标识与图标的使用许可**，请勿用于暗示官方关联或背书。详见 [`NOTICE`](NOTICE)；第三方组件许可见 [`THIRD-PARTY-NOTICES`](THIRD-PARTY-NOTICES)。
