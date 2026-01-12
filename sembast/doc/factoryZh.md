# Sembast 数据库工厂详解

## 概述

本文档深入分析了 Sembast 数据库中的工厂（Factory）概念，这是 Sembast 数据库的核心入口点。通过本文档，你将了解：

- 数据库工厂的基本概念和设计理念
- 不同类型的工厂实现及其适用场景
- 跨平台开发的工厂选择策略
- 实际代码示例和最佳实践

## 核心概念

### 什么是数据库工厂

数据库工厂是 Sembast 从 Java 世界借鉴的一个重要概念，它作为库的主要入口点，提供打开和删除数据库的核心功能。

```markdown 3:4:sembast/doc/factory.md
A factory is a concept I mainly got from the java world. It becomes the main entry point to the library, i.e. a
sembast `DatabaseFactory` allows you to open and delete a database.
```

**核心接口**：`DatabaseFactory` 提供了两个主要方法：

- `openDatabase(String path)` - 打开指定路径的数据库
- `deleteDatabase(String path)` - 删除指定路径的数据库

### 工厂模式的设计优势

工厂模式在 Sembast 中的应用带来了以下好处：

1. **平台抽象**：通过统一的接口屏蔽不同平台的实现差异
2. **依赖注入**：便于测试和模块化开发
3. **扩展性**：可以轻松添加新的存储后端
4. **配置灵活性**：根据应用需求选择合适的存储策略

## 工厂类型详解

Sembast 提供了多种工厂实现，每种都有其特定的用途和限制。

### 内存工厂（databaseFactoryMemory）

```markdown 9:9:sembast/doc/factory.md
By default sembast has a `databaseFactoryMemory` which does not persists data
```

**特点**：

- 数据存储在内存中，应用关闭后数据丢失
- 性能最快，适合单元测试和临时数据处理
- 线程安全，支持并发操作

**适用场景**：

- 单元测试
- 临时数据缓存
- 原型开发和调试

**示例代码**：

```dart
import 'package:sembast/sembast_memory.dart';

// 创建内存数据库工厂
final factory = databaseFactoryMemory;

// 打开内存数据库
final db = await factory.openDatabase('my_temp_db.db');

// 使用数据库...
await db.close();
```

### IO 工厂（databaseFactoryIo）

```markdown 9:12:sembast/doc/factory.md
and a basic `databaseFactoryIo`
implemented on top of a file system (mobile, desktop, DartVM)
using a basic json file implementation (which is not cross process safe, i.e. if 2 applications write on the same
database, you might loose data).
```

**特点**：

- 基于文件系统的 JSON 文件存储
- 支持移动端、桌面端和 Dart VM
- **非跨进程安全**：多个应用同时写入可能导致数据丢失

**适用场景**：

- 单进程应用
- 开发和测试环境
- 对并发要求不高的简单应用

**实际使用示例**：

```dart 8:10:sembast/example/main.dart
final db = await databaseFactoryIo.openDatabase(
  join('.dart_tool', 'sembast', 'example', 'record_demo.db'),
);
```

### Web 工厂（databaseFactoryWeb）

```markdown 14:15:sembast/doc/factory.md
Obviously this does not work with persistence on the web, so the package `sembast_web` exposes
`databaseFactoryWeb` that works on top of indexed_db and that is cross-tab safe.
```

**特点**：

- 基于 IndexedDB 实现
- 完全支持 Web 环境（包括 Flutter Web）
- **跨标签页安全**：多个标签页可以安全并发访问

**适用场景**：

- Flutter Web 应用
- 需要浏览器持久化存储的应用
- 多标签页协作的应用

### Sqflite 工厂（sembast_sqflite）

```markdown 17:18:sembast/doc/factory.md
On IO application (flutter web/mobile, DartVM), my recommendation is to use `sembast_sqflite`
which implements sembast on top of sqflite which is cross process safe (i.e. no corruption).
```

**特点**：

- 基于 Sqflite（SQLite）实现
- **完全跨进程安全**，不会出现数据损坏
- 性能优秀，支持复杂查询
- 支持事务和高级 SQL 功能

**适用场景**：

