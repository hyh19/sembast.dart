# 第 07 章：技术细节

## 存储格式

### 文件结构

Sembast 使用文本文件存储数据，每个文件包含多行 JSON 格式的数据：

```json
{"version":1,"stores":[{"name":"main","keys":[1,2,3]},{"name":"users","keys":[1,2]}]}
{"store":"main","key":1,"value":{"name":"app_config","version":"1.0.0"}}
{"store":"main","key":2,"value":{"name":"user_settings","theme":"dark"}}
{"store":"main","key":3,"value":{"name":"feature_flags","experimental":true}}
{"store":"users","key":1,"value":{"name":"张三","email":"zhangsan@example.com"}}
{"store":"users","key":2,"value":{"name":"李四","email":"lisi@example.com"}}
```

### 存储格式组成

#### 1. 头部信息 (Header)

第一行包含数据库版本和所有 Store 的元数据：

```json
{
  "version": 1,           // 数据库版本
  "stores": [             // 所有 Store 的信息
    {
      "name": "main",     // Store 名称
      "keys": [1, 2, 3]   // 该 Store 中的所有键
    },
    {
      "name": "users",
      "keys": [1, 2]
    }
  ]
}
```

#### 2. 数据记录 (Data Records)

后续每行是一条数据记录：

```json
{
  "store": "main",        // Store 名称
  "key": 1,              // 记录键
  "value": {             // 记录值
    "name": "app_config",
    "version": "1.0.0"
  }
}
```

### 存储机制

#### 追加写入 (Append-Only)

```mermaid
flowchart TD
    A["数据库文件"] --> B["现有数据<br/>行1-行N"]
    B --> C["新操作<br/>追加到文件末尾"]
    C --> D["文件大小<br/>不断增长"]

    D --> E{需要压缩?}
    E -->|是| F["创建新文件"]
    E -->|否| G["继续追加"]
    F --> H["复制有效数据"]
    H --> I["原子替换<br/>旧文件"]
```

- **优点**：写入性能极高，操作立即持久化
- **缺点**：文件大小不断增长，需要定期压缩

#### 自动压缩 (Auto-Compaction)

```dart
// 压缩时机
// 1. 删除操作后
await store.record(key).delete(db);

// 2. 更新操作后（替换旧记录）
// 3. 达到阈值时自动触发

// 手动触发压缩
await db.compact();
```

压缩过程：

1. 创建临时文件
2. 复制所有有效记录到临时文件
3. 原子性地替换原文件
4. 删除临时文件

## 支持的数据类型

### 基本数据类型

| 类型 | JSON 表示 | Dart 类型 | 示例 |
|------|-----------|-----------|------|
| 字符串 | `"string"` | `String` | `"hello"` |
| 整数 | `42` | `int` | `42` |
| 浮点数 | `3.14` | `double` | `3.14` |
| 布尔值 | `true` | `bool` | `true` |
| 空值 | `null` | `null` | `null` |

### 复合数据类型

#### 1. 数组 (List)

```dart
// 支持的数组类型
final stringList = ['apple', 'banana', 'cherry'];
final intList = [1, 2, 3, 4, 5];
final mixedList = ['text', 42, true, null, {'key': 'value'}];
final nestedList = [[1, 2], [3, 4], [5, 6]];

// 不支持的类型
final functionList = [() => print('hello')]; // 函数不能序列化
final setList = [{'a', 'b'}]; // Set 需要转换为 List
```

#### 2. 对象 (Map)

```dart
// 标准 Map 格式
final user = {
  'name': '张三',
  'age': 25,
  'email': 'zhangsan@example.com',
  'active': true,
  'tags': ['developer', 'flutter'],
  'profile': {
    'avatar': 'avatar.jpg',
    'bio': '热爱编程'
  }
};

// 键的限制：必须是字符串
final validMap = {'key1': 'value1', 'key2': 'value2'};
// final invalidMap = {123: 'value'}; // 错误：键不能是数字
```

