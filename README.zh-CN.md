# 戴森工坊 · DSP Workshop

[English](./README.md) | 简体中文

**戴森工坊（DSP Workshop）** 是一款面向《戴森球计划》（对齐游戏版本 **`0.10.35.29659`**）的浏览器端 3D 工厂与蓝图设计器 — 在线地址：**[https://dspws.net](https://dspws.net)**。

本仓库用于托管戴森工坊在线设计器的公开功能说明、交互设计文档以及社区问题反馈（Issues）。

## 在线体验与开源生态

- **在线设计器**：[https://dspws.net](https://dspws.net)
- **MIT 开源底层库**：
  - [`@dspws/blueprint`](https://github.com/dsp-workshop/blueprint) — 零依赖戴森球原生蓝图文本/二进制编解码、GZip、`MD5F` 与无解压头部重写库。
  - [`@dspws/catalog`](https://github.com/dsp-workshop/catalog) — 零依赖静态游戏数据目录（物品、预制体、配方、信号图标、音色、调色板与建造栏）。
  - [`@dspws/core`](https://github.com/dsp-workshop/core) — 工厂拓扑引擎、原版碰撞/规则/纬度诊断、二进制快照与无损蓝图投影。

## 文档导航

- **功能说明与快捷键指南**：[简体中文](./docs/features.zh-CN.md) · [English](./docs/features.md)
- **交互与体验设计文档**：[interaction-design.md](./docs/interaction-design.md)

## 问题反馈与功能建议

- [提交问题反馈（Bug Report）](https://github.com/dsp-workshop/website/issues/new?template=bug_report.yml) — 建议附上浏览器版本、截图以及可复现的 `BLUEPRINT:` 蓝图代码。
- [提交功能建议（Feature Request）](https://github.com/dsp-workshop/website/issues/new?template=feature_request.yml) — 描述您的产线设计场景与期望交互方式。
- 直接联系邮箱：[contact@dspws.net](mailto:contact@dspws.net)

## 版权声明

戴森工坊为独立第三方工具，《戴森球计划》名称及相关游戏数据与图标素材版权归**柚子猫工作室（Youthcat Studio）**所有。
