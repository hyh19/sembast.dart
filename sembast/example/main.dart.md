# main.dart 代码说明

## 概述

这是一个使用 Sembast 数据库的 Dart 示例程序，主要演示了基本的数据库操作流程。程序展示了如何创建数据库、添加记录、查询记录等核心功能。

## 导入依赖

```dart 2:5:sembast/example/main.dart
import 'dart:async';

import 'package:path/path.dart';
import 'package:sembast/sembast_io.dart';
```

程序导入了三个重要的包：

- `dart:async`：用于异步操作支持
- `package:path/path.dart`：提供跨平台路径操作功能
- `package:sembast/sembast_io.dart`：Sembast 的 IO 版本，用于文件系统数据库操作

## 主函数

```dart 7:11:sembast/example/main.dart
Future main() async {
  final db = await databaseFactoryIo.openDatabase(
    join('.dart_tool', 'sembast', 'example', 'record_demo.db'),
  );
  var store = intMapStoreFactory.store('my_store');
```

### 数据库初始化

程序首先使用 `databaseFactoryIo.openDatabase()` 打开一个基于文件系统的数据库。数据库文件路径通过 `join()` 函数构建，位于项目的 `.dart_tool/sembast/example/` 目录下，文件名为 `record_demo.db`。

### 存储创建

使用 `intMapStoreFactory.store('my_store')` 创建一个名为 `'my_store'` 的存储。这个存储使用整数作为键，存储 Map 类型的值。

## 记录操作

```dart 13:22:sembast/example/main.dart
  var key = await store.add(db, {'name': 'ugly'});
  var record =
      await (store.record(key).getSnapshot(db)
          as FutureOr<RecordSnapshot<int, Map<String, Object>>>);
  record =
      (await store.find(
            db,
            finder: Finder(filter: Filter.byKey(record.key)),
          )).first
          as RecordSnapshot<int, Map<String, Object>>;
```

### 添加记录

首先通过 `store.add()` 方法向存储中添加一个记录，数据为 `{'name': 'ugly'}`。这个方法会自动生成一个整数键并返回该键值。

### 记录查询

程序演示了两种获取记录的方法：

1. **直接通过键获取**：使用 `store.record(key).getSnapshot(db)` 根据已知的键直接获取记录快照
2. **通过查找器查询**：使用 `store.find()` 方法配合 `Finder(filter: Filter.byKey(record.key))` 进行查询

两种方法都返回 `RecordSnapshot<int, Map<String, Object>>` 类型的记录快照。

## 正则表达式查询

```dart 24:30:sembast/example/main.dart
  var records =
      (await (store.find(
            db,
            finder: Finder(filter: Filter.matches('name', '^ugly')),
          )
          as FutureOr<List<RecordSnapshot<int, Map<String, Object>>>>));
  print(records);
```

### 正则匹配查询

这段代码演示了使用正则表达式进行模糊查询的功能：

- 使用 `Filter.matches('name', '^ugly')` 创建一个过滤器
- 该过滤器会在 `name` 字段上匹配以 `'ugly'` 开头的字符串（`^ugly` 是正则表达式）
- 返回所有匹配的记录列表

## 输出结果

```dart 23:31:sembast/example/main.dart
  print(record);
  var records =
      (await (store.find(
            db,
            finder: Finder(filter: Filter.matches('name', '^ugly')),
          )
          as FutureOr<List<RecordSnapshot<int, Map<String, Object>>>>));
  print(records);
```

程序最后打印两个查询的结果：

- 单个记录的详细信息
- 正则匹配查询返回的记录列表

## 技术要点

### 异步操作

整个程序大量使用了 `async/await` 语法，体现了 Dart 中异步编程的现代实践。

### 类型转换

代码中多次使用了 `as` 关键字进行显式类型转换，确保类型安全性。

### 查询灵活性

通过 `Finder` 和各种 `Filter` 的组合，可以实现复杂的查询逻辑，包括精确匹配、范围查询、正则匹配等。

### 存储设计

使用整数键的 Map 存储 (`intMapStoreFactory`) 是 Sembast 中常见的存储类型，适合需要有序存储的场景。

这个示例很好地展示了 Sembast 数据库的基本使用方法，是学习 Sembast 数据库操作的良好起点。