- 生产环境的移动/桌面应用
- 需要数据持久化和并发访问的应用
- 对数据完整性要求高的应用

## 平台选择策略

### 平台推荐矩阵

| 平台 | 推荐工厂 | 原因 |
|------|----------|------|
| Flutter Mobile (iOS/Android) | sembast_sqflite | 跨进程安全，性能优异 |
| Flutter Web | databaseFactoryWeb | 基于 IndexedDB，浏览器原生支持 |
| Flutter Desktop | sembast_sqflite | 充分利用 SQLite 性能 |
| Dart VM (服务器) | sembast_sqflite | 企业级数据存储需求 |
| 单元测试 | databaseFactoryMemory | 无副作用，执行快速 |

### 跨平台解决方案

```markdown 20:22:sembast/doc/factory.md
The flutter git project [tekartik_app_sembast](https://github.com/tekartik/app_flutter_utils.dart/tree/master/app_sembast)
proposes any opiniated implementation for a getting the proper factory on all platforms
using a `getDatabaseFactory()` exported method
```

推荐使用 `tekartik_app_sembast` 包提供的跨平台解决方案：

```dart
import 'package:tekartik_app_sembast/app_sembast.dart';

// 自动选择合适的工厂
final factory = await getDatabaseFactory();

// 使用统一的 API
final db = await factory.openDatabase('my_app.db');
```

这个方案会根据运行平台自动选择：

- Web 平台：使用 `databaseFactoryWeb`
- Mobile/Desktop 平台：使用 `sembast_sqflite`

## 架构设计图

以下流程图展示了 Sembast 工厂架构的设计理念：

```mermaid
flowchart TD
    A["应用层"] --> B["DatabaseFactory 接口"]
    B --> C["平台检测"]
    C --> D{"运行平台?"}
    D -->|"Web/Flutter Web"| E["databaseFactoryWeb<br/>IndexedDB"]
    D -->|"Mobile/Desktop"| F["sembast_sqflite<br/>SQLite"]
    D -->|"测试环境"| G["databaseFactoryMemory<br/>内存存储"]
    D -->|"简单 IO"| H["databaseFactoryIo<br/>JSON 文件"]

    E --> I["跨标签页安全"]
    F --> J["跨进程安全"]
    G --> K["无持久化"]
    H --> L["单进程安全"]

    classDef interface fill:#e1f5fe
    classDef web fill:#f3e5f5
    classDef native fill:#e8f5e8
    classDef memory fill:#fff3e0
    classDef basic fill:#fce4ec

    class B interface
    class E web
    class F native
    class G memory
    class H basic
```

## 实际应用示例

### Flutter 跨平台应用

```dart
import 'dart:io';
import 'package:path/path.dart';
import 'package:path_provider/path_provider.dart';

// 条件导入
import 'package:sembast/sembast.dart'
    if (dart.library.html) 'package:sembast_web/sembast_web.dart'
    if (dart.library.io) 'package:sembast/sembast_io.dart';

class DatabaseHelper {
  static DatabaseFactory get _factory {
    // 运行时平台检测
    if (Platform.isAndroid || Platform.isIOS) {
      // 移动端推荐使用 sqflite
      return null; // 这里应该导入 sembast_sqflite
    } else {
      // 其他平台使用基础 IO 工厂
      return databaseFactoryIo;
    }
  }

  static Future<String> _getDatabasePath(String dbName) async {
    if (Platform.isAndroid || Platform.isIOS) {
      final dir = await getApplicationDocumentsDirectory();
      return join(dir.path, dbName);
    } else {
      // 桌面端或其他路径
      return dbName;
    }
  }

  static Future<Database> openDatabase(String dbName) async {
    final path = await _getDatabasePath(dbName);
    return await _factory.openDatabase(path);
  }
}
```

### 单元测试配置

```dart
import 'package:sembast/sembast_memory.dart';
import 'package:test/test.dart';

void main() {
  DatabaseFactory factory;
  Database db;

  setUp(() async {
    // 测试使用内存工厂
    factory = databaseFactoryMemory;
    db = await factory.openDatabase('test.db');
  });

  tearDown(() async {
    await db.close();
  });

  test('测试数据存储', () async {
    final store = intMapStoreFactory.store('test_store');
    final key = await store.add(db, {'name': 'test'});
    expect(key, isNotNull);
  });
}
```

