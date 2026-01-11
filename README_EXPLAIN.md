# Sembast 数据库详解

## 概述

Sembast 是一个专为 Dart VM 和 Flutter 设计的 NoSQL 嵌入式文件系统文档数据库，提供了强大的数据持久化解决方案。本文将深入解析 Sembast 的核心概念、架构设计、使用方法以及在 Flutter 开发中的实际应用场景。

## 核心概念解析

### 1. Sembast 的定位与特色

Sembast（Simple Embedded Application Store database）是一个轻量级的 NoSQL 数据库解决方案，它具有以下核心特性：

- **纯 Dart 实现**：无需原生插件，在所有 Flutter 支持的平台上都能运行
- **单文件存储**：每个数据库对应一个文件，简化了数据管理
- **内存映射**：数据库文件在打开时完全加载到内存中，提供高速访问
- **增量写入**：采用追加写入策略，定期进行文件压缩优化
- **事务支持**：提供 ACID 事务保证数据一致性
- **加密支持**：通过自定义编解码器实现数据加密

### 2. 数据库架构设计

```mermaid
graph TB
    A["应用程序"] --> B["Database Factory<br>数据库工厂"]
    B --> C["Database<br>数据库实例"]
    C --> D["Store<br>数据存储"]
    D --> E["Record<br>数据记录"]

    F["文件系统"] --> G["单个数据库文件<br>(.db)"]
    G --> H["JSON 格式存储<br>每行一个记录"]
```

### 3. 核心组件关系

Sembast 的核心组件构成了一个清晰的分层架构：

- **Database Factory（数据库工厂）**：负责创建和管理数据库实例
- **Database（数据库）**：代表单个数据库文件，提供事务和存储管理
- **Store（存储）**：类似于传统数据库中的表，用于组织相关数据
- **Record（记录）**：单个数据条目，由键值对组成

## 数据库操作详解

### 1. 数据库创建与打开

#### Flutter 环境下的数据库初始化

```dart
import 'package:path/path.dart';
import 'package:path_provider/path_provider.dart';
import 'package:sembast/sembast_io.dart';

// 获取应用文档目录
final dir = await getApplicationDocumentsDirectory();
// 确保目录存在
await dir.create(recursive: true);
// 构建数据库路径
final dbPath = join(dir.path, 'my_database.db');
// 打开数据库
final db = await databaseFactoryIo.openDatabase(dbPath);
```

**代码解析**：

- 使用 `path_provider` 获取安全的应用数据存储位置
- `databaseFactoryIo` 是基于文件系统的数据库工厂
- 数据库文件路径可以是绝对路径或相对路径

#### Dart VM 环境下的使用

```dart
// 文件路径指向当前目录下的文件
String dbPath = 'sample.db';
DatabaseFactory dbFactory = databaseFactoryIo;

// 使用数据库工厂打开数据库
Database db = await dbFactory.openDatabase(dbPath);
```

### 2. 数据读写操作

#### 基础的键值存储

```dart
// 创建动态类型的主存储
var store = StoreRef.main();

// 存储简单值或映射
await store.record('title').put(db, '简单应用');
await store.record('version').put(db, 10);
await store.record('settings').put(db, {'offline': true});

// 读取值
var title = await store.record('title').get(db) as String;
var version = await store.record('version').get(db) as int;
var settings = await store.record('settings').get(db) as Map;

// 删除记录
await store.record('version').delete(db);
```

**关键要点**：

- `StoreRef.main()` 创建主存储，用于存放全局配置或单例数据
- 键可以是 `int` 或 `String` 类型
- 值可以是任何可 JSON 序列化的对象

#### 类型安全的存储操作

```dart
// 使用类型安全的主存储，键和值都是字符串
var store = StoreRef<String, String>.main();

// 写入数据
await store.record('username').put(db, 'my_username');
await store.record('url').put(db, 'my_url');

// 读取数据
var url = await store.record('url').get(db);
var username = await store.record('username').get(db);
```

**优势分析**：

- 利用 Dart 的强类型系统减少运行时错误
- 编译时类型检查提供更好的开发体验
- 自动推断返回类型，无需手动类型转换

### 3. 存储（Store）管理

#### 实体数据存储

