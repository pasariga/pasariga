# Gary Zhu · pasariga

[English](README.md)

计算机科学与技术本科生，关注日常效率工具和可复现的中文自然语言处理。

## 应用与下载

| 项目 | 简介 | 入口 |
| --- | --- | --- |
| [Token Monitor](https://github.com/pasariga/token-monitor) | 本地统计 Codex、Antigravity、Claude Code 和 Gemini CLI 的 Token 用量，按客户端、模型与时间筛选。**Rust · Win32 · SQLite** | [安装包](https://github.com/pasariga/token-monitor/releases/download/v1.2.0/TokenMonitor-1.2.0-win-x64-Setup.exe) · [便携版](https://github.com/pasariga/token-monitor/releases/download/v1.2.0/TokenMonitor-1.2.0-win-x64-Portable.zip) |
| [Snapline Windows 版](https://github.com/pasariga/snapline) | 把截图挂在桌面顶部的晾衣架上，支持拖拽、剪贴板捕获、标注和本地 OCR。Windows 版改进了呼出与自动收起。**C# · .NET · WPF** | [安装包](https://github.com/pasariga/snapline/releases/download/v1.6.2-windows.2/Snapline-1.6.2-windows.2-win-x64-Setup.exe) · [便携版](https://github.com/pasariga/snapline/releases/download/v1.6.2-windows.2/Snapline-1.6.2-windows.2-win-x64-Portable.exe) |
| [Dayline](https://github.com/pasariga/Dayline) | 鸿蒙计划与专注应用。把截止日期拆成任务，按每天的可用时间预览排期，记录专注时间。**ArkTS · HarmonyOS** | [产品介绍与截图](https://github.com/pasariga/Dayline/blob/main/README.zh-CN.md) |

## 研究项目

| 项目 | 简介 | 入口 |
| --- | --- | --- |
| [OpenEssayScore](https://github.com/pasariga/OpenEssayScore) | CPU 中文作文评分研究工具，原生 0–10 分，附可复现的合成数据示例。**Python · scikit-learn · TF-IDF · Ridge** | [运行示例](https://github.com/pasariga/OpenEssayScore/blob/main/docs/synthetic-quickstart.md) · [源码版本](https://github.com/pasariga/OpenEssayScore/releases/tag/v0.1.0-source) |
| [Power Grid Security](https://github.com/pasariga/power-grid-security/blob/main/README.zh-CN.md) | 电力通信安全与报文过滤平台。Vue 与 FastAPI 可视化管理界面，可重放 10 万条合成报文、查看异常告警，并比较三种自主实现的白名单算法在 14 组场景下的表现。附自动化测试和可复现基准。 | [下载 v1.0.0](https://github.com/pasariga/power-grid-security/releases/download/v1.0.0/power-grid-security-v1.0.0.zip) · [技术文档](https://github.com/pasariga/power-grid-security/blob/v1.0.0/docs/benchmarking.md) |

## 指南与练习

| 项目 | 简介 | 入口 |
| --- | --- | --- |
| [AWS Lightsail VPS 指南](https://github.com/pasariga/aws-lightsail-vps-guide) | 记录 Linux 实例配置、SSH 连接核验、systemd 服务运维与流量排查。**AWS Lightsail · Linux · OpenSSH** | [中文指南](https://github.com/pasariga/aws-lightsail-vps-guide/blob/main/README.zh-CN.md) |
| [IdeaProjects](https://github.com/pasariga/IdeaProjects) | Java 基础练习归档，涵盖面向对象、JDBC、Servlet、Spring Boot 和 MyBatis。 | [查看练习模块](https://github.com/pasariga/IdeaProjects/blob/main/README.zh-CN.md) |

## 运行截图

<a href="https://github.com/pasariga/Dayline/blob/main/README.zh-CN.md"><img width="350" src="https://raw.githubusercontent.com/pasariga/Dayline/main/assets/tablet-dashboard.jpg" alt="Dayline 鸿蒙平板界面"></a>
<a href="https://github.com/pasariga/snapline#readme"><img width="350" src="https://raw.githubusercontent.com/pasariga/snapline/main/docs/windows-shelf.jpg" alt="Snapline Windows 晾衣架"></a>
<a href="https://github.com/pasariga/token-monitor#readme"><img width="350" src="https://raw.githubusercontent.com/pasariga/token-monitor/main/docs/widget.png" alt="Token Monitor Windows 实际界面，使用合成数据"></a>
<a href="https://github.com/pasariga/power-grid-security/blob/main/README.zh-CN.md"><img width="350" src="https://raw.githubusercontent.com/pasariga/power-grid-security/v1.0.0/docs/images/01-overview.png" alt="合成报文回放后的电力通信安全态势总览"></a>

Snapline Windows 版继承 Mohammed Abu Jubara 及贡献者的 [Snapline](https://github.com/mohabujubara/snapline) 和 Alejandro Buján Pampín 的 [Tendedero](https://github.com/alejandrobujan/tendedero)。Token Monitor 的部分 Codex 与 Antigravity 解析逻辑源自 [TokenUsageInsights](https://github.com/doggy8088/TokenUsageInsights)。各仓库保留对应的署名和许可。Dayline 仓库用于展示公开产品资料。
