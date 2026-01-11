# 第 05 章：监听器和触发器

## 数据变更监听

### 监听器基础概念

Sembast 提供了强大的数据变更监听功能，类似于 Firestore 的实时监听器，可以异步响应数据的变化。

```mermaid
flowchart TD
    A["数据变更"] --> B["触发监听器"]
    B --> C["通知订阅者"]
    C --> D["UI 更新"]
    C --> E["业务逻辑"]
    C --> F["数据同步"]
```

### 监听器类型

#### 1. 记录监听器

```dart
// 监听特定记录的变化
final subscription = userStore.record(1).onSnapshot(db).listen((snapshot) {
  if (snapshot != null) {
    print('用户 1 数据更新: ${snapshot.value}');
    // 更新 UI
    updateUserUI(snapshot.value);
  } else {
    print('用户 1 被删除');
    // 处理删除
    handleUserDeletion();
  }
});

// 稍后取消监听
subscription.cancel();
```

#### 2. Store 监听器

```dart
// 监听整个 Store 的变化
final storeSubscription = userStore.onSnapshots(db).listen((snapshots) {
  print('Store 中的记录数量: ${snapshots.length}');

  for (final snapshot in snapshots) {
    print('记录 ${snapshot.key}: ${snapshot.value['name']}');
  }

  // 更新用户列表 UI
  updateUserList(snapshots);
});
```

#### 3. 查询监听器

```dart
// 监听查询结果的变化
final querySubscription = userStore.onSnapshots(db).listen(
  (snapshots) {
    // 过滤活跃用户
    final activeUsers = snapshots.where((snapshot) {
      final user = snapshot.value;
      return user['status'] == 'active';
    }).toList();

    print('活跃用户数量: ${activeUsers.length}');
    updateActiveUsersUI(activeUsers);
  },
  finder: Finder(filter: Filter.equals('status', 'active'))
);
```

### 高级监听模式

#### 条件监听

```dart
// 监听特定条件的记录变化
final vipUsersSubscription = userStore.onSnapshots(db).listen(
  (snapshots) {
    final vipUsers = snapshots.where((snapshot) {
      final user = snapshot.value;
      return user['level'] == 'vip' && user['score'] > 90;
    });

    notifyVIPUsers(vipUsers.toList());
  }
);
```

#### 聚合监听

```dart
// 监听统计数据的变化
class UserStatsListener {
  StreamSubscription? _subscription;

  void startListening(Database db) {
    _subscription = userStore.onSnapshots(db).listen((snapshots) {
      final stats = calculateStats(snapshots);
      updateStatsUI(stats);
    });
  }

  Map<String, dynamic> calculateStats(List<RecordSnapshot> snapshots) {
    final total = snapshots.length;
    final active = snapshots.where((s) => s.value['status'] == 'active').length;
    final vip = snapshots.where((s) => s.value['level'] == 'vip').length;

    final averageAge = snapshots.isNotEmpty
        ? snapshots.map((s) => s.value['age'] as int).reduce((a, b) => a + b) / snapshots.length
        : 0.0;

    return {
      'total_users': total,
      'active_users': active,
      'vip_users': vip,
      'average_age': averageAge.round(),
    };
  }

  void stopListening() {
    _subscription?.cancel();
    _subscription = null;
  }
}
```

## 触发器 (Triggers)

### 触发器概念

触发器允许在事务中监听数据变化，并在同一事务中执行额外操作，保证数据完整性和业务规则。

```mermaid
flowchart TD
    A["数据库操作"] --> B["触发触发器"]
    B --> C["执行触发逻辑"]
    C --> D["修改相关数据"]
    D --> E["验证约束"]
    E --> F{验证通过?}
    F -->|是| G["提交事务"]
    F -->|否| H["回滚事务"]
```

### 触发器类型

#### 1. 记录触发器

```dart
// 添加记录触发器
db.addOnChangesListener((transaction, changes) {
  for (final change in changes) {
    if (change.type == ChangeType.add && change.store == userStore) {
      // 新用户创建，初始化相关数据
      final userId = change.key;
      final userData = change.newSnapshot?.value;

      if (userData != null) {
        // 在同一事务中创建用户配置
        transaction.put(
          configStore.record(userId),
          {
            'theme': 'light',
            'notifications': true,
            'created_from_trigger': true
          }
        );
      }
    }
  }
});
```

#### 2. 更新触发器