## 最佳实践

### 1. 工厂选择原则

- **生产环境**：优先选择跨进程安全的工厂（sembast_sqflite）
- **开发测试**：使用内存工厂提高效率
- **Web 应用**：必须使用 Web 工厂
- **简单应用**：IO 工厂可能满足基本需求

### 2. 路径管理

```markdown 23:24:sembast/doc/factory.md
The implementation is available as an example, you might decide for a different database location on the desktop using
`path_provider` package.
```

**移动端**：使用 `getApplicationDocumentsDirectory()`
**桌面端**：可以自定义路径，使用 `path_provider` 的 `getApplicationSupportDirectory()`
**服务器端**：使用绝对路径，确保权限正确

### 3. 错误处理

```dart
Future<Database> openDatabaseSafely(DatabaseFactory factory, String path) async {
  try {
    return await factory.openDatabase(path);
  } catch (e) {
    // 处理数据库打开失败的情况
    print('数据库打开失败: $e');
    rethrow;
  }
}
```

### 4. 资源管理

```dart
class DatabaseManager {
  Database? _db;
  DatabaseFactory? _factory;

  Future<Database> get database async {
    if (_db != null) return _db!;

    _factory ??= await getDatabaseFactory(); // 跨平台工厂
    _db = await _factory!.openDatabase('app.db');
    return _db!;
  }

  Future<void> close() async {
    await _db?.close();
    _db = null;
  }
}
```

## 常见问题解答

### Q: 为什么需要工厂模式？

**A**: 工厂模式提供了平台抽象层，让同一份代码可以在不同平台上运行。通过工厂接口，我们可以：

- 在 Web 上使用 IndexedDB
- 在移动端使用 SQLite
- 在测试中使用内存存储

### Q: IO 工厂为什么不跨进程安全？

**A**: IO 工厂使用简单的 JSON 文件追加写入方式。当多个进程同时写入时，会产生竞态条件，可能导致：

- 数据覆盖丢失
- 文件损坏
- 不一致的状态

### Q: 什么时候应该使用内存工厂？

**A**: 内存工厂适用于：

- 单元测试（避免文件系统副作用）
- 临时数据处理
- 缓存数据（应用生命周期内有效）
- 原型开发和快速验证

### Q: Sqflite 和 IO 工厂的主要区别？

**A**:

| 特性 | IO 工厂 | Sqflite 工厂 |
|------|---------|-------------|
| 存储方式 | JSON 文件 | SQLite 数据库 |
| 并发安全 | 单进程 | 跨进程安全 |
| 性能 | 中等 | 优秀 |
| 查询能力 | 基本 | 高级 SQL |
| 文件大小 | 较大（无压缩） | 较小（压缩存储） |

### Q: 如何处理数据库迁移？

**A**: 虽然工厂本身不处理迁移，但你可以在应用启动时检查版本并执行迁移：

```dart
Future<Database> openDatabaseWithMigration(DatabaseFactory factory, String path) async {
  final db = await factory.openDatabase(path);

  // 检查版本并迁移
  final version = await db.getVersion();
  if (version < 2) {
    // 执行迁移逻辑
    await migrateDatabaseV1ToV2(db);
    await db.setVersion(2);
  }

  return db;
}
```

## 总结

Sembast 的工厂模式为跨平台数据存储提供了优雅的解决方案：

**核心优势**：

- **平台抽象**：统一的 API，屏蔽平台差异
- **灵活配置**：根据需求选择合适的存储后端
- **测试友好**：内存工厂支持高效测试
- **生产就绪**：Sqflite 提供企业级数据存储

**选择建议**：

- 新项目推荐使用 `tekartik_app_sembast` 的跨平台解决方案
- 生产应用优先选择 `sembast_sqflite`
- Web 应用必须使用 `sembast_web`
- 测试场景使用内存工厂

通过合理选择和使用数据库工厂，你可以构建出性能优异、跨平台兼容的 Flutter 应用。
