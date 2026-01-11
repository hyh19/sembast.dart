# 第 01 章：简介

## Sembast 是什么？

Sembast 是专为单进程 IO 应用设计的 NoSQL 持久化存储数据库解决方案。它的名字来自于 **S**imple **Emb**edded **A**pplication **St**ore **d**ata**b**ase。

## 核心特性

### 1. 纯 Dart 实现

- 无需原生插件，100% Dart 代码
- 支持所有 Flutter 平台（iOS、Android、Web、MacOS、Windows、Linux）
- 统一的 API 接口，无平台差异

### 2. 单文件存储架构

```mermaid
flowchart TD
    A["应用启动"] --> B["加载数据库文件到内存"]
    B --> C["内存中操作数据"]
    C --> D["变更追加到文件"]
    D --> E["自动压缩优化"]
```

### 3. 高效的存储机制

- **延迟写入**：数据变更立即追加到文件末尾
- **自动压缩**：后台自动整理，消除重复记录
- **原子操作**：压缩过程通过临时文件+重命名保证数据一致性

### 4. 受多种技术启发

Sembast 的设计灵感来自于：

- **IndexedDB**：浏览器标准 NoSQL 数据库
- **DataStore**：Android Jetpack 数据存储
- **WebSQL**：浏览器 SQL 数据库（已废弃）
- **NeDB**：Node.js 嵌入式数据库
- **Lawndart**：Dart 持久化存储库

## 应用场景

### 适合使用 Sembast 的场景

- 📱 **移动应用**：本地数据存储和缓存
- 🖥️ **桌面应用**：配置存储和用户数据
- 🌐 **Flutter Web**：客户端数据持久化
- 🛠️ **工具应用**：项目配置和历史记录

### 不适合的场景

- 🔄 **高并发**：不支持多进程并发访问
- 📊 **复杂查询**：不适合需要复杂 JOIN 的关系型需求
- 📈 **大数据量**：单文件设计不适合 TB 级数据

## 生态系统

### 核心包

- **`sembast`**：核心数据库引擎
- **`sembast_web`**：Web 平台支持
- **`sembast_sqflite`**：基于 SQLite 的实现

### 扩展包

- **`sembast_sqflite`**：在 SQLite 上的 Sembast 实现
- 各种第三方工具和中间件

## 为什么选择 Sembast？

### 优势对比

| 特性 | Sembast | SQLite | SharedPreferences |
|------|---------|--------|------------------|
| 数据模型 | NoSQL 文档 | 关系型 | 键值对 |
| 文件大小 | 单文件 | 多文件 | 单文件 |
| 查询能力 | 丰富 | 强大 | 无 |
| 事务支持 | ✅ | ✅ | ❌ |
| 平台支持 | 全平台 | 有限 | 全平台 |
| 学习成本 | 低 | 高 | 极低 |

### 核心优势

1. **零配置**：开箱即用，无需数据库服务器
2. **类型安全**：Dart 强类型支持
3. **灵活存储**：支持复杂嵌套数据结构
4. **加密支持**：内置编解码器机制
5. **变更监听**：实时数据同步能力

## 基本概念

### 数据库 (Database)

- 单个文件存储单元
- 内存加载，文件持久化
- 支持多 Store 组织数据

### Store (存储)

- 数据集合，类似表格
- 支持不同键值类型
- 类型安全的数据访问

### Record (记录)

- 键值对数据单元
- 支持自动递增键
- 灵活的数据类型

### Transaction (事务)

- 原子性操作保证
- 多记录一致性更新
- 性能优化（批量写入）

## 快速预览

```dart
// 1. 打开数据库
final db = await databaseFactoryIo.openDatabase('my_app.db');

// 2. 创建 Store
final store = StoreRef<String, Map<String, dynamic>>.main();

// 3. 写入数据
await store.record('user_profile').put(db, {
  'name': '张三',
  'age': 25,
  'settings': {'theme': 'dark'}
});

// 4. 读取数据
final profile = await store.record('user_profile').get(db);
print('用户: ${profile?['name']}');
```

## 下一步

现在您已经了解了 Sembast 的基本概念，下一章我们将学习如何在项目中集成和使用 Sembast。

> 💡 **提示**：Sembast 特别适合需要灵活数据模型的 Flutter 应用，如果您的应用需要复杂的关系型数据，建议考虑其他解决方案。
