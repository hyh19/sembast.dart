# Random 数据库操作示例

## 概述

这个示例程序演示了如何在 Sembast 数据库中执行随机写入操作。它创建了一个持续运行的循环，不断向数据库中的随机键写入当前时间戳，并偶尔重新打开数据库连接。

## 代码结构

### 导入语句

```dart 1:6:sembast/example/io/random.dart
import 'dart:async';
import 'dart:math';

import 'package:path/path.dart';
import 'package:sembast/sembast_io.dart';
import 'package:sembast/src/database_impl.dart';
```

程序导入了必要的包：

- `dart:async`：用于异步操作
- `dart:math`：用于随机数生成
- `package:path/path.dart`：用于路径操作
- `package:sembast/sembast_io.dart`：Sembast IO 数据库工厂
- `package:sembast/src/database_impl.dart`：数据库实现类（内部使用）

### 主函数

```dart 8:32:sembast/example/io/random.dart
Future main() async {
  var db = await databaseFactoryIo.openDatabase(
    join('example', 'io', 'test_out', 'random.db'),
  );
  var store = StoreRef<int, String>.main();
  // randomly write

  final keyCount = 50;
  final random = Random();
  while (true) {
    // Put on random key
    var future = store
        .record(random.nextInt(keyCount))
        .put(db, DateTime.now().toString());
    // randomly wait
    if (random.nextInt(100) == 0) {
      await future;
    }

    if (random.nextInt(1000) == 0) {
      print('reopening');
      db = await (db as SembastDatabase).reOpen();
    }
  }
}
```

## 功能详解

### 数据库初始化

```dart 9:12:sembast/example/io/random.dart
  var db = await databaseFactoryIo.openDatabase(
    join('example', 'io', 'test_out', 'random.db'),
  );
  var store = StoreRef<int, String>.main();
```

- 使用 `databaseFactoryIo` 打开一个 IO 数据库
- 数据库文件路径为 `example/io/test_out/random.db`
- 创建一个主存储区，键类型为 `int`，值类型为 `String`

### 随机写入逻辑

```dart 15:25:sembast/example/io/random.dart
  final keyCount = 50;
  final random = Random();
  while (true) {
    // Put on random key
    var future = store
        .record(random.nextInt(keyCount))
        .put(db, DateTime.now().toString());
    // randomly wait
    if (random.nextInt(100) == 0) {
      await future;
    }
```

- 定义了 50 个可能的键（0-49）
- 创建随机数生成器
- 无限循环执行写入操作：
  - 随机选择一个键（0-49 之间）
  - 将当前时间戳作为字符串写入该键
  - 有 1% 的概率等待写入操作完成

### 数据库重连机制

```dart 27:30:sembast/example/io/random.dart
    if (random.nextInt(1000) == 0) {
      print('reopening');
      db = await (db as SembastDatabase).reOpen();
    }
```

- 有 0.1% 的概率重新打开数据库连接
- 输出 "reopening" 日志信息
- 调用 `reOpen()` 方法重新建立数据库连接

## 设计目的

这个示例程序主要用于：

1. **压力测试**：模拟高频随机写入场景，测试数据库的稳定性和性能
2. **并发测试**：通过不等待大部分写入操作来模拟并发写入
3. **连接管理测试**：定期重新打开数据库连接，测试连接恢复机制
4. **演示异步操作**：展示如何在异步环境中处理数据库操作

## 运行注意事项

- 这是一个无限循环程序，需要手动终止
- 数据库文件会不断增长，因为每次写入都会更新时间戳
- 大部分写入操作不会等待完成，模拟高并发场景
- 重新打开数据库时会输出日志信息

## 相关概念

- **StoreRef**：存储区引用，用于定义键值类型
- **Record**：数据库记录，表示单个键值对
- **异步写入**：通过 Future 实现非阻塞写入
- **数据库重连**：通过 `reOpen()` 方法重新建立连接