### 自定义数据类型

#### 1. Timestamp (时间戳)

```dart
import 'package:sembast/timestamp.dart';

// 创建时间戳
final now = Timestamp.now();
final specificTime = Timestamp.fromDateTime(DateTime(2023, 12, 25));

// 时间戳字段
final event = {
  'title': '会议',
  'start_time': Timestamp(2023, 12, 25, 10, 0, 0),
  'end_time': Timestamp.now(),
};

// 时间戳运算
final duration = endTime.difference(startTime);
final future = now.add(Duration(days: 7));
```

#### 2. Blob (二进制数据)

```dart
import 'package:sembast/blob.dart';

// 创建 Blob
final imageData = Uint8List.fromList([1, 2, 3, 4, 5]);
final blob = Blob(imageData);

// 在记录中使用
final attachment = {
  'filename': 'photo.jpg',
  'content_type': 'image/jpeg',
  'data': blob,
  'size': blob.length,
};

// 从 Blob 提取数据
final bytes = blob.bytes;
final base64String = base64Encode(bytes);
```

#### 3. 自定义类序列化

```dart
class CustomClass {
  final String id;
  final String name;
  final DateTime createdAt;

  CustomClass({
    required this.id,
    required this.name,
    required this.createdAt,
  });

  // 转换为可序列化格式
  Map<String, dynamic> toJson() => {
    'id': id,
    'name': name,
    'createdAt': createdAt.toIso8601String(),
  };

  // 从序列化格式创建实例
  factory CustomClass.fromJson(Map<String, dynamic> json) => CustomClass(
    id: json['id'] as String,
    name: json['name'] as String,
    createdAt: DateTime.parse(json['createdAt'] as String),
  );
}

// 使用自定义类
final instance = CustomClass(
  id: '123',
  name: '示例',
  createdAt: DateTime.now(),
);

// 存储
await store.record('custom').put(db, instance.toJson());

// 读取
final json = await store.record('custom').get(db);
final restored = CustomClass.fromJson(json!);
```

## 键 (Keys) 设计

### 支持的键类型

#### 1. 整数键 (int)

```dart
// 自动递增
final key1 = await store.add(db, data); // key1 = 1
final key2 = await store.add(db, data); // key2 = 2

// 手动指定
await store.record(100).put(db, data);
await store.record(-5).put(db, data); // 支持负数
```

#### 2. 字符串键 (String)

```dart
// 字符串键
await store.record('user_profile').put(db, userData);
await store.record('settings').put(db, settingsData);

// 支持各种字符
await store.record('user@domain.com').put(db, data);
await store.record('config.json').put(db, config);
await store.record('数据/配置').put(db, data); // 支持中文
```

### 键的设计最佳实践

```dart
// ✅ 好的键设计
final userStore = intMapStoreFactory.store('users');
final userId = await userStore.add(db, userData); // 返回 1, 2, 3...

final configStore = StoreRef<String, dynamic>.store('config');
await configStore.record('app_settings').put(db, settings);
await configStore.record('user_preferences').put(db, prefs);

// ❌ 不好的键设计
// 1. 在用户 Store 中使用字符串键
final badUserStore = StoreRef<String, dynamic>.store('users');
await badUserStore.record('user_data').put(db, userData); // 无意义的主键

// 2. 在配置 Store 中使用自增键
final badConfigStore = intMapStoreFactory.store('config');
final configId = await badConfigStore.add(db, settings); // 返回 1, 但 1 没有意义
```

## 性能特性

### 基准性能数据

| 操作类型      | 记录数量 | 性能表现 |
|--------------|----------|----------|
| 单记录读取    | 10,000   | < 1ms |
| 单记录写入    | 10,000   | < 2ms |
| 批量读取      | 1,000    | < 10ms |
| 批量写入      | 1,000    | < 50ms |
| 简单查询      | 10,000   | < 5ms |
| 复杂查询      | 10,000   | < 20ms |
| 数据库打开    | -        | < 100ms |
| 事务提交      | -        | < 5ms |