```dart
// 使用动物存储，记录为 Map 类型，键为 int
var store = intMapStoreFactory.store('animals');

// 在事务中存储对象
await db.transaction((txn) async {
  await store.add(txn, {'name': 'fish'});
  await store.add(txn, {'name': 'cat'});

  // 可以指定键
  await store.record(10).put(txn, {'name': 'dog'});
});
```

#### 字段访问语法

```dart
var store = intMapStoreFactory.store();
var key = await store.add(db, {
  'path': {'sub': 'my_value'},
  'with.dots': 'my_other_value'
});

var record = await store.record(key).getSnapshot(db);
// 使用点号访问嵌套字段
var value = record['path.sub']; // 'my_value'
// 转义带点的字段名
var value2 = record[FieldKey.escape('with.dots')]; // 'my_other_value'
```

### 4. 事务机制

事务是 Sembast 数据一致性的核心保障：

```dart
await db.transaction((txn) async {
  await store.add(txn, 'value1');
  await store.add(txn, 'value2');
  // 如果此处抛出异常，整个事务会回滚
});
```

**事务特性**：

- **原子性**：事务内的所有操作要么全部成功，要么全部失败
- **一致性**：事务完成后数据库处于一致状态
- **隔离性**：事务之间相互隔离
- **持久性**：事务提交后数据永久保存

**重要注意事项**：

- 事务中不能使用外部的 Database 或 Store 对象
- 事务失败时会自动回滚，无需手动处理
- 事务执行期间文件锁定，确保数据安全

### 5. 数据查询机制

Sembast 提供了强大的查询功能，支持过滤和排序：

```dart
// 使用动物存储
var store = intMapStoreFactory.store('animals');

// 存储测试数据
await db.transaction((txn) async {
  await store.add(txn, {'name': 'fish'});
  await store.add(txn, {'name': 'cat'});
  await store.add(txn, {'name': 'dog'});
});

// 查找名字按字母顺序大于 'cat' 的动物
var finder = Finder(
    filter: Filter.greaterThan('name', 'cat'),
    sortOrders: [SortOrder('name')]);
var records = await store.find(db, finder: finder);

// 结果：['dog', 'fish']
expect(records.length, 2);
expect(records[0]['name'], 'dog');
expect(records[1]['name'], 'fish');
```

**查询能力**：

- 支持多种过滤条件（等于、大于、小于、包含等）
- 支持多字段排序
- 支持分页查询
- 支持复合查询条件

## 高级特性

### 1. 数据监听

类似 Firestore，Sembast 支持异步监听数据变化：

```dart
// 监听记录变化
var subscription = store.record(key).onSnapshot(db).listen((snapshot) {
  print('记录变化: ${snapshot?.value}');
});

// 监听查询结果变化
var querySubscription = store.query().onSnapshots(db).listen((snapshots) {
  print('查询结果变化: ${snapshots.length} 条记录');
});
```

### 2. 数据加密

通过自定义编解码器实现数据加密：

```dart
// 使用加密编解码器初始化
var codec = getEncryptSembastCodec(password: '[your_user_password]');

// 使用编解码器打开数据库
Database db = await factory.openDatabase(dbPath, codec: codec);
```

### 3. 自动递增键

```dart
var store = StoreRef<int, String>.main();
// 自动递增是内置功能
var key1 = await store.add(db, 'value1');
var key2 = await store.add(db, 'value2');
// key1 = 1, key2 = 2...
```

## 数据存储格式

Sembast 使用文本文件存储数据，每行一个 JSON 记录：

```json
{"sembast":1,"version":1,"stores":[{"name":"main","keys":[1,2],"count":2}]}
{"key":1,"value":"value1"}
{"key":2,"value":"value2"}
```

**存储特性**：

- 第一行是数据库元信息
- 后续行是数据记录
- 支持惰性追加写入
- 定期自动压缩以优化性能

## Flutter 应用实践

### 1. 状态管理集成

Sembast 可以作为 Flutter 状态管理的持久化层：

```dart
class AppDatabase {
  static final AppDatabase _instance = AppDatabase._internal();
  Database? _db;

  factory AppDatabase() => _instance;

  AppDatabase._internal();

  Future<Database> get database async {
    if (_db != null) return _db!;
    _db = await _initDatabase();
    return _db!;
  }

  Future<Database> _initDatabase() async {
    final dir = await getApplicationDocumentsDirectory();
    final dbPath = join(dir.path, 'app.db');
    return await databaseFactoryIo.openDatabase(dbPath);
  }
}
```

