# 第 06 章：编解码器和安全

## 编解码器基础

### 什么是编解码器？

编解码器 (Codec) 是 Sembast 的数据序列化/反序列化机制，允许自定义数据在写入磁盘和从磁盘读取时的转换方式。最常见的用途是数据加密。

```mermaid
flowchart TD
    A["应用数据"] --> B["编码器<br/>编码"]
    B --> C["加密数据"]
    C --> D["写入磁盘"]

    D --> E["从磁盘读取"]
    E --> F["解码器<br/>解码"]
    F --> G["解密数据"]
    G --> H["应用数据"]
```

### 编解码器接口

```dart
abstract class Codec<T, S> {
  // 编码：将对象转换为可序列化的格式
  S encode(T input);

  // 解码：将序列化格式转换为对象
  T decode(S encoded);
}
```

### 内置编解码器

Sembast 提供了几种内置编解码器：

```dart
// JSON 编解码器（默认）
final jsonCodec = jsonCodec;

// Base64 编解码器
final base64Codec = base64Codec;

// 加密编解码器示例
final encryptCodec = getEncryptSembastCodec(password: 'your_password');
```

## 加密实现

### 基础加密编解码器

```dart
import 'package:sembast/sembast.dart';
import 'package:sembast/src/api/v2/sembast.dart' show getEncryptSembastCodec;

// 创建加密编解码器
final codec = getEncryptSembastCodec(password: '[your_user_password]');

// 使用加密数据库
final db = await factory.openDatabase(dbPath, codec: codec);

// 现在所有数据都会被加密存储
await store.record('secret').put(db, {'key': 'sensitive_data'});
```

### 自定义加密编解码器

```dart
import 'dart:convert';
import 'package:encrypt/encrypt.dart' as encrypt;
import 'package:sembast/sembast.dart';

class AesCodec extends Codec<Map<String, dynamic>, String> {
  final encrypt.Encrypter _encrypter;
  final encrypt.IV _iv;

  AesCodec(String password) :
    _encrypter = encrypt.Encrypter(encrypt.AES(encrypt.Key.fromUtf8(password))),
    _iv = encrypt.IV.fromLength(16);

  @override
  String encode(Map<String, dynamic> input) {
    final jsonString = jsonEncode(input);
    final encrypted = _encrypter.encrypt(jsonString, iv: _iv);
    return encrypted.base64;
  }

  @override
  Map<String, dynamic> decode(String encoded) {
    final encrypted = encrypt.Encrypted.fromBase64(encoded);
    final decrypted = _encrypter.decrypt(encrypted, iv: _iv);
    return jsonDecode(decrypted) as Map<String, dynamic>;
  }
}

// 使用自定义加密编解码器
final aesCodec = AesCodec('your_secret_key_32_chars_long!!!');
final db = await factory.openDatabase(dbPath, codec: aesCodec);
```

### 多层编解码器

```dart
// 组合编解码器：压缩 + 加密
class CompressedEncryptedCodec extends Codec<Map<String, dynamic>, String> {
  final Codec<Map<String, dynamic>, String> _encryptCodec;

  CompressedEncryptedCodec(String password) :
    _encryptCodec = AesCodec(password);

  @override
  String encode(Map<String, dynamic> input) {
    // 先压缩
    final jsonString = jsonEncode(input);
    final compressed = gzip.encode(utf8.encode(jsonString));
    final compressedBase64 = base64Encode(compressed);

    // 再加密
    return _encryptCodec.encode({'data': compressedBase64});
  }

  @override
  Map<String, dynamic> decode(String encoded) {
    // 先解密
    final decrypted = _encryptCodec.decode(encoded);
    final compressedBase64 = decrypted['data'] as String;

    // 再解压
    final compressed = base64Decode(compressedBase64);
    final jsonString = utf8.decode(gzip.decode(compressed));

    return jsonDecode(jsonString) as Map<String, dynamic>;
  }
}
```

## 数据压缩编解码器

### 压缩编解码器实现

```dart
import 'dart:convert';
import 'dart:io';
import 'package:sembast/sembast.dart';

class GzipCodec extends Codec<Map<String, dynamic>, String> {
  @override
  String encode(Map<String, dynamic> input) {
    final jsonString = jsonEncode(input);
    final bytes = utf8.encode(jsonString);
    final compressed = gzip.encode(bytes);
    return base64Encode(compressed);
  }

  @override
  Map<String, dynamic> decode(String encoded) {
    final compressed = base64Decode(encoded);
    final bytes = gzip.decode(compressed);
    final jsonString = utf8.decode(bytes);
    return jsonDecode(jsonString) as Map<String, dynamic>;
  }
}

// 使用压缩编解码器
final gzipCodec = GzipCodec();
final db = await factory.openDatabase(dbPath, codec: gzipCodec);
```

## 自定义编解码器模式