```dart
// 更新触发器
db.addOnChangesListener((transaction, changes) {
  for (final change in changes) {
    if (change.type == ChangeType.update && change.store == userStore) {
      final userId = change.key;
      final oldData = change.oldSnapshot?.value;
      final newData = change.newSnapshot?.value;

      if (oldData != null && newData != null) {
        // 检测状态变化
        if (oldData['status'] != newData['status']) {
          // 记录状态变更历史
          transaction.put(
            historyStore.record(),
            {
              'user_id': userId,
              'action': 'status_change',
              'old_status': oldData['status'],
              'new_status': newData['status'],
              'changed_at': DateTime.now().toIso8601String()
            }
          );
        }
      }
    }
  }
});
```

#### 3. 删除触发器

```dart
// 删除触发器
db.addOnChangesListener((transaction, changes) {
  for (final change in changes) {
    if (change.type == ChangeType.delete && change.store == userStore) {
      final userId = change.key;

      // 清理相关数据
      transaction.delete(configStore.record(userId));
      transaction.delete(statsStore.record(userId));

      // 记录删除历史
      transaction.put(
        historyStore.record(),
        {
          'action': 'user_deleted',
          'user_id': userId,
          'deleted_at': DateTime.now().toIso8601String()
        }
      );
    }
  }
});
```

### 高级触发器模式

#### 数据验证触发器

```dart
// 数据验证触发器
db.addOnChangesListener((transaction, changes) {
  for (final change in changes) {
    if (change.store == userStore) {
      final userData = change.newSnapshot?.value;

      if (userData != null) {
        // 验证邮箱格式
        final email = userData['email'];
        if (email != null && !isValidEmail(email)) {
          throw DatabaseException('无效的邮箱格式: $email');
        }

        // 验证年龄范围
        final age = userData['age'];
        if (age != null && (age < 0 || age > 150)) {
          throw DatabaseException('无效的年龄: $age');
        }

        // 验证必填字段
        final requiredFields = ['name', 'email'];
        for (final field in requiredFields) {
          if (userData[field] == null || userData[field].toString().isEmpty) {
            throw DatabaseException('缺少必填字段: $field');
          }
        }
      }
    }
  }
});

bool isValidEmail(String email) {
  return RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$').hasMatch(email);
}
```

#### 审计触发器

```dart
// 审计触发器
class AuditTrigger {
  static void setup(Database db) {
    db.addOnChangesListener((transaction, changes) {
      final auditEntries = <Map<String, dynamic>>[];

      for (final change in changes) {
        final auditEntry = {
          'timestamp': DateTime.now().toIso8601String(),
          'store': change.store.name,
          'key': change.key,
          'action': change.type.toString(),
          'user_id': getCurrentUserId(), // 从上下文获取当前用户
        };

        // 记录变更详情
        if (change.type == ChangeType.update) {
          auditEntry['old_value'] = change.oldSnapshot?.value;
          auditEntry['new_value'] = change.newSnapshot?.value;
        } else if (change.type == ChangeType.add) {
          auditEntry['new_value'] = change.newSnapshot?.value;
        }

        auditEntries.add(auditEntry);
      }

      // 批量插入审计记录
      for (final entry in auditEntries) {
        transaction.put(auditStore.record(), entry);
      }
    });
  }

  static String? getCurrentUserId() {
    // 从应用状态管理器获取当前用户 ID
    return UserSession.currentUserId;
  }
}
```

#### 业务规则触发器

```dart
// 库存管理触发器
class InventoryTrigger {
  static void setup(Database db) {
    db.addOnChangesListener((transaction, changes) {
      for (final change in changes) {
        if (change.store == orderStore && change.type == ChangeType.add) {
          final orderData = change.newSnapshot?.value;
          if (orderData != null) {
            final items = orderData['items'] as List<dynamic>?;

            if (items != null) {
              // 检查并更新库存
              for (final item in items) {
                final productId = item['product_id'];
                final quantity = item['quantity'] as int;

                // 获取当前库存
                final product = await transaction.get(productStore.record(productId));
                final currentStock = product?['stock'] as int? ?? 0;

                if (currentStock < quantity) {
                  throw DatabaseException('产品 $productId 库存不足');
                }

                // 扣减库存
                transaction.put(
                  productStore.record(productId),
                  {
                    ...product!,
                    'stock': currentStock - quantity,
                    'last_updated': DateTime.now().toIso8601String()
                  }
                );
              }
            }
          }
        }
      }
    });
  }
}
```

## 监听器 vs 触发器

