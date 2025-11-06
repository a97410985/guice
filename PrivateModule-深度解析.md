# Guice PrivateModule 深度解析

## 目錄
- [概述](#概述)
- [PrivateModule 解決的問題](#privatemodule-解決的問題)
- [可見性控制實作機制](#可見性控制實作機制)
- [核心 API](#核心-api)
- [使用範例](#使用範例)
- [進階特性](#進階特性)
- [關鍵約束和規則](#關鍵約束和規則)
- [實際應用場景](#實際應用場景)
- [核心實作文件](#核心實作文件)

---

## 概述

**PrivateModule** 是 Guice 提供的一個抽象類，用於創建具有**封裝性和可見性控制**的依賴注入模組。它允許模組隱藏內部實作細節，只公開必要的綁定給外部使用。

**位置**: `core/src/com/google/inject/PrivateModule.java`

**定義**:
```java
public abstract class PrivateModule implements Module {
  protected abstract void configure();
  // ...
}
```

---

## PrivateModule 解決的問題

### 1. 綁定封裝 (Binding Encapsulation)
隱藏模組內部的實作細節綁定，防止外部直接訪問內部組件。

**問題場景**:
```java
// 沒有 PrivateModule 的情況
public class DatabaseModule extends AbstractModule {
  @Override
  protected void configure() {
    bind(DataSource.class).to(HikariDataSource.class);
    bind(ConnectionPool.class).to(ConnectionPoolImpl.class);
    bind(Database.class).to(DatabaseImpl.class);
  }
}

// 問題：外部可以直接注入 DataSource 和 ConnectionPool
// 這些應該是內部實作細節！
```

**使用 PrivateModule 解決**:
```java
public class DatabaseModule extends PrivateModule {
  @Override
  protected void configure() {
    // 內部實作細節 - 保持私有
    bind(DataSource.class).to(HikariDataSource.class);
    bind(ConnectionPool.class).to(ConnectionPoolImpl.class);

    // 公開 API - 只公開這個
    bind(Database.class).to(DatabaseImpl.class);
    expose(Database.class);
  }
}

// 結果：外部只能注入 Database，無法訪問 DataSource 和 ConnectionPool
```

### 2. 命名空間隔離 (Namespace Isolation)
允許不同模組綁定相同的類型而不會產生衝突。

**問題場景**:
```java
// Module A 需要一個用於主資料庫的 String 配置
// Module B 需要一個用於快取的 String 配置
// 沒有 PrivateModule，這會造成衝突
```

**解決方案**:
```java
// Module A
public class DatabaseModule extends PrivateModule {
  @Override
  protected void configure() {
    bind(String.class).annotatedWith(named("config"))
        .toInstance("db-config");  // 私有配置
    bind(Database.class).to(DatabaseImpl.class);
    expose(Database.class);
  }
}

// Module B
public class CacheModule extends PrivateModule {
  @Override
  protected void configure() {
    bind(String.class).annotatedWith(named("config"))
        .toInstance("cache-config");  // 私有配置，不衝突！
    bind(Cache.class).to(CacheImpl.class);
    expose(Cache.class);
  }
}
```

### 3. 兄弟模組隔離 (Sibling Isolation)
防止同級模組互相訪問對方的私有綁定。

**特性**:
- PrivateModule A 無法訪問 PrivateModule B 的私有綁定
- 只有公開 (exposed) 的綁定才能跨模組訪問
- 每個私有模組有自己獨立的綁定環境

### 4. 顯式公開 API
強制模組明確聲明哪些綁定是公開的，提高代碼可維護性。

**好處**:
- 清晰的模組邊界
- 防止意外依賴內部實作
- 易於重構內部實作而不影響外部

---

## 可見性控制實作機制

### 架構：分層 Injector

PrivateModule 使用**子 Injector**來實現可見性控制：

```
Root Injector (公開環境)
│
├── Public Binding: Foo
├── Public Binding: Bar
│
├── PrivateModule A (隔離的子 Injector)
│   ├── Private Binding: String@Named("config") = "A-config"
│   ├── Private Binding: InternalService
│   └── Exposed Binding: Foo → 對 Root 可見
│
└── PrivateModule B (隔離的子 Injector)
    ├── Private Binding: String@Named("config") = "B-config"  // 不衝突！
    ├── Private Binding: InternalCache
    └── Exposed Binding: Bar → 對 Root 可見
```

### 核心實作機制

**實作文件**: `core/src/com/google/inject/internal/PrivateElementProcessor.java`

**工作原理**:

1. **創建子 Injector**
   - 每個 PrivateModule 通過 `Binder.newPrivateBinder()` 獲得自己的子 injector
   - 子 injector 與父 injector 隔離

2. **綁定作用域**
   - 在私有模組中聲明的綁定僅限於該子 injector
   - 私有綁定對外部和兄弟模組不可見

3. **繼承關系**
   - 子 injector **繼承**所有父環境的綁定、類型轉換器、作用域和攔截器
   - 父 injector **無法訪問**子 injector 的私有綁定

4. **公開機制**
   - 只有明確 exposed 的綁定才能從父環境訪問
   - 公開的綁定在父環境中表現為 `ExposedBinding`

### 作用域隔離

**文檔引用** (`core/src/com/google/inject/PrivateModule.java:75-77`):
> "綁定的作用域僅限於其環境。在私有模組中綁定的單例對其環境是唯一的。但在不同私有模組中綁定相同類型會產生不同的實例。"

**範例**:
```java
// PrivateModule A
bind(ConnectionPool.class).to(PoolA.class).in(Singleton.class);

// PrivateModule B
bind(ConnectionPool.class).to(PoolB.class).in(Singleton.class);

// 結果：PoolA 和 PoolB 是兩個不同的單例實例
```

---

## 核心 API

### PrivateModule 類

**位置**: `core/src/com/google/inject/PrivateModule.java`

```java
public abstract class PrivateModule implements Module {

  /** 配置模組的綁定 */
  protected abstract void configure();

  /** 公開指定 Key 的綁定 */
  protected final <T> void expose(Key<T> key);

  /** 公開指定類型的綁定（可鏈式調用添加註解） */
  protected final AnnotatedElementBuilder expose(Class<?> type);
  protected final AnnotatedElementBuilder expose(TypeLiteral<?> type);

  /** 標準綁定方法 */
  protected final <T> AnnotatedBindingBuilder<T> bind(Class<T> clazz);
  protected final <T> AnnotatedBindingBuilder<T> bind(TypeLiteral<T> type);
  protected final <T> AnnotatedBindingBuilder<T> bind(Key<T> key);

  /** 安裝其他模組 */
  protected final void install(Module module);

  // ... 其他標準 Binder 方法
}
```

### 兩種公開綁定的方式

#### 方式 1：expose() 方法 (EDSL)

```java
public class FooModule extends PrivateModule {
  @Override
  protected void configure() {
    // 簡單公開
    bind(Foo.class).to(FooImpl.class);
    expose(Foo.class);

    // 帶註解公開
    bind(Bar.class).to(BarImpl.class);
    expose(Bar.class).annotatedWith(Transactional.class);

    // 使用 Key 公開
    expose(Key.get(Baz.class, named("special")));
  }
}
```

#### 方式 2：@Exposed 註解

**位置**: `core/src/com/google/inject/Exposed.java`

```java
public class FooModule extends PrivateModule {
  @Override
  protected void configure() {
    // 配置其他綁定...
  }

  @Provides
  @Exposed  // 使用註解公開
  public Foo provideFoo() {
    return new FooImpl();
  }

  @Provides
  @Exposed
  @Named("special")  // 可以與限定符一起使用
  public Bar provideSpecialBar() {
    return new SpecialBar();
  }
}
```

### PrivateBinder 接口

**位置**: `core/src/com/google/inject/PrivateBinder.java`

```java
public interface PrivateBinder extends Binder {
  /** 公開綁定 */
  void expose(Key<?> key);
  AnnotatedElementBuilder expose(Class<?> type);
  AnnotatedElementBuilder expose(TypeLiteral<?> type);

  /** 獲取私有環境中的元素 */
  PrivateElements getElements();
}
```

---

## 使用範例

### 基本使用

**來源**: `core/src/com/google/inject/PrivateModule.java:50-66`

```java
public class FooBarBazModule extends PrivateModule {
  protected void configure() {
    // 綁定並公開 Foo
    bind(Foo.class).to(RealFoo.class);
    expose(Foo.class);

    // 安裝另一個模組並公開特定綁定
    install(new TransactionalBarModule());
    expose(Bar.class).annotatedWith(Transactional.class);

    // 這些綁定是私有的，不會被公開
    bind(SomeImplementationDetail.class);
    install(new MoreImplementationDetailsModule());
  }

  @Provides
  @Exposed
  public Baz provideBaz() {
    return new SuperBaz();
  }
}
```

### 避免綁定衝突

**來源**: `core/test/com/google/inject/PrivateModuleTest.java:80-100`

```java
Injector injector = Guice.createInjector(
  new AbstractModule() {
    @Override
    protected void configure() {
      // 私有環境 A
      PrivateBinder bindA = binder().newPrivateBinder();
      bindA.bind(String.class).annotatedWith(named("a")).toInstance("i");
      bindA.expose(String.class).annotatedWith(named("a"));
      bindA.bind(String.class).annotatedWith(named("c"))
          .toInstance("private to A");  // 私有綁定

      // 私有環境 B
      PrivateBinder bindB = binder().newPrivateBinder();
      bindB.bind(String.class).annotatedWith(named("b")).toInstance("ii");
      bindB.expose(String.class).annotatedWith(named("b"));
      bindB.bind(String.class).annotatedWith(named("c"))
          .toInstance("private to B");  // 不衝突！
    }
  });

// A 和 B 都綁定了 String@Named("c")，但沒有衝突
assertEquals("i", injector.getInstance(Key.get(String.class, named("a"))));
assertEquals("ii", injector.getInstance(Key.get(String.class, named("b"))));
```

### 嵌套私有模組

**來源**: `core/test/com/google/inject/PrivateModuleTest.java:302-322`

```java
public void testNestedPrivateModules() {
  Injector injector = Guice.createInjector(
    new PrivateModule() {
      @Override
      public void configure() {
        expose(String.class);

        // 私有模組可以安裝另一個私有模組
        install(new PrivateModule() {
          @Override
          public void configure() {
            bind(String.class).toInstance("nested");
            expose(String.class);
          }
        });
      }
    });

  assertEquals("nested", injector.getInstance(String.class));
}
```

### 公開與私有綁定之間的依賴

**來源**: `core/test/com/google/inject/PrivateModuleTest.java:394-431`

```java
Injector injector = Guice.createInjector(
  new PrivateModule() {
    @Provides
    @Exposed
    @Named("a")
    String provideA() {
      return "A";
    }

    @Provides
    @Exposed
    @Named("abc")
    String provideAbc(@Named("ab") String ab) {
      return ab + "C";
    }
  },
  new AbstractModule() {
    @Provides
    @Named("ab")
    String provideAb(@Named("a") String a) {  // 依賴私有模組公開的 "a"
      return a + "B";
    }
  });

// 依賴解析跨越邊界
assertEquals("ABC", injector.getInstance(Key.get(String.class, named("abc"))));
```

---

## 進階特性

### SPI (Service Provider Interface) 訪問

Guice 提供了 SPI 接口來檢查私有模組的內部結構。

#### ExposedBinding

**位置**: `core/src/com/google/inject/spi/ExposedBinding.java`

```java
public interface ExposedBinding<T> extends Binding<T>, HasDependencies {
  /** 返回包含原始綁定的封閉環境 */
  PrivateElements getPrivateElements();

  /** 不支持 applyTo，因為公開綁定不能重新應用 */
  void applyTo(Binder binder);  // 拋出 UnsupportedOperationException
}
```

#### PrivateElements

**位置**: `core/src/com/google/inject/spi/PrivateElements.java`

```java
public interface PrivateElements extends Element {
  /** 私有環境中的所有配置元素 */
  List<Element> getElements();

  /** 托管這些私有元素的子 injector */
  Injector getInjector();

  /** 從此環境公開的所有 Key */
  Set<Key<?>> getExposedKeys();

  /** 獲取特定 Key 的公開語句的來源位置 */
  Object getExposedSource(Key<?> key);
}
```

#### 使用 SPI 訪問私有綁定

**來源**: `core/test/com/google/inject/PrivateModuleTest.java:556-583`

```java
public void testSpiAccess() {
  Injector injector = Guice.createInjector(
    new PrivateModule() {
      @Override
      public void configure() {
        bind(String.class).annotatedWith(named("a")).toInstance("private");
        bind(String.class).annotatedWith(named("b")).toInstance("exposed");
        expose(String.class).annotatedWith(named("b"));
      }
    });

  // 訪問公開的綁定
  ExposedBinding<?> binding = (ExposedBinding<?>)
      injector.getBinding(Key.get(String.class, Names.named("b")));

  PrivateElements privateElements = binding.getPrivateElements();

  // 通過私有 injector 可以訪問私有綁定！
  Injector privateInjector = privateElements.getInjector();
  assertEquals("private",
      privateInjector.getInstance(Key.get(String.class, Names.named("a"))));

  // 驗證公開的 Key
  assertEquals(
      ImmutableSet.of(Key.get(String.class, Names.named("b"))),
      privateElements.getExposedKeys());
}
```

### @Exposed 註解的限制

**來源**: `core/test/com/google/inject/PrivateModuleTest.java:102-140`

`@Exposed` 註解**只能在 PrivateModule 中使用**。在普通模組中使用會拋出 `CreationException`：

```java
// 錯誤用法
public class RegularModule extends AbstractModule {
  @Provides
  @Exposed  // ❌ 錯誤！不在 PrivateModule 中
  String provideString() {
    return "test";
  }
}

// 正確用法
public class PrivateModuleExample extends PrivateModule {
  @Provides
  @Exposed  // ✅ 正確
  String provideString() {
    return "test";
  }
}
```

---

## 關鍵約束和規則

### 1. 父子綁定不能衝突

**來源**: `core/src/com/google/inject/Injector.java:220-222`

> "任何 Key 都不能同時被 injector 及其祖先綁定。這包括即時綁定（just-in-time bindings）。"

```java
// ❌ 錯誤
Injector injector = Guice.createInjector(
  new AbstractModule() {
    @Override
    protected void configure() {
      bind(String.class).toInstance("parent");

      install(new PrivateModule() {
        @Override
        protected void configure() {
          bind(String.class).toInstance("child");  // 衝突！
          expose(String.class);
        }
      });
    }
  });
```

### 2. 兄弟模組公開相同綁定會衝突

**來源**: `core/test/com/google/inject/PrivateModuleTest.java:206-234`

```java
// ❌ 錯誤
Injector injector = Guice.createInjector(
  new PrivateModule() {
    @Override
    protected void configure() {
      bind(String.class).toInstance("A");
      expose(String.class);  // 公開
    }
  },
  new PrivateModule() {
    @Override
    protected void configure() {
      bind(String.class).toInstance("B");
      expose(String.class);  // 衝突！兩個兄弟都公開了 String
    }
  });
```

### 3. 必須先綁定才能公開

**來源**: `core/test/com/google/inject/PrivateModuleTest.java:236-261`

```java
// ❌ 錯誤
public class BadModule extends PrivateModule {
  @Override
  protected void configure() {
    expose(String.class);  // 錯誤！沒有綁定 String
  }
}
```

### 4. 作用域是環境獨立的

**來源**: `core/src/com/google/inject/PrivateModule.java:75-77`

```java
// 私有模組 A
public class ModuleA extends PrivateModule {
  @Override
  protected void configure() {
    bind(Service.class).to(ServiceImpl.class).in(Singleton.class);
    expose(Service.class);
  }
}

// 私有模組 B
public class ModuleB extends PrivateModule {
  @Override
  protected void configure() {
    bind(Service.class).to(ServiceImpl.class).in(Singleton.class);
    expose(Service.class);
  }
}

// ModuleA 和 ModuleB 各有自己的 Service 單例實例
```

### 5. @Exposed 只能用於 PrivateModule

如前所述，在普通模組中使用 `@Exposed` 會導致 `CreationException`。

---

## 實際應用場景

### 場景 1：資料庫模組

```java
public class DatabaseModule extends PrivateModule {
  @Override
  protected void configure() {
    // 實作細節 - 保持私有
    bind(DataSource.class).to(HikariDataSource.class).in(Singleton.class);
    bind(ConnectionPool.class).to(ConnectionPoolImpl.class);
    bind(TransactionManager.class).to(TransactionManagerImpl.class);

    // 公開 API
    bind(Database.class).to(DatabaseImpl.class);
    expose(Database.class);
  }

  @Provides
  @Exposed
  Database provideTransactionalDatabase(
      Database db,
      TransactionManager tm) {
    return new TransactionalDatabase(db, tm);
  }
}
```

**好處**:
- 用戶只能注入 `Database`
- 無法直接訪問 `DataSource`、`ConnectionPool` 等內部組件
- 內部實作可以自由更改而不影響外部

### 場景 2：多租戶應用

```java
public class TenantModule extends PrivateModule {
  private final String tenantId;

  public TenantModule(String tenantId) {
    this.tenantId = tenantId;
  }

  @Override
  protected void configure() {
    // 每個租戶有自己的配置
    bind(String.class).annotatedWith(named("tenantId")).toInstance(tenantId);
    bind(String.class).annotatedWith(named("dbUrl"))
        .toInstance("jdbc://db-" + tenantId);

    // 租戶特定的服務
    bind(TenantService.class).to(TenantServiceImpl.class);
    expose(TenantService.class);
  }
}

// 使用
Injector injector = Guice.createInjector(
  new TenantModule("tenant-A"),
  new TenantModule("tenant-B")  // 不衝突！
);
```

### 場景 3：插件系統

```java
public abstract class PluginModule extends PrivateModule {
  @Override
  protected void configure() {
    // 插件內部綁定
    configurePlugin();

    // 公開插件接口
    expose(Plugin.class);
  }

  protected abstract void configurePlugin();
}

// 插件 A
public class PluginAModule extends PluginModule {
  @Override
  protected void configurePlugin() {
    bind(Plugin.class).to(PluginA.class);
    bind(InternalServiceA.class);  // 私有
  }
}

// 插件 B
public class PluginBModule extends PluginModule {
  @Override
  protected void configurePlugin() {
    bind(Plugin.class).to(PluginB.class);
    bind(InternalServiceB.class);  // 私有，不與 A 衝突
  }
}
```

### 場景 4：測試環境隔離

```java
public class TestDatabaseModule extends PrivateModule {
  @Override
  protected void configure() {
    // 使用內存資料庫進行測試
    bind(DataSource.class).toInstance(new H2DataSource());

    // 公開相同的 Database 接口
    bind(Database.class).to(TestDatabase.class);
    expose(Database.class);
  }
}

// 測試中輕鬆替換
Injector testInjector = Guice.createInjector(
  new TestDatabaseModule(),  // 使用測試資料庫
  new ServiceModule()         // 其他模組不變
);
```

---

## 核心實作文件

### 主要文件列表

| 文件路徑 | 說明 |
|---------|------|
| `core/src/com/google/inject/PrivateModule.java` | PrivateModule 抽象基類 |
| `core/src/com/google/inject/PrivateBinder.java` | 私有環境綁定接口 |
| `core/src/com/google/inject/Exposed.java` | @Exposed 註解定義 |
| `core/src/com/google/inject/spi/ExposedBinding.java` | 公開綁定的 SPI 接口 |
| `core/src/com/google/inject/spi/PrivateElements.java` | 私有元素的 SPI 接口 |
| `core/src/com/google/inject/internal/ExposedBindingImpl.java` | ExposedBinding 實作 |
| `core/src/com/google/inject/internal/PrivateElementsImpl.java` | PrivateElements 實作 |
| `core/src/com/google/inject/internal/PrivateElementProcessor.java` | 處理私有元素的核心邏輯 |
| `core/test/com/google/inject/PrivateModuleTest.java` | 完整的測試套件 |

### PrivateElementProcessor 核心邏輯

**位置**: `core/src/com/google/inject/internal/PrivateElementProcessor.java`

這個處理器負責：
1. 創建子 Injector
2. 處理私有綁定
3. 處理公開綁定
4. 建立父子 Injector 之間的關聯

---

## 總結

### PrivateModule 的核心價值

1. **封裝性**: 隱藏實作細節，只公開必要的 API
2. **模組化**: 創建可重用、獨立的模組
3. **避免衝突**: 允許不同模組使用相同的綁定而不衝突
4. **清晰邊界**: 顯式聲明模組的公開 API
5. **可測試性**: 易於為不同環境創建替代實作

### 最佳實踐

1. **最小公開原則**: 只公開必要的綁定
2. **清晰命名**: 使用描述性的模組名稱
3. **文檔化**: 記錄公開的 API 和預期用途
4. **避免過度嵌套**: 保持私有模組層次結構簡單
5. **測試隔離**: 為測試提供替代的私有模組實作

### 何時使用 PrivateModule

**適合使用**:
- 構建可重用的庫模組
- 需要隱藏實作細節
- 多個模組可能綁定相同類型
- 需要創建獨立的子系統

**不適合使用**:
- 簡單的應用配置
- 所有綁定都應該公開
- 過度使用會增加複雜性

---

## 參考資源

- [Guice 官方文檔](https://github.com/google/guice/wiki)
- [PrivateModule JavaDoc](https://google.github.io/guice/api-docs/latest/javadoc/com/google/inject/PrivateModule.html)
- Guice 源碼: `core/src/com/google/inject/PrivateModule.java`
- 測試範例: `core/test/com/google/inject/PrivateModuleTest.java`

---

**文件版本**: 1.0
**最後更新**: 2025-11-06
**適用 Guice 版本**: 7.0+