### 数据迁移编解码器

```dart
class MigrationCodec extends Codec<Map<String, dynamic>, String> {
  final int currentVersion = 2;

  @override
  String encode(Map<String, dynamic> input) {
    // 添加版本信息
    final dataWithVersion = {
      ...input,
      '_version': currentVersion,
    };
    return jsonEncode(dataWithVersion);
  }

  @override
  Map<String, dynamic> decode(String encoded) {
    final data = jsonDecode(encoded) as Map<String, dynamic>;
    final version = data['_version'] as int? ?? 1;

    // 根据版本进行迁移
    switch (version) {
      case 1:
        // 从 v1 迁移到 v2
        return _migrateFromV1(data);
      case 2:
        // 当前版本，无需迁移
        data.remove('_version'); // 移除版本信息
        return data;
      default:
        throw UnsupportedError('不支持的版本: $version');
    }
  }

  Map<String, dynamic> _migrateFromV1(Map<String, dynamic> data) {
    // 示例迁移：重命名字段
    final migrated = Map<String, dynamic>.from(data);
    if (migrated.containsKey('old_field_name')) {
      migrated['new_field_name'] = migrated.remove('old_field_name');
    }

    // 设置新版本
    migrated['_version'] = 2;
    return migrated;
  }
}
```

### 字段级加密编解码器

```dart
class SelectiveEncryptionCodec extends Codec<Map<String, dynamic>, Map<String, dynamic>> {
  final List<String> _encryptedFields;
  final Codec<String, String> _encryptCodec;

  SelectiveEncryptionCodec(this._encryptedFields, String password) :
    _encryptCodec = AesCodec(password);

  @override
  Map<String, dynamic> encode(Map<String, dynamic> input) {
    final encoded = Map<String, dynamic>.from(input);

    // 只加密指定字段
    for (final field in _encryptedFields) {
      if (encoded.containsKey(field)) {
        final value = encoded[field];
        if (value != null) {
          encoded[field] = _encryptCodec.encode(jsonEncode(value));
        }
      }
    }

    return encoded;
  }

  @override
  Map<String, dynamic> decode(Map<String, dynamic> encoded) {
    final decoded = Map<String, dynamic>.from(encoded);

    // 只解密指定字段
    for (final field in _encryptedFields) {
      if (decoded.containsKey(field)) {
        final encryptedValue = decoded[field];
        if (encryptedValue is String) {
          final jsonString = _encryptCodec.decode(encryptedValue);
          decoded[field] = jsonDecode(jsonString);
        }
      }
    }

    return decoded;
  }
}

// 使用选择性加密
final selectiveCodec = SelectiveEncryptionCodec(['password', 'credit_card'], 'secret');
final db = await factory.openDatabase(dbPath, codec: selectiveCodec);
```

## 安全最佳实践

### 密码管理

```dart
class SecureDatabaseManager {
  static const String _keyStoreKey = 'database_key';

  // 从安全存储获取密钥
  static Future<String> getDatabaseKey() async {
    // 优先从安全存储获取
    final storedKey = await _getStoredKey();
    if (storedKey != null) return storedKey;

    // 生成新密钥
    final newKey = _generateSecureKey();
    await _storeKey(newKey);
    return newKey;
  }

  static String _generateSecureKey() {
    final random = Random.secure();
    final bytes = List<int>.generate(32, (i) => random.nextInt(256));
    return base64Encode(bytes);
  }

  static Future<String?> _getStoredKey() async {
    // 从 Flutter Secure Storage 或平台安全存储获取
    // 实现省略...
    return null;
  }

  static Future<void> _storeKey(String key) async {
    // 安全存储密钥
    // 实现省略...
  }
}

// 安全地打开数据库
final dbKey = await SecureDatabaseManager.getDatabaseKey();
final codec = AesCodec(dbKey);
final db = await factory.openDatabase(dbPath, codec: codec);
```

### 密钥轮换

```dart
class KeyRotationManager {
  static Future<void> rotateDatabaseKey(
    DatabaseFactory factory,
    String oldDbPath,
    String newDbPath,
    String oldKey,
    String newKey,
  ) async {
    // 打开旧数据库
    final oldCodec = AesCodec(oldKey);
    final oldDb = await factory.openDatabase(oldDbPath, codec: oldCodec);

    // 创建新数据库
    final newCodec = AesCodec(newKey);
    final newDb = await factory.openDatabase(newDbPath, codec: newCodec);

    try {
      // 迁移所有数据
      final stores = await oldDb.getStoreNames();
      for (final storeName in stores) {
        final store = StoreRef<String, dynamic>.store(storeName);

        final records = await store.find(oldDb);
        for (final record in records) {
          await store.record(record.key).put(newDb, record.value);
        }
      }

      print('密钥轮换完成');
    } finally {
      await oldDb.close();
      await newDb.close();
    }
  }
}
```