### 内存使用

- **小数据库** (< 1MB)：完全加载到内存
- **中数据库** (1MB - 10MB)：按需加载，内存占用约文件大小的 2-3 倍
- **大数据库** (> 10MB)：建议分库存储或使用分页查询

### 优化建议

```dart
// 1. 使用事务进行批量操作
await db.transaction((txn) async {
  for (final item in items) {
    await store.add(txn, item);
  }
});

// 2. 分页查询大结果集
final pageSize = 100;
for (var offset = 0; ; offset += pageSize) {
  final results = await store.find(db,
    finder: Finder(limit: pageSize, offset: offset)
  );
  if (results.isEmpty) break;
  // 处理这一页数据
}

// 3. 使用索引优化查询（通过数据结构设计）
final indexedData = {
  'by_status': {
    'active': [1, 3, 5],
    'inactive': [2, 4]
  },
  'by_category': {
    'tech': [1, 2],
    'business': [3, 4, 5]
  }
};
```

## 并发和多进程

### 单进程设计

Sembast 是为单进程应用设计的：

```dart
// ✅ 单个 Flutter 应用
final db = await databaseFactoryIo.openDatabase('app.db');

// ❌ 多个进程同时访问同一数据库
// 这会导致数据损坏
final db1 = await databaseFactoryIo.openDatabase('shared.db'); // 进程1
final db2 = await databaseFactoryIo.openDatabase('shared.db'); // 进程2
```

### 并发访问模式

#### 1. 串行访问 (推荐)

```dart
class DatabaseManager {
  static Database? _db;
  static final _lock = Lock(); // 使用 lock 包

  static Future<Database> get database async {
    if (_db != null) return _db!;

    return await _lock.synchronized(() async {
      if (_db != null) return _db!;

      _db = await databaseFactoryIo.openDatabase('app.db');
      return _db!;
    });
  }
}
```

#### 2. 队列化访问

```dart
class QueuedDatabaseAccess {
  final _queue = StreamController<DatabaseOperation>.broadcast();
  Database? _db;

  Future<void> initialize() async {
    _db = await databaseFactoryIo.openDatabase('app.db');

    _queue.stream.asyncMap((operation) => operation.execute(_db!)).listen((result) {
      // 处理结果
    });
  }

  Future<T> enqueue<T>(Future<T> Function(Database) operation) {
    final completer = Completer<T>();
    _queue.add(DatabaseOperation(completer, operation));
    return completer.future;
  }
}

class DatabaseOperation<T> {
  final Completer<T> completer;
  final Future<T> Function(Database) operation;

  DatabaseOperation(this.completer, this.operation);

  Future<T> execute(Database db) async {
    try {
      final result = await operation(db);
      completer.complete(result);
      return result;
    } catch (e) {
      completer.completeError(e);
      rethrow;
    }
  }
}
```

## 故障排除

### 常见问题

#### 1. 数据库文件损坏

```dart
// 检测数据库完整性
Future<bool> isDatabaseValid(String dbPath) async {
  try {
    final db = await databaseFactoryIo.openDatabase(dbPath);
    await db.close();
    return true;
  } catch (e) {
    print('数据库损坏: $e');
    return false;
  }
}

// 恢复策略
Future<void> recoverDatabase(String dbPath) async {
  final backupPath = '$dbPath.backup';

  // 创建备份
  await File(dbPath).copy(backupPath);

  try {
    // 尝试修复
    final db = await databaseFactoryIo.openDatabase(dbPath);
    await db.compact(); // 压缩可能修复一些问题
    await db.close();
  } catch (e) {
    // 修复失败，使用备份
    await File(backupPath).copy(dbPath);
    print('已从备份恢复数据库');
  }
}
```

#### 2. 内存不足

