# main.dart 代码解析

## 概述

这个文件是 Sembast 数据库的 Web 环境示例代码，主要演示了如何在内存数据库中执行基本的记录操作。代码展示了添加记录和通过不同方式检索记录快照的完整流程。

## 代码结构分析

### 导入语句

```dart 1:4:sembast/example/web/main.dart
// basically same as the io runner but with extra output
import 'dart:async';

import 'package:sembast/sembast_memory.dart';
```

- `dart:async`：导入异步编程支持，因为数据库操作都是异步的
- `package:sembast/sembast_memory.dart`：导入 Sembast 内存数据库工厂

### 主函数实现

#### 数据库初始化

```dart 6:8:sembast/example/web/main.dart
Future main() async {
  final db = await databaseFactoryMemoryFs.openDatabase('record_demo.db');
  var store = intMapStoreFactory.store('my_store');
```

- 使用 `databaseFactoryMemoryFs.openDatabase()` 打开一个名为 `'record_demo.db'` 的内存数据库
- 创建一个名为 `'my_store'` 的整数映射存储器（intMapStore），用于存储键值对数据

#### 添加记录

```dart 10:10:sembast/example/web/main.dart
  var key = await store.add(db, {'name': 'ugly'});
```

- 使用 `store.add()` 方法向数据库添加一条记录
- 记录内容为 `{'name': 'ugly'}` - 一个包含 name 字段的 Map
- 方法返回新记录的自动生成的整数键（key）

#### 记录检索 - 第一种方法

```dart 11:13:sembast/example/web/main.dart
  var record =
      await (store.record(key).getSnapshot(db)
          as FutureOr<RecordSnapshot<int, Map<String, Object>>>);
```

- 使用 `store.record(key)` 获取特定键的记录引用
- 调用 `getSnapshot(db)` 获取记录的快照
- 进行类型转换以确保类型安全：`RecordSnapshot<int, Map<String, Object>>`

#### 记录检索 - 第二种方法

```dart 14:19:sembast/example/web/main.dart
  record =
      (await store.find(
            db,
            finder: Finder(filter: Filter.byKey(record.key)),
          )).first
          as RecordSnapshot<int, Map<String, Object>>;
```

- 使用 `store.find()` 方法通过查询方式获取记录
- 创建一个 `Finder` 对象，使用 `Filter.byKey(record.key)` 按键进行过滤
- 从结果列表中取第一个元素（`.first`）
- 同样进行类型转换确保类型安全

#### 输出结果

```dart 20:20:sembast/example/web/main.dart
  print(record);
```

- 打印最终获取的记录快照，展示记录的完整信息

## 核心概念说明

### 存储器（Store）

代码中使用的 `intMapStoreFactory.store('my_store')` 创建了一个整数映射存储器：

- **键类型**：`int`（自动生成的整数）
- **值类型**：`Map<String, Object>`（字符串键的动态类型值映射）
- **用途**：存储结构化数据记录

### 记录快照（RecordSnapshot）

`RecordSnapshot<int, Map<String, Object>>` 表示：

- **key**：记录的整数主键
- **value**：记录的数据内容（Map 类型）
- **ref**：记录引用，可用于后续操作

### 两种记录访问方式的对比

#### 直接访问（store.record(key).getSnapshot()）

- **优点**：直接、简单、高效
- **适用场景**：已知具体记录键的情况下
- **性能**：通常更快，因为直接通过键定位

#### 查询访问（store.find() + Finder）

- **优点**：灵活，支持复杂查询条件
- **适用场景**：需要基于条件过滤记录时
- **性能**：可能涉及索引扫描，取决于查询复杂度

## 代码执行流程

1. **初始化阶段**
   - 导入必要的包
   - 打开内存数据库连接
   - 创建数据存储器

2. **数据操作阶段**
   - 添加一条测试记录（包含 name: 'ugly'）
   - 获取新记录的自动生成键

3. **数据检索阶段**
   - 使用直接访问方式获取记录快照
   - 使用查询方式重新获取同一记录
   - 验证两种方式都能正确获取数据

4. **输出阶段**
   - 打印记录信息，展示操作结果

## 与 IO 示例的区别

根据代码注释 "basically same as the io runner but with extra output"，这个 Web 版本：

- 使用内存文件系统数据库（`databaseFactoryMemoryFs`）
- 包含额外的输出操作（打印记录）
- 适合在 Web 环境中运行和演示

相比 IO 版本，这个示例更注重展示不同的记录访问模式，而不是纯粹的性能或文件操作。

## 错误处理考虑

当前代码相对简单，但在生产环境中应考虑：

- 数据库打开失败的异常处理
- 记录添加失败的情况
- 查询无结果时的处理
- 类型转换失败的可能性

## 总结

这个示例代码展示了 Sembast 在 Web 环境中的基本用法，特别是：

- 内存数据库的初始化
- 记录的增删改查操作
- 不同记录访问方式的对比
- 类型安全的记录处理

通过这个简单的示例，可以理解 Sembast 作为 NoSQL 嵌入式数据库的基本工作原理和 API 使用方法。
