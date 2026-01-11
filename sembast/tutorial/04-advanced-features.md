# 第 04 章：高级特性

## 事务 (Transaction)

### 事务基础概念

事务是数据库中的原子操作单元，保证一系列操作要么全部成功，要么全部失败。Sembast 的事务提供了数据一致性和性能优化的重要机制。

```mermaid
flowchart TD
    A["开始事务"] --> B["执行操作1"]
    B --> C["执行操作2"]
    C --> D["执行操作3"]
    D --> E{所有操作成功?}
    E -->|是| F["提交事务"]
    E -->|否| G["回滚事务"]
    F --> H["事务完成"]
    G --> H
```

### 基本事务操作

```dart
// 简单事务示例
await db.transaction((txn) async {
  // 在事务中，所有操作共享同一个事务对象
  await userStore.add(txn, {'name': '张三', 'age': 25});
  await userStore.add(txn, {'name': '李四', 'age': 30});

  // 如果这里抛出异常，整个事务会回滚
  // await someOperationThatMightFail();
});
```

### 事务的 ACID 属性

Sembast 事务保证了 ACID 属性：

- **原子性 (Atomicity)**：事务中的所有操作要么全部成功，要么全部失败
- **一致性 (Consistency)**：事务将数据库从一个一致状态转换为另一个一致状态
- **隔离性 (Isolation)**：事务的执行不受其他并发事务影响
- **持久性 (Durability)**：事务提交后，数据永久保存

### 高级事务用法

```dart
// 复杂事务：用户注册流程
Future<int> registerUser(Database db, Map<String, dynamic> userData) async {
  return await db.transaction((txn) async {
    // 1. 添加用户信息
    final userId = await userStore.add(txn, {
      ...userData,
      'created_at': DateTime.now().toIso8601String(),
      'status': 'active'
    });

    // 2. 创建用户配置
    await configStore.record(userId).put(txn, {
      'user_id': userId,
      'theme': 'light',
      'notifications': true,
      'language': 'zh_CN'
    });

    // 3. 初始化用户统计
    await statsStore.record(userId).put(txn, {
      'user_id': userId,
      'login_count': 0,
      'last_login': null,
      'total_orders': 0
    });

    return userId;
  });
}
```

### 事务嵌套和并发

```dart
// 注意：Sembast 不支持嵌套事务
// 下面的代码是错误的
await db.transaction((txn1) async {
  await userStore.add(txn1, user1);

  // ❌ 不支持嵌套事务
  await db.transaction((txn2) async {
    await userStore.add(txn2, user2);
  });
});
```

## 查询和过滤

### Finder 基础

Finder 是 Sembast 的查询构建器，支持排序、过滤和分页。

```dart
// 创建 Finder
final finder = Finder(
  filter: Filter.equals('status', 'active'),
  sortOrders: [SortOrder('name')],
  limit: 10,
  offset: 0
);

// 执行查询
final users = await userStore.find(db, finder: finder);
```

### 过滤器类型

#### 相等过滤

```dart
// 精确匹配
final activeUsers = await userStore.find(db,
  finder: Finder(filter: Filter.equals('status', 'active'))
);

// 匹配多个值
final specificUsers = await userStore.find(db,
  finder: Finder(filter: Filter.inList('role', ['admin', 'moderator']))
);
```

#### 比较过滤

```dart
// 大于
final adults = await userStore.find(db,
  finder: Finder(filter: Filter.greaterThan('age', 18))
);

// 小于等于
final youngUsers = await userStore.find(db,
  finder: Finder(filter: Filter.lessThanOrEquals('age', 25))
);

// 范围查询
final middleAged = await userStore.find(db,
  finder: Finder(filter: Filter.and([
    Filter.greaterThanOrEquals('age', 30),
    Filter.lessThan('age', 50)
  ]))
);
```

#### 字符串匹配