```dart
// 大数据集的分批处理
Future<void> processLargeDataset(Database db) async {
  final store = StoreRef<int, dynamic>.store('large_data');
  final count = await store.count(db);

  const batchSize = 1000;

  for (var offset = 0; offset < count; offset += batchSize) {
    final records = await store.find(db,
      finder: Finder(
        limit: batchSize,
        offset: offset,
      )
    );

    // 分批处理记录，避免内存溢出
    await processBatch(records);
  }
}
```

#### 3. 查询性能问题

```dart
// 性能监控
class QueryPerformanceMonitor {
  static Future<T> measureQuery<T>(
    String queryName,
    Future<T> Function() query,
  ) async {
    final start = DateTime.now();
    try {
      final result = await query();
      final duration = DateTime.now().difference(start);
      print('$queryName 耗时: ${duration.inMilliseconds}ms');
      return result;
    } catch (e) {
      final duration = DateTime.now().difference(start);
      print('$queryName 失败，耗时: ${duration.inMilliseconds}ms，错误: $e');
      rethrow;
    }
  }
}

// 使用性能监控
final results = await QueryPerformanceMonitor.measureQuery(
  '复杂用户查询',
  () => userStore.find(db, finder: complexFinder)
);
```

## 资源和生态

### 官方资源

- **GitHub**: <https://github.com/tekartik/sembast.dart>
- **Pub.dev**: <https://pub.dev/packages/sembast>
- **文档**: <https://github.com/tekartik/sembast.dart/tree/master/sembast/doc>

### 相关包

| 包名 | 功能 | 地址 |
|------|------|------|
| `sembast_web` | Web 平台支持 | <https://pub.dev/packages/sembast_web> |
| `sembast_sqflite` | SQLite 后端 | <https://pub.dev/packages/sembast_sqflite> |
| `sembast_test` | 测试工具 | <https://pub.dev/packages/sembast_test> |

### 社区示例

#### 1. 记事本应用

```dart
// 简单记事本实现
class NotesRepository {
  final store = intMapStoreFactory.store('notes');

  Future<List<Note>> getAllNotes(Database db) async {
    final snapshots = await store.find(db);
    return snapshots.map((s) => Note.fromJson(s.value)).toList();
  }

  Future<int> addNote(Database db, Note note) async {
    return await store.add(db, note.toJson());
  }

  Future<void> updateNote(Database db, int id, Note note) async {
    await store.record(id).put(db, note.toJson());
  }

  Future<void> deleteNote(Database db, int id) async {
    await store.record(id).delete(db);
  }
}
```

#### 2. 用户会话管理

```dart
class SessionManager {
  static const String _sessionKey = 'user_session';

  static Future<void> saveSession(Database db, UserSession session) async {
    final store = StoreRef<String, dynamic>.main();
    await store.record(_sessionKey).put(db, session.toJson());
  }

  static Future<UserSession?> getSession(Database db) async {
    final store = StoreRef<String, dynamic>.main();
    final json = await store.record(_sessionKey).get(db);
    return json != null ? UserSession.fromJson(json) : null;
  }

  static Future<void> clearSession(Database db) async {
    final store = StoreRef<String, dynamic>.main();
    await store.record(_sessionKey).delete(db);
  }
}
```

### 学习路径

1. **新手入门**
   - 阅读官方 README
   - 运行示例代码
   - 尝试基础 CRUD 操作

2. **进阶学习**
   - 学习事务和查询
   - 理解监听器和触发器
   - 掌握编解码器

3. **高级应用**
   - 设计数据架构
   - 实现数据迁移
   - 性能优化和监控

4. **生产部署**
   - 错误处理和恢复
   - 备份策略
   - 监控和维护

## 总结

Sembast 是一个功能强大、易于使用的嵌入式数据库，特别适合 Flutter 应用的数据存储需求。通过本章的学习，您应该已经全面了解了：

- Sembast 的存储机制和文件格式
- 支持的数据类型和使用限制
- 性能特性和优化建议
- 并发访问和故障处理
- 丰富的生态系统和学习资源

在实际项目中，合理运用这些技术细节，将帮助您构建出稳定、高效的数据层。
