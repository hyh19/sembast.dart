# 第 03 章：存储和记录

## Store 概念

### 什么是 Store？

Store 是 Sembast 中的数据集合概念，类似于传统数据库中的"表"。每个 Store 可以存储多个记录，支持不同类型的数据组织方式。

```mermaid
flowchart TD
    A["数据库 (Database)"] --> B["Store 1<br/>用户信息"]
    A --> C["Store 2<br/>产品数据"]
    A --> D["Store 3<br/>订单记录"]

    B --> E["记录 1<br/>用户A"]
    B --> F["记录 2<br/>用户B"]

    C --> G["记录 1<br/>产品X"]
    C --> H["记录 2<br/>产品Y"]
```

### Store 类型

#### 1. 主 Store (Main Store)

```dart
// 动态类型的主 Store
final dynamicStore = StoreRef.main();

// 类型安全的主 Store
final stringStore = StoreRef<String, String>.main();
final userStore = StoreRef<int, Map<String, dynamic>>.main();
```

#### 2. 命名 Store

```dart
// 使用字符串键的 Store
final configStore = StoreRef<String, dynamic>.store('config');

// 使用整数键的 Store
final productStore = StoreRef<int, Map<String, dynamic>>.store('products');

// 专门用于 Map 记录的 Store
final userMapStore = intMapStoreFactory.store('users');
```

### Store 工厂

Sembast 提供了便捷的 Store 工厂：

```dart
// 整数键 Map Store 工厂
final intMapStoreFactory = intMapStoreFactory;

// 字符串键 Map Store 工厂
final stringMapStoreFactory = stringMapStoreFactory;

// 使用工厂创建 Store
final userStore = intMapStoreFactory.store('users');
final configStore = stringMapStoreFactory.store('config');
```

## 记录操作

### 添加记录

#### 自动递增键

```dart
final userStore = intMapStoreFactory.store('users');

// 添加记录（自动生成整数键）
final key1 = await userStore.add(db, {
  'name': '张三',
  'email': 'zhangsan@example.com',
  'age': 25
});

final key2 = await userStore.add(db, {
  'name': '李四',
  'email': 'lisi@example.com',
  'age': 30
});

print('用户1的键: $key1'); // 输出: 1
print('用户2的键: $key2'); // 输出: 2
```

#### 指定键值

```dart
// 指定字符串键
await userStore.record('user_001').put(db, {
  'name': '王五',
  'email': 'wangwu@example.com'
});

// 指定整数键
await userStore.record(100).put(db, {
  'name': '赵六',
  'email': 'zhaoliu@example.com'
});
```

### 查询记录

#### 单个记录查询

```dart
// 通过键获取记录
final user = await userStore.record(1).get(db);
if (user != null) {
  print('用户名: ${user['name']}');
  print('邮箱: ${user['email']}');
}

// 获取记录快照（包含键和值）
final snapshot = await userStore.record(1).getSnapshot(db);
if (snapshot != null) {
  print('键: ${snapshot.key}');
  print('值: ${snapshot.value}');
}
```

#### 批量查询

```dart
// 获取所有记录
final allUsers = await userStore.find(db);
for (final record in allUsers) {
  print('${record.key}: ${record.value['name']}');
}

// 条件查询（将在第04章详细介绍）
final adults = await userStore.find(db,
  finder: Finder(filter: Filter.greaterThan('age', 18))
);
```

### 更新记录

#### 完整替换

```dart
// 更新整个记录
await userStore.record(1).put(db, {
  'name': '张三',
  'email': 'zhangsan_new@example.com',
  'age': 26,
  'updated_at': DateTime.now().toIso8601String()
});
```

#### 部分更新

```dart
// 使用事务进行部分更新
await db.transaction((txn) async {
  final user = await userStore.record(1).get(txn);
  if (user != null) {
    user['last_login'] = DateTime.now().toIso8601String();
    user['login_count'] = (user['login_count'] ?? 0) + 1;
    await userStore.record(1).put(txn, user);
  }
});
```

### 删除记录

```dart
// 删除单个记录
await userStore.record(1).delete(db);

// 批量删除（将在第04章介绍）
await userStore.delete(db,
  finder: Finder(filter: Filter.equals('status', 'inactive'))
);

// 清空整个 Store
await userStore.drop(db);
```

## 类型安全 Store

### 强类型优势

```dart
// 定义数据模型
class User {
  final int id;
  final String name;
  final String email;
  final int age;

  User({
    required this.id,
    required this.name,
    required this.email,
    required this.age,
  });

  Map<String, dynamic> toJson() => {
    'id': id,
    'name': name,
    'email': email,
    'age': age,
  };

  factory User.fromJson(Map<String, dynamic> json) => User(
    id: json['id'] as int,
    name: json['name'] as String,
    email: json['email'] as String,
    age: json['age'] as int,
  );
}

// 创建类型安全的 Store
final userStore = StoreRef<int, Map<String, dynamic>>.store('users');

// 类型安全操作
Future<void> addUser(Database db, User user) async {
  await userStore.record(user.id).put(db, user.toJson());
}

Future<User?> getUser(Database db, int id) async {
  final json = await userStore.record(id).get(db);
  return json != null ? User.fromJson(json) : null;
}
```

