# 第 02 章：快速开始

## 环境准备

### 添加依赖

在 `pubspec.yaml` 中添加 Sembast 依赖：

```yaml
dependencies:
  sembast: ^3.7.0
  path_provider: ^2.1.3  # Flutter 路径获取
  path: ^1.9.0           # 路径操作
```

### 平台特定导入

```dart
// Flutter 项目
import 'package:sembast/sembast.dart';
import 'package:sembast/sembast_io.dart';        // 移动端/桌面
import 'package:sembast/sembast_web.dart';       // Web 平台

// Dart VM 项目
import 'package:sembast/sembast_io.dart';
```

## 打开数据库

### Flutter 应用

```dart
import 'package:path/path.dart';
import 'package:path_provider/path_provider.dart';
import 'package:sembast/sembast_io.dart';

Future<Database> openDatabase() async {
  // 获取应用文档目录
  final dir = await getApplicationDocumentsDirectory();

  // 确保目录存在
  await dir.create(recursive: true);

  // 构建数据库文件路径
  final dbPath = join(dir.path, 'my_database.db');

  // 打开数据库
  final db = await databaseFactoryIo.openDatabase(dbPath);

  return db;
}
```

**路径选择建议：**

| 目录类型 | 使用场景 | 获取方法 |
|----------|----------|----------|
| `getApplicationDocumentsDirectory()` | 用户数据 | 推荐使用 |
| `getApplicationSupportDirectory()` | 应用配置 | 辅助数据 |
| `getTemporaryDirectory()` | 临时缓存 | 非重要数据 |

### Dart VM 应用

```dart
import 'package:sembast/sembast_io.dart';

Future<Database> openDatabase() async {
  // 当前目录下的数据库文件
  const dbPath = 'sample.db';

  // 使用 IO 工厂打开数据库
  final db = await databaseFactoryIo.openDatabase(dbPath);

  return db;
}
```

### Web 平台

```dart
import 'package:sembast/sembast_web.dart';

Future<Database> openDatabase() async {
  // Web 平台使用 IndexedDB
  final db = await databaseFactoryWeb.openDatabase('my_database.db');
  return db;
}
```

## 基础读写操作

### 简单键值存储

```dart
// 获取主 Store（动态类型）
final store = StoreRef.main();

// 写入简单数据
await store.record('app_name').put(db, '我的应用');
await store.record('version').put(db, 1.0);
await store.record('is_dark_mode').put(db, true);

// 读取数据
final appName = await store.record('app_name').get(db) as String?;
final version = await store.record('version').get(db) as double?;
final isDarkMode = await store.record('is_dark_mode').get(db) as bool?;

// 删除记录
await store.record('version').delete(db);
```

### 复杂数据结构

```dart
// 存储用户配置
final config = {
  'theme': 'dark',
  'language': 'zh_CN',
  'notifications': {
    'push': true,
    'email': false,
    'sms': true
  },
  'favorites': ['music', 'sports', 'tech']
};

await store.record('user_config').put(db, config);

// 读取配置
final userConfig = await store.record('user_config').get(db) as Map?;
if (userConfig != null) {
  print('主题: ${userConfig['theme']}');
  print('推送通知: ${userConfig['notifications']['push']}');
}
```

## 数据类型支持

### 支持的基本类型

```dart
// 字符串
await store.record('name').put(db, '张三');

// 数字（int 和 double）
await store.record('age').put(db, 25);
await store.record('score').put(db, 95.5);

// 布尔值
await store.record('is_active').put(db, true);

// 空值（字段级别的 null）
await store.record('optional_field').put(db, null);
```

### 复杂数据类型

```dart
// 嵌套 Map
final user = {
  'profile': {
    'name': '李四',
    'age': 30,
    'address': {
      'city': '北京',
      'district': '朝阳区'
    }
  },
  'preferences': ['阅读', '音乐', '运动']
};

await store.record('user_001').put(db, user);

// 数组/List
final tags = ['flutter', 'dart', 'mobile', 'cross-platform'];
await store.record('tags').put(db, tags);
```

## 数据库生命周期

### 打开和关闭

```dart
void main() async {
  // 打开数据库
  final db = await openDatabase();

  try {
    // 执行数据库操作
    await performDatabaseOperations(db);
  } finally {
    // 关闭数据库
    await db.close();
  }
}
```

### 错误处理

```dart
Future<void> safeDatabaseOperation(Database db) async {
  try {
    await store.record('test').put(db, 'value');
    print('操作成功');
  } catch (e) {
    print('数据库操作失败: $e');

    // 处理特定错误
    if (e is DatabaseException) {
      switch (e.code) {
        case 'database_closed':
          print('数据库已关闭');
          break;
        case 'record_not_found':
          print('记录不存在');
          break;
        default:
          print('未知数据库错误');
      }
    }
  }
}
```

## 完整示例

```dart
import 'package:flutter/material.dart';
import 'package:path/path.dart';
import 'package:path_provider/path_provider.dart';
import 'package:sembast/sembast.dart';
import 'package:sembast/sembast_io.dart';

class DatabaseService {
  static Database? _db;
  static final StoreRef<String, dynamic> _store = StoreRef.main();

  static Future<Database> get database async {
    if (_db != null) return _db!;

    // 获取应用目录
    final dir = await getApplicationDocumentsDirectory();
    await dir.create(recursive: true);

    // 数据库路径
    final dbPath = join(dir.path, 'app_data.db');

    // 打开数据库
    _db = await databaseFactoryIo.openDatabase(dbPath);
    return _db!;
  }

  static Future<void> saveUserSettings(Map<String, dynamic> settings) async {
    final db = await database;
    await _store.record('user_settings').put(db, settings);
  }

  static Future<Map<String, dynamic>?> getUserSettings() async {
    final db = await database;
    return await _store.record('user_settings').get(db) as Map<String, dynamic>?;
  }

  static Future<void> close() async {
    await _db?.close();
    _db = null;
  }
}

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text('Sembast 示例')),
        body: Center(
          child: ElevatedButton(
            onPressed: () async {
              // 保存设置
              await DatabaseService.saveUserSettings({
                'theme': 'dark',
                'language': 'zh',
                'version': '1.0.0'
              });

              // 读取设置
              final settings = await DatabaseService.getUserSettings();
              print('用户设置: $settings');
            },
            child: Text('测试数据库'),
          ),
        ),
      ),
    );
  }
}
```

## 最佳实践

### 1. 数据库初始化

- 在应用启动时初始化数据库
- 使用单例模式管理数据库连接
- 正确处理异步初始化

### 2. 错误处理

- 始终使用 try-catch 包装数据库操作
- 处理数据库关闭等边界情况
- 提供用户友好的错误提示

### 3. 性能考虑

- 避免在 UI 线程执行大量数据库操作
- 使用事务批量处理多个操作
- 合理设计数据结构减少查询复杂度

## 下一步

掌握了基础操作后，让我们深入了解 Store 概念和类型安全的数据访问。第 03 章将详细介绍如何使用不同的 Store 类型来组织和访问数据。