### 2. 用户偏好设置存储

```dart
class PreferencesService {
  final StoreRef<String, dynamic> _store = StoreRef<String, dynamic>.main();
  final Database _db;

  PreferencesService(this._db);

  Future<void> setThemeMode(ThemeMode mode) async {
    await _store.record('theme_mode').put(_db, mode.name);
  }

  Future<ThemeMode> getThemeMode() async {
    final modeName = await _store.record('theme_mode').get(_db) as String?;
    return ThemeMode.values.firstWhere(
      (mode) => mode.name == modeName,
      orElse: () => ThemeMode.system,
    );
  }
}
```

### 3. 缓存机制实现

```dart
class CacheService {
  final StoreRef<String, Map<String, dynamic>> _cacheStore;

  CacheService(Database db)
      : _cacheStore = StoreRef<String, Map<String, dynamic>>.main(db);

  Future<void> setCache(String key, dynamic data, {Duration? expiry}) async {
    final cacheEntry = {
      'data': data,
      'timestamp': DateTime.now().millisecondsSinceEpoch,
      'expiry': expiry?.inMilliseconds,
    };
    await _cacheStore.record(key).put(_cacheStore.db, cacheEntry);
  }

  Future<T?> getCache<T>(String key) async {
    final entry = await _cacheStore.record(key).get(_cacheStore.db);
    if (entry == null) return null;

    final expiry = entry['expiry'] as int?;
    if (expiry != null) {
      final now = DateTime.now().millisecondsSinceEpoch;
      final timestamp = entry['timestamp'] as int;
      if (now - timestamp > expiry) {
        await _cacheStore.record(key).delete(_cacheStore.db);
        return null;
      }
    }

    return entry['data'] as T;
  }
}
```

## 性能优化建议

### 1. 事务优化

- 将多个相关操作放入单个事务中
- 避免在事务中执行耗时操作
- 合理控制事务大小

### 2. 查询优化

- 使用适当的索引（通过排序字段）
- 限制查询结果数量
- 缓存频繁查询的结果

### 3. 内存管理

- 及时关闭不再使用的数据库连接
- 定期清理过期缓存数据
- 监控数据库文件大小，适时进行压缩

## 常见问题解答

**Q: Sembast 与 SQLite 相比有什么优势？**

A: Sembast 的主要优势在于：

- 无需原生插件，100% Dart 实现
- 单文件存储，部署简单
- 内存映射，读写性能优秀
- 内置加密支持
- 更适合中小型数据存储需求

**Q: 如何处理数据库版本升级？**

A: Sembast 提供了轻量级的版本管理机制：

```dart
// 在打开数据库时指定版本
final db = await factory.openDatabase(
  dbPath,
  version: 2,
  onVersionChanged: (db, oldVersion, newVersion) async {
    if (oldVersion < 2) {
      // 执行迁移逻辑
      await migrateFromV1ToV2(db);
    }
  },
);
```

**Q: Sembast 支持并发访问吗？**

A: Sembast 设计用于单进程应用程序，不支持多进程并发访问。如果需要在多个进程间共享数据，建议使用其他解决方案。

**Q: 如何备份和恢复数据？**

A: 由于数据库是单个文件，可以直接复制文件进行备份：

```dart
// 备份
final sourceFile = File(dbPath);
final backupFile = File('${dbPath}.backup');
await sourceFile.copy(backupFile.path);

// 恢复
await backupFile.copy(dbPath);
```

## 总结

Sembast 为 Flutter 开发者提供了一个强大而简单的本地数据存储解决方案。它的纯 Dart 实现、轻量级设计和丰富的功能使其成为移动应用开发的理想选择。通过合理使用事务、查询优化和缓存机制，可以构建出高性能、数据持久化的 Flutter 应用程序。

在选择数据存储方案时，需要根据应用的具体需求权衡各种因素。Sembast 特别适合以下场景：

- 中小型 Flutter 应用的数据存储
- 需要加密的数据存储需求
- 希望避免原生插件依赖的项目
- 对开发效率和维护成本有较高要求的项目

通过本文的详细解析，希望开发者能够深入理解 Sembast 的工作原理和最佳实践，从而在实际项目中更好地应用这一优秀的数据库解决方案。