## 性能考虑

### 编解码器性能优化

```dart
// 缓存编译后的编解码器
class CachedCodec extends Codec<Map<String, dynamic>, String> {
  final Codec<Map<String, dynamic>, String> _codec;
  final Map<String, String> _encodeCache = {};
  final Map<String, Map<String, dynamic>> _decodeCache = {};

  CachedCodec(this._codec);

  @override
  String encode(Map<String, dynamic> input) {
    final key = _getMapHash(input);
    return _encodeCache.putIfAbsent(key, () => _codec.encode(input));
  }

  @override
  Map<String, dynamic> decode(String encoded) {
    return _decodeCache.putIfAbsent(encoded, () => _codec.decode(encoded));
  }

  String _getMapHash(Map<String, dynamic> map) {
    // 简单的哈希实现（生产环境建议使用更强的哈希）
    return map.toString().hashCode.toString();
  }
}
```

### 批量操作优化

```dart
// 批量编解码优化
class BatchCodec extends Codec<List<Map<String, dynamic>>, String> {
  final Codec<Map<String, dynamic>, String> _itemCodec;

  BatchCodec(this._itemCodec);

  @override
  String encode(List<Map<String, dynamic>> input) {
    final encodedItems = input.map(_itemCodec.encode).toList();
    return jsonEncode(encodedItems);
  }

  @override
  List<Map<String, dynamic>> decode(String encoded) {
    final encodedItems = jsonDecode(encoded) as List<dynamic>;
    return encodedItems.map((item) => _itemCodec.decode(item as String)).toList();
  }
}
```

## 实际应用场景

### 1. 用户数据加密

```dart
class UserDataManager {
  static Future<Database> openEncryptedUserDatabase(String userId, String password) async {
    final dbPath = 'users/$userId/data.db';
    final codec = getEncryptSembastCodec(password: password);
    return await databaseFactoryIo.openDatabase(dbPath, codec: codec);
  }

  static Future<void> storeUserData(Database db, Map<String, dynamic> userData) async {
    final store = StoreRef<String, dynamic>.main();
    await store.record('profile').put(db, userData);
  }
}
```

### 2. 应用配置加密

```dart
class SecureConfigManager {
  static Future<Database> openSecureConfigDatabase() async {
    final dir = await getApplicationDocumentsDirectory();
    final dbPath = join(dir.path, 'secure_config.db');

    // 使用设备特定密钥
    final deviceKey = await _getDeviceSpecificKey();
    final codec = AesCodec(deviceKey);

    return await databaseFactoryIo.openDatabase(dbPath, codec: codec);
  }

  static Future<String> _getDeviceSpecificKey() async {
    // 获取设备唯一标识符
    final deviceInfo = DeviceInfoPlugin();
    final androidInfo = await deviceInfo.androidInfo;
    return androidInfo.id; // 或其他唯一标识
  }
}
```

### 3. 离线数据同步

```dart
class OfflineSyncManager {
  // 使用压缩编解码器减少存储空间
  static Future<Database> openSyncDatabase() async {
    final dir = await getApplicationDocumentsDirectory();
    final dbPath = join(dir.path, 'sync_data.db');

    final codec = GzipCodec();
    return await databaseFactoryIo.openDatabase(dbPath, codec: codec);
  }

  static Future<void> storeSyncData(Database db, List<Map<String, dynamic>> syncData) async {
    final store = StoreRef<String, dynamic>.main();

    // 分批存储以避免内存问题
    const batchSize = 100;
    for (var i = 0; i < syncData.length; i += batchSize) {
      final batch = syncData.sublist(i, min(i + batchSize, syncData.length));
      await store.record('batch_$i').put(db, {'data': batch});
    }
  }
}
```

## 常见问题

### Q: 编解码器会影响性能吗？

**A:** 会，但影响程度取决于编解码器的复杂度：

- 简单 JSON 编解码器：几乎无性能影响
- 加密编解码器：有明显性能开销，但提供安全保障
- 压缩编解码器：读取时有解压开销，但节省存储空间

### Q: 如何处理编解码器版本升级？

**A:**

1. 使用版本化编解码器
2. 实现向后兼容的解码逻辑
3. 在应用更新时进行数据迁移
4. 保留旧版本数据的读取能力

### Q: 加密密钥如何安全管理？

**A:**

- 不要硬编码密钥
- 使用平台安全存储 (Keychain/Keystore)
- 考虑密钥轮换策略
- 对不同数据使用不同密钥

### Q: 编解码器可以嵌套使用吗？

**A:** 可以，但要注意顺序：

```dart
// 压缩后再加密
final codec = CombinedCodec(compressCodec, encryptCodec);
```

## 下一步

掌握了编解码器和安全特性后，第 07 章将介绍技术细节，包括存储格式、支持类型和资源，帮助您深入理解 Sembast 的内部机制。