### 泛型 Store

```dart
// 简单的键值对 Store
final settingsStore = StoreRef<String, String>.store('settings');

// 使用泛型 Store
await settingsStore.record('theme').put(db, 'dark');
await settingsStore.record('language').put(db, 'zh_CN');

final theme = await settingsStore.record('theme').get(db); // String?
final language = await settingsStore.record('language').get(db); // String?
```

## 字段访问语法

### 点号访问嵌套字段

```dart
// 存储嵌套数据
await userStore.record(1).put(db, {
  'profile': {
    'personal': {
      'name': '张三',
      'age': 25
    },
    'contact': {
      'email': 'zhangsan@example.com',
      'phone': '13800138000'
    }
  },
  'preferences': {
    'notifications': true,
    'theme': 'dark'
  }
});

// 使用点号语法访问嵌套字段
final record = await userStore.record(1).getSnapshot(db);

// 访问嵌套字段
final name = record?['profile.personal.name']; // '张三'
final email = record?['profile.contact.email']; // 'zhangsan@example.com'
final theme = record?['preferences.theme']; // 'dark'

// 特殊字符转义
final escapedField = record?[FieldKey.escape('preferences.theme')]; // 另一种访问方式
```

## 记录计数和存在性检查

### 记录计数

```dart
// 获取 Store 中的记录总数
final count = await userStore.count(db);
print('用户总数: $count');

// 条件计数
final activeCount = await userStore.count(db,
  filter: Filter.equals('status', 'active')
);
print('活跃用户数: $activeCount');
```

### 存在性检查

```dart
// 检查记录是否存在
final exists = await userStore.record(1).exists(db);
if (exists) {
  print('用户 1 存在');
} else {
  print('用户 1 不存在');
}
```

## 批量操作

### 批量添加

```dart
// 批量添加用户
final users = [
  {'name': '用户A', 'email': 'a@example.com'},
  {'name': '用户B', 'email': 'b@example.com'},
  {'name': '用户C', 'email': 'c@example.com'},
];

await db.transaction((txn) async {
  for (final user in users) {
    await userStore.add(txn, user);
  }
});
```

### 批量查询

```dart
// 获取前10个用户
final first10Users = await userStore.find(db,
  finder: Finder(limit: 10)
);

// 分页查询
final page2Users = await userStore.find(db,
  finder: Finder(
    limit: 20,
    offset: 20 // 跳过前20条
  )
);
```

## 最佳实践

### 1. Store 设计原则

```dart
// ✅ 好的设计：按功能划分 Store
final userStore = intMapStoreFactory.store('users');
final productStore = intMapStoreFactory.store('products');
final orderStore = intMapStoreFactory.store('orders');

// ❌ 不好的设计：所有数据混在一个 Store
final everythingStore = StoreRef<String, dynamic>.main();
```

### 2. 键设计策略

```dart
// ✅ 推荐：使用有意义的键
await userStore.record(userId).put(db, userData);

// ✅ 自增键用于列表数据
final productId = await productStore.add(db, productData);

// ❌ 避免：无意义的键
await userStore.record('user_data').put(db, userData);
```

### 3. 数据一致性

```dart
// ✅ 使用事务保证数据一致性
await db.transaction((txn) async {
  // 创建用户
  final userId = await userStore.add(txn, userData);

  // 创建用户配置
  await configStore.add(txn, {
    'user_id': userId,
    'settings': defaultSettings
  });
});
```

### 4. 类型安全

```dart
// ✅ 使用强类型 Store
final userStore = StoreRef<int, Map<String, dynamic>>.store('users');

// ✅ 定义数据模型
class User {
  // ... 模型定义
}

// ❌ 避免动态类型导致的运行时错误
final dynamicStore = StoreRef.main(); // 失去类型检查
```

## 常见问题

### Q: 主 Store 和命名 Store 有什么区别？

**A:** 主 Store 是默认的 Store，主要用于存储应用级别的配置和简单数据。命名 Store 用于组织不同类型的数据，支持更好的数据隔离和类型安全。

### Q: 什么时候应该使用事务？

**A:** 当需要保证多个操作的原子性时使用事务，比如：

- 同时更新多个相关记录
- 批量导入数据
- 需要回滚能力的复杂操作

### Q: 如何处理大数据量的 Store？

**A:** 对于大数据量的 Store：

- 使用分页查询避免一次性加载所有数据
- 考虑数据分片或归档策略
- 使用索引优化查询性能（Sembast 支持字段索引）

## 下一步

掌握了 Store 和记录的基本操作后，第 04 章将介绍高级特性，包括事务、查询和自动递增等功能。
