# 数据库导出工具 (export_db.dart)

## 功能概述

这是一个用于将 Sembast 数据库导出为 JSON 格式的命令行工具。该脚本读取指定的数据库文件，并将其完整内容以格式化的 JSON 形式输出到控制台。

## 依赖导入

```dart 1:6:sembast/example/io/export_db.dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:sembast/sembast_io.dart';
import 'package:sembast/utils/sembast_import_export.dart';
```

- **`dart:async`**: 提供异步编程支持，用于处理数据库操作的异步特性
- **`dart:convert`**: 包含 JSON 编码解码功能，用于格式化输出
- **`dart:io`**: 提供文件系统和标准输入输出访问，用于命令行参数处理和错误输出
- **`package:sembast/sembast_io.dart`**: Sembast 的 IO 实现，提供文件系统数据库工厂
- **`package:sembast/utils/sembast_import_export.dart`**: 导入导出工具包，包含 `exportDatabase` 函数

## 主函数实现

```dart 9:17:sembast/example/io/export_db.dart
/// Dump export of the database.
Future main(List<String> arguments) async {
  if (arguments.length != 1) {
    stderr.writeln('Missing single argument database path');
    exit(1);
  }
  var db = await databaseFactoryIo.openDatabase(arguments[0]);
  var map = await exportDatabase(db);
  print(const JsonEncoder.withIndent('  ').convert(map));
}
```

### 参数验证

```dart 10:13:sembast/example/io/export_db.dart
if (arguments.length != 1) {
  stderr.writeln('Missing single argument database path');
  exit(1);
}
```

脚本要求严格的一个命令行参数：数据库文件的路径。如果参数数量不正确，会输出错误信息到标准错误流并以退出码 1 终止程序。

### 数据库打开

```dart 14:14:sembast/example/io/export_db.dart
var db = await databaseFactoryIo.openDatabase(arguments[0]);
```

使用 `databaseFactoryIo` 打开指定路径的数据库文件。这个工厂专门用于文件系统上的数据库操作，返回一个 `Database` 实例。

### 数据库导出

```dart 15:15:sembast/example/io/export_db.dart
var map = await exportDatabase(db);
```

调用 `exportDatabase` 函数将数据库的完整内容导出为 Dart Map 对象。这个 Map 包含了数据库的所有 stores、records 以及元数据信息。

### JSON 输出

```dart 16:16:sembast/example/io/export_db.dart
print(const JsonEncoder.withIndent('  ').convert(map));
```

使用 `JsonEncoder.withIndent('  ')` 创建一个带缩进的 JSON 编码器，将导出的 Map 转换为格式化的 JSON 字符串并输出到控制台。缩进设置为两个空格，使输出更易读。

## 使用方法

### 基本用法

```bash
dart export_db.dart path/to/database.db
```

### 示例

假设有一个名为 `myapp.db` 的数据库文件：

```bash
dart export_db.dart myapp.db
```

### 输出示例

脚本会输出类似以下格式的 JSON：

```json
{
  "version": 1,
  "stores": {
    "my_store": {
      "1": {"name": "John", "age": 30},
      "2": {"name": "Jane", "age": 25}
    }
  }
}
```

## 错误处理

- **参数数量错误**：如果未提供数据库路径或提供了多个参数，脚本会显示错误信息并退出
- **文件不存在**：如果指定的数据库文件不存在，`openDatabase` 会抛出异常
- **权限问题**：如果没有读取数据库文件的权限，会抛出文件系统异常

## 应用场景

这个工具主要用于：

1. **数据库调试**：查看数据库的完整内容结构
2. **数据备份**：将数据库导出为可读的 JSON 格式
3. **数据迁移**：为数据库迁移准备数据
4. **开发测试**：在开发过程中检查数据库状态

## 注意事项

- 导出的 JSON 包含数据库的完整快照，包括所有 stores 和 records
- 大型数据库可能产生大量的 JSON 输出
- 输出格式是人类可读的，但不适合直接编辑
- 该工具是只读操作，不会修改原始数据库文件
