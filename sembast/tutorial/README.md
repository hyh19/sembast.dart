# Sembast 数据库详解

本文档是对 Sembast 数据库官方文档的详细中文解释，旨在帮助 Flutter/Dart 开发者深入理解和掌握这个强大的 NoSQL 嵌入式数据库。

## 目录结构

### 第 01 章：简介

[01-introduction.md](01-introduction.md) - Sembast 数据库概述、特点和基本概念

### 第 02 章：快速开始

[02-getting-started.md](02-getting-started.md) - 数据库打开、基本读写操作

### 第 03 章：存储和记录

[03-stores-and-records.md](03-stores-and-records.md) - Store 概念、记录操作和类型安全

### 第 04 章：高级特性

[04-advanced-features.md](04-advanced-features.md) - 事务、查询、自动递增

### 第 05 章：监听器和触发器

[05-listeners-and-triggers.md](05-listeners-and-triggers.md) - 变更监听和数据完整性

### 第 06 章：编解码器和安全

[06-codecs-and-security.md](06-codecs-and-security.md) - 数据编解码和加密支持

### 第 07 章：技术细节

[07-technical-details.md](07-technical-details.md) - 存储格式、支持类型和资源

## 适用对象

- **初学者**：了解 NoSQL 数据库的基本概念和 Flutter 数据存储解决方案
- **中级开发者**：掌握 Sembast 的核心 API 和最佳实践
- **高级开发者**：深入理解存储机制和性能优化

## 核心特性一览

- 🚀 纯 Dart 实现，支持所有 Flutter 平台
- 💾 单文件存储，内存加载，自动压缩
- 🔒 支持自定义编解码器和加密
- 📊 类 IndexedDB API 设计
- 🔄 事务支持和变更监听
- 🏗️ 强类型 Store API

## 快速导航

根据您的需求选择相应章节：

| 需求 | 推荐章节 |
|------|----------|
| 刚接触 Sembast | [01](01-introduction.md) → [02](02-getting-started.md) |
| 需要数据建模 | [03](03-stores-and-records.md) → [04](04-advanced-features.md) |
| 关注数据同步 | [05](05-listeners-and-triggers.md) |
| 考虑数据安全 | [06](06-codecs-and-security.md) |
| 性能优化 | [07](07-technical-details.md) |

## 相关资源

- [Sembast 官方文档](https://github.com/tekartik/sembast.dart)
- [在线演示](https://alextekartik.github.io/flutter_app_example/notepad_sembast/)
- [Flutter 示例应用](https://github.com/alextekartik/flutter_app_example/tree/master/notepad_sembast)

---

*本文档基于 Sembast v4.x 版本编写*