```dart
// 以...开头
final namesStartingWithZ = await userStore.find(db,
  finder: Finder(filter: Filter.startsWith('name', '张'))
);

// 包含字符串
final emailsWithGmail = await userStore.find(db,
  finder: Finder(filter: Filter.matches('email', r'@gmail\.com$'))
);
```

#### 复合过滤

```dart
// AND 条件
final complexFilter = Filter.and([
  Filter.equals('status', 'active'),
  Filter.greaterThan('age', 18),
  Filter.lessThan('score', 100)
]);

// OR 条件
final orFilter = Filter.or([
  Filter.equals('role', 'admin'),
  Filter.equals('department', 'IT')
]);

// NOT 条件
final notFilter = Filter.not(Filter.equals('status', 'banned'));
```

### 排序

```dart
// 单个字段排序
final sortedByName = await userStore.find(db,
  finder: Finder(sortOrders: [SortOrder('name')])
);

// 多个字段排序
final sortedByAgeThenName = await userStore.find(db,
  finder: Finder(sortOrders: [
    SortOrder('age', false), // 降序 (false = descending)
    SortOrder('name')        // 升序 (default = true)
  ])
);

// 自定义排序
final customSorted = await userStore.find(db,
  finder: Finder(sortOrders: [
    SortOrder('priority', false), // 优先级降序
    SortOrder('created_at')       // 创建时间升序
  ])
);
```

### 分页查询

```dart
// 基本分页
final page1 = await userStore.find(db,
  finder: Finder(limit: 20, offset: 0) // 第1页：0-19
);

final page2 = await userStore.find(db,
  finder: Finder(limit: 20, offset: 20) // 第2页：20-39
);

// 结合排序的分页
final recentUsers = await userStore.find(db,
  finder: Finder(
    filter: Filter.equals('status', 'active'),
    sortOrders: [SortOrder('created_at', false)], // 最新优先
    limit: 10
  )
);
```

### 高级查询示例

```dart
// 复杂查询：查找活跃的高分用户
final topActiveUsers = await userStore.find(db,
  finder: Finder(
    filter: Filter.and([
      Filter.equals('status', 'active'),
      Filter.greaterThan('score', 85),
      Filter.greaterThan('login_count', 5)
    ]),
    sortOrders: [
      SortOrder('score', false),    // 得分降序
      SortOrder('last_login', false) // 登录时间降序
    ],
    limit: 50
  )
);

// 统计查询
final totalUsers = await userStore.count(db);
final activeUsersCount = await userStore.count(db,
  filter: Filter.equals('status', 'active')
);
```

## 自动递增

### 自增键的工作原理

Sembast 提供了内置的自动递增功能，为记录生成连续的整数键。

```dart
final userStore = intMapStoreFactory.store('users');

// 添加记录时自动生成递增键
final key1 = await userStore.add(db, {'name': '用户1'});
final key2 = await userStore.add(db, {'name': '用户2'});
final key3 = await userStore.add(db, {'name': '用户3'});

print('$key1, $key2, $key3'); // 输出: 1, 2, 3
```

### 自增键的特性

- **连续性**：键值从 1 开始连续递增
- **唯一性**：保证每个记录有唯一的键
- **原子性**：在事务中安全递增
- **持久性**：重启应用后继续递增

### 手动指定键 vs 自动递增

```dart
// 自动递增（推荐用于列表数据）
final autoKey = await userStore.add(db, userData);

// 手动指定键（用于有意义的标识）
await userStore.record('user_john_doe').put(db, userData);

// 混合使用
final productId = await productStore.add(db, productData); // 1, 2, 3...
await productStore.record('featured_product').put(db, featuredProduct);
```

### 自增键的最佳实践

```dart
// ✅ 好的用法：列表数据的 ID
final orderStore = intMapStoreFactory.store('orders');
final orderId = await orderStore.add(db, orderData);

// ✅ 好的用法：用户生成的内容
final postStore = intMapStoreFactory.store('posts');
final postId = await postStore.add(db, postData);

// ❌ 不推荐：有意义的主键
// 应该使用：StoreRef<String, dynamic>.store('users')
final userStore = intMapStoreFactory.store('users');
final userId = await userStore.add(db, userData); // 数字 ID 没有意义
```