| 特性 | 监听器 (Listener) | 触发器 (Trigger) |
|------|------------------|------------------|
| 执行时机 | 数据变更后异步执行 | 数据变更时同步执行 |
| 执行上下文 | 独立事务 | 同一事务中 |
| 影响事务 | 不影响原事务 | 可以回滚原事务 |
| 典型用途 | UI 更新、通知 | 数据验证、级联操作 |
| 错误处理 | 不影响数据变更 | 可能导致事务回滚 |

## 性能考虑

### 监听器优化

```dart
// ✅ 高效的监听器管理
class OptimizedUserList extends StatefulWidget {
  @override
  _OptimizedUserListState createState() => _OptimizedUserListState();
}

class _OptimizedUserListState extends State<OptimizedUserList> {
  StreamSubscription? _subscription;
  List<RecordSnapshot> _users = [];

  @override
  void initState() {
    super.initState();
    _startListening();
  }

  void _startListening() {
    _subscription = userStore.onSnapshots(db).listen((snapshots) {
      // 只在数据真正变化时更新 UI
      if (!listEquals(_users, snapshots)) {
        setState(() => _users = snapshots);
      }
    });
  }

  @override
  void dispose() {
    _subscription?.cancel();
    super.dispose();
  }
}
```

### 触发器优化

```dart
// ✅ 批量处理触发器
db.addOnChangesListener((transaction, changes) {
  // 按类型分组处理
  final adds = changes.where((c) => c.type == ChangeType.add);
  final updates = changes.where((c) => c.type == ChangeType.update);
  final deletes = changes.where((c) => c.type == ChangeType.delete);

  // 批量验证
  _validateAdds(transaction, adds);
  _validateUpdates(transaction, updates);
  _handleDeletes(transaction, deletes);
});

void _validateAdds(Transaction transaction, Iterable<Change> adds) {
  // 批量验证逻辑
}

void _validateUpdates(Transaction transaction, Iterable<Change> updates) {
  // 批量更新逻辑
}
```

## 实际应用场景

### 1. 实时聊天应用

```dart
class ChatService {
  final messageStore = intMapStoreFactory.store('messages');

  StreamSubscription? _subscription;

  void startListeningToMessages(Database db, String roomId) {
    _subscription = messageStore.onSnapshots(db).listen((snapshots) {
      final roomMessages = snapshots.where((s) =>
        s.value['room_id'] == roomId
      ).toList();

      // 更新聊天界面
      updateChatUI(roomMessages);
    });
  }
}
```

### 2. 任务管理应用

```dart
class TaskManager {
  void setupTriggers(Database db) {
    db.addOnChangesListener((transaction, changes) {
      for (final change in changes) {
        if (change.store == taskStore) {
          if (change.type == ChangeType.update) {
            final task = change.newSnapshot?.value;
            if (task != null && task['completed'] == true) {
              // 任务完成，更新统计
              _updateCompletionStats(transaction, task);
            }
          }
        }
      }
    });
  }
}
```

### 3. 库存管理系统

```dart
class InventoryManager {
  void setupInventoryTriggers(Database db) {
    db.addOnChangesListener((transaction, changes) {
      for (final change in changes) {
        if (change.store == orderStore && change.type == ChangeType.add) {
          // 处理订单，更新库存
          _processOrder(transaction, change.newSnapshot?.value);
        }
      }
    });
  }

  void _processOrder(Transaction transaction, Map<String, dynamic>? order) {
    if (order == null) return;

    final items = order['items'] as List<dynamic>?;
    if (items != null) {
      for (final item in items) {
        final productId = item['product_id'];
        final quantity = item['quantity'];

        // 扣减库存逻辑
        _updateStock(transaction, productId, -quantity);
      }
    }
  }
}
```

## 常见问题

### Q: 监听器什么时候触发？

**A:** 监听器在数据变更提交后触发，包括：

- 记录添加、更新、删除
- 事务提交后的变更
- 其他监听器不触发监听器

### Q: 触发器可以修改原始操作吗？

**A:** 可以。触发器在同一事务中执行，可以：

- 修改其他记录
- 添加新记录
- 删除记录
- 抛出异常回滚事务

### Q: 如何避免监听器循环触发？

**A:**

- 在触发器中避免修改会触发自身的记录
- 使用标志字段区分用户操作和触发器操作
- 合理设计数据流，避免循环依赖

### Q: 监听器和触发器的性能影响？

**A:**

- 监听器：异步执行，不影响主事务性能
- 触发器：同步执行在同一事务中，影响事务性能
- 建议：减少触发器中的复杂逻辑，使用批量处理

## 下一步

掌握了监听器和触发器的使用后，第 06 章将介绍编解码器和安全特性，学习如何加密数据和自定义序列化。