## 批量操作

### 批量插入

```dart
// 高效的批量插入
await db.transaction((txn) async {
  final products = [
    {'name': '产品A', 'price': 100},
    {'name': '产品B', 'price': 200},
    {'name': '产品C', 'price': 300},
  ];

  for (final product in products) {
    await productStore.add(txn, product);
  }
});
```

### 批量更新

```dart
// 批量更新所有活跃用户的状态
await db.transaction((txn) async {
  final activeUsers = await userStore.find(txn,
    filter: Filter.equals('status', 'active')
  );

  for (final user in activeUsers) {
    final updatedUser = Map<String, dynamic>.from(user.value);
    updatedUser['last_updated'] = DateTime.now().toIso8601String();

    await userStore.record(user.key).put(txn, updatedUser);
  }
});
```

### 批量删除

```dart
// 删除所有非活跃用户
await db.transaction((txn) async {
  final inactiveUsers = await userStore.find(txn,
    filter: Filter.not(Filter.equals('status', 'active'))
  );

  for (final user in inactiveUsers) {
    await userStore.record(user.key).delete(txn);
  }
});
```

## 性能优化

### 索引优化

虽然 Sembast 没有显式的索引创建，但可以通过数据结构设计来优化查询：

```dart
// ✅ 优化：预计算常用查询字段
await userStore.record(1).put(db, {
  'name': '张三',
  'age': 25,
  'status': 'active',
  'tags': ['vip', 'premium'],

  // 预计算字段用于快速查询
  'is_adult': true,
  'has_premium': true,
  'tag_count': 2
});

// ❌ 避免：每次查询都进行计算
final adults = await userStore.find(db,
  filter: Filter.greaterThan('age', 17) // 每次都要比较
);
```

### 查询优化技巧

```dart
// 1. 使用复合过滤器减少结果集
final efficientQuery = await userStore.find(db,
  finder: Finder(
    filter: Filter.and([
      Filter.equals('status', 'active'),      // 先筛选状态
      Filter.greaterThan('score', 80),        // 再筛选分数
    ]),
    sortOrders: [SortOrder('score', false)],
    limit: 10                                 // 限制结果数量
  )
);

// 2. 避免全表扫描
final allUsers = await userStore.find(db); // ❌ 加载所有数据
final first10Users = await userStore.find(db,
  finder: Finder(limit: 10)
); // ✅ 只加载需要的
```

### 事务优化

```dart
// ✅ 批量操作使用事务
await db.transaction((txn) async {
  // 单个事务中的多次操作只写一次磁盘
  for (final item in items) {
    await store.add(txn, item);
  }
});

// ❌ 避免：循环中的单独事务
for (final item in items) {
  await db.transaction((txn) async { // 每次都写磁盘
    await store.add(txn, item);
  });
}
```

## 常见问题

### Q: 事务失败后数据会怎样？

**A:** 如果事务中的任何操作抛出异常，整个事务会回滚，所有操作都会被撤销。数据库回到事务开始前的状态。

### Q: 如何处理大结果集？

**A:** 使用分页查询：

```dart
final pageSize = 50;
for (var offset = 0; ; offset += pageSize) {
  final results = await store.find(db,
    finder: Finder(limit: pageSize, offset: offset)
  );
  if (results.isEmpty) break;
  // 处理这一页的数据
}
```

### Q: 自增键会不会重复？

**A:** 不会。自增键在数据库级别保证唯一性，即使删除记录，已使用的键也不会被重用。

### Q: 查询性能如何？

**A:** Sembast 的查询性能很好，因为：

- 数据在内存中处理
- 支持复合索引（通过数据结构设计）
- 结果可以分页获取
- 事务优化了批量操作

## 下一步

掌握了事务、查询和自动递增等高级特性后，第 05 章将介绍监听器和触发器，学习如何响应数据变化和维护数据完整性。
