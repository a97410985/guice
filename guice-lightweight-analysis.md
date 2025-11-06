# Guice 輕量級特性深度分析

## 目錄
- [一、Guice 的「輕量級」體現](#一guice-的輕量級體現)
- [二、功能完整性與框架簡潔性的平衡](#二功能完整性與框架簡潔性的平衡)
- [三、關鍵設計原則](#三關鍵設計原則)
- [四、核心架構詳解](#四核心架構詳解)
- [五、總結](#五總結)

---

## 一、Guice 的「輕量級」體現

### 1. 極簡的核心 API

Guice 的核心只有 **5 個主要接口**：

| 接口 | 職責 | 文件位置 |
|------|------|----------|
| **`Injector`** | DI 容器主入口 | `core/src/com/google/inject/Injector.java` |
| **`Module`** | 配置模塊（僅一個方法：`configure(Binder)`） | `core/src/com/google/inject/Module.java` |
| **`Binder`** | 配置收集器，提供流暢 API | `core/src/com/google/inject/Binder.java` |
| **`Provider<T>`** | 實例提供者，支持懶加載 | `core/src/com/google/inject/Provider.java` |
| **`Key<T>`** | 綁定標識符（類型 + 可選註解） | `core/src/com/google/inject/Key.java` |

**統計數據**：
- 主包中只有 **28 個核心類/接口**
- API 表面極小，學習成本低
- 總計 260 個 Java 文件（包含內部實現和 SPI）

**示例 - 最簡單的使用**：
```java
// 1. 定義模塊
public class MyModule extends AbstractModule {
    @Override
    protected void configure() {
        bind(Service.class).to(ServiceImpl.class);
    }
}

// 2. 創建注入器
Injector injector = Guice.createInjector(new MyModule());

// 3. 獲取實例
Service service = injector.getInstance(Service.class);
```

### 2. 零 XML 配置

**完全基於 Java 註解**：
- `@Inject` - 標記注入點（構造器、字段、方法）
- `@Provides` - 工廠方法
- `@Singleton` - 單例作用域
- `@Named` - 簡單的字符串區分器

**優勢**：
- ✅ 類型安全，編譯期檢查
- ✅ 無 XML 解析開銷
- ✅ 代碼即配置，無需額外學習配置語言
- ✅ IDE 支持良好（重構、跳轉、自動完成）

**對比傳統 XML 配置**：
```xml
<!-- 傳統 Spring XML（繁瑣） -->
<bean id="service" class="com.example.ServiceImpl">
    <property name="dependency" ref="dependency"/>
</bean>
```

```java
// Guice 方式（簡潔）
@Inject
public ServiceImpl(Dependency dependency) {
    this.dependency = dependency;
}
```

### 3. 最小依賴

僅依賴 **4 個核心庫**：

| 依賴 | 用途 | 類型 |
|------|------|------|
| `jakarta.inject-api` | 標準 JSR-330 注入註解 | 必需 |
| `aopalliance` | AOP Alliance 標準接口 | 必需 |
| `guava` | Google 集合庫和工具 | 必需 |
| `jspecify` | 空值註解支持 | 必需 |
| `asm` | 字節碼生成（可選） | 可選 |

**無臃腫依賴**：
- 不依賴大型應用服務器
- 不依賴 ORM 框架
- 不依賴特定日誌框架

### 4. 內存高效

#### 即時（JIT）綁定
```java
// 無需顯式綁定，Guice 自動處理
public class ServiceImpl {
    @Inject
    public ServiceImpl(Dependency dep) { }
}

// 自動創建綁定，只在首次請求時
Service service = injector.getInstance(ServiceImpl.class);
```

#### 作用域策略
```java
// 無作用域 = 每次創建新實例，框架不保留引用
bind(Service.class).to(ServiceImpl.class);  // NO_SCOPE

// 單例 = 全局只有一個實例
bind(Service.class).to(ServiceImpl.class).in(Singleton.class);
```

**內存優化機制**：
- **無作用域**：實例創建後框架立即忘記，由 GC 管理
- **分層注入器**：子注入器共享父綁定，減少內存重複
- **弱引用緩存**：`WeakKeySet` 自動清理不再使用的綁定

#### 分層注入器示例
```java
// 父注入器
Injector parent = Guice.createInjector(new CommonModule());

// 子注入器共享父綁定
Injector child = parent.createChildInjector(new SpecificModule());
```

### 5. 性能優化

#### 字節碼生成 - 零反射
```java
// Guice 在運行時生成高效的字節碼
// 避免反射調用的性能開銷
public class ServiceImpl$$FastClassByGuice {
    public Object newInstance(int index, Object[] args) {
        // 直接調用構造器，無反射
        return new ServiceImpl((Dependency) args[0]);
    }
}
```

**性能對比**：
- 反射調用：~100-200 ns
- 字節碼生成：~10-20 ns（接近直接 new）

#### 三種執行階段

| 階段 | 特點 | 適用場景 |
|------|------|----------|
| **`TOOL`** | 最小化操作，不驗證 | IDE 插件、靜態分析 |
| **`DEVELOPMENT`** | 快速啟動，延遲驗證（默認） | 本地開發 |
| **`PRODUCTION`** | 預先驗證所有綁定，提早發現錯誤 | 生產環境 |

```java
// 開發環境：快速啟動
Injector dev = Guice.createInjector(
    Stage.DEVELOPMENT,
    new MyModule()
);

// 生產環境：嚴格驗證
Injector prod = Guice.createInjector(
    Stage.PRODUCTION,
    new MyModule()
);
```

### 6. 清晰的設計哲學

#### 來自 README 的核心理念

> **"Guice is not a kitchen sink"**
> （Guice 不是廚房水槽 - 不是什麼都往裡面塞）

**特性篩選標準**：
- ✅ 每個功能需要有 **≥3 個真實使用案例**才會加入
- ✅ 主動排除"看起來不錯但沒必要"的特性
- ✅ 代碼應該在不使用工具的情況下也能理解

**其他核心原則**：
1. **清晰的邊界**：APIs → Implementations → Modules → Applications
2. **最小驚訝原則**：行為符合直覺
3. **優秀的錯誤消息**：額外付出努力提供有用的診斷信息
4. **類型安全優先**：利用 Java 類型系統而非字符串配置

---

## 二、功能完整性與框架簡潔性的平衡

### 1. 分層架構設計

```
┌─────────────────────────────────────────────┐
│       核心 API（簡潔 - 28 個類）             │
│  Injector, Module, Binder, Provider, Key    │
│           ↓ 用戶只需了解這一層                │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│    內部實現（隱藏複雜性 - ~70 個類）          │
│  BindingImpl, ConstructorInjector, etc.     │
│          對用戶完全透明                       │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│      SPI 擴展接口（功能完整 - 51 個類）       │
│  Elements, Visitors, Listeners, etc.        │
│    高級用戶、工具開發者使用                   │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│     可選擴展模塊（按需使用）                  │
│  Multibindings, AssistedInject, Servlet     │
└─────────────────────────────────────────────┘
```

#### 核心包結構

```
/core/src/com/google/inject/
├── [主包] - 28 個核心接口（用戶直接使用）
│   ├── Guice.java               # 入口工廠
│   ├── Injector.java            # 主容器接口
│   ├── Module.java              # 配置模塊
│   ├── Binder.java              # 綁定 DSL
│   ├── Provider.java            # 實例提供者
│   ├── Key.java                 # 綁定鍵
│   ├── AbstractModule.java      # 便利基類
│   ├── Scope.java               # 作用域抽象
│   └── 註解（@Inject, @Singleton 等）
│
├── /internal/ - ~70 個實現類（對用戶透明）
│   ├── InternalInjectorCreator.java
│   ├── BindingImpl.java
│   ├── ConstructorInjector.java
│   ├── SingletonScope.java
│   ├── BytecodeGen.java
│   └── 總計 ~23,251 行代碼
│
├── /spi/ - 51 個 SPI 類（高級用戶、工具開發者）
│   ├── Elements.java            # 模塊自省
│   ├── Binding*.java            # 各種綁定類型
│   ├── *Visitor.java            # 訪問者模式
│   ├── TypeListener.java        # 生命週期鉤子
│   └── ProvisionListener.java
│
├── /binder/ - 7 個綁定構建器（流暢 API）
│   ├── LinkedBindingBuilder.java
│   ├── ScopedBindingBuilder.java
│   └── AnnotatedBindingBuilder.java
│
└── /multibindings/ - 15 個擴展（可選）
    ├── Multibinder.java         # 集合綁定
    ├── MapBinder.java           # Map 綁定
    └── OptionalBinder.java      # Optional 綁定
```

### 2. 通過 SPI 實現擴展而非膨脹

#### SPI（服務提供接口）的強大能力

**模塊自省**（`Elements.java:712`）：
```java
// 靜態分析模塊配置
List<Element> elements = Elements.getElements(new MyModule());

for (Element element : elements) {
    element.acceptVisitor(new DefaultElementVisitor<Void>() {
        @Override
        public <T> Void visit(Binding<T> binding) {
            System.out.println("Found binding: " + binding.getKey());
            return null;
        }
    });
}
```

**類型安全的綁定訪問**（Visitor 模式）：
```java
// 無需反射，編譯期類型檢查
binding.acceptTargetVisitor(new DefaultBindingTargetVisitor<T, Void>() {
    @Override
    public Void visit(ConstructorBinding<? extends T> binding) {
        InjectionPoint point = binding.getConstructor();
        // 處理構造器綁定
        return null;
    }

    @Override
    public Void visit(ProviderBinding<? extends T> binding) {
        // 處理提供者綁定
        return null;
    }
});
```

**生命週期鉤子**：
```java
// 監聽類型綁定
bindListener(Matchers.any(), new TypeListener() {
    public <I> void hear(TypeLiteral<I> type, TypeEncounter<I> encounter) {
        System.out.println("Binding type: " + type);
    }
});

// 監聽實例創建
bindListener(Matchers.any(), new ProvisionListener() {
    public <T> void onProvision(ProvisionInvocation<T> provision) {
        System.out.println("Creating instance: " + provision.getBinding().getKey());
    }
});
```

**自定義 @Provides 掃描器**：
```java
// 擴展 @Provides 機制
public class CustomScanner extends ModuleAnnotatedMethodScanner {
    @Override
    public Set<? extends Class<? extends Annotation>> annotationClasses() {
        return ImmutableSet.of(MyCustomProvides.class);
    }

    @Override
    public <T> Key<T> prepareMethod(Binder binder,
                                     Annotation annotation,
                                     Key<T> key,
                                     InjectionPoint injectionPoint) {
        // 自定義處理邏輯
        return key;
    }
}
```

**優勢總結**：
- ✅ 核心 API 保持簡潔
- ✅ 工具和擴展通過 SPI 構建
- ✅ 不污染用戶代碼
- ✅ 類型安全（Visitor 模式）

### 3. 可選功能設計

#### 核心功能（必需，內置）

| 功能 | 說明 |
|------|------|
| 基本依賴注入 | 構造器、字段、方法注入 |
| 作用域管理 | Singleton, No Scope |
| 提供者綁定 | `Provider<T>` 支持 |
| 類型字面量 | `TypeLiteral<T>` 泛型支持 |
| 鏈式綁定 | `.to()`, `.toProvider()`, `.toInstance()` |

#### 可選功能（按需啟用）

| 功能 | 模塊 | 啟用方式 |
|------|------|----------|
| AOP 方法攔截 | 核心 | `bindInterceptor(...)` |
| Private Modules | 核心 | `new PrivateModule() { ... }` |
| 集合綁定 | Multibindings | `Multibinder.newSetBinder(...)` |
| Map 綁定 | Multibindings | `MapBinder.newMapBinder(...)` |
| Optional 綁定 | Multibindings | `OptionalBinder.newOptionalBinder(...)` |
| 輔助注入 | AssistedInject | `FactoryModuleBuilder` |
| Servlet 支持 | Servlet 擴展 | `GuiceServletContextListener` |

**示例 - 可選 AOP**：
```java
// 只在需要時啟用 AOP
bindInterceptor(
    Matchers.any(),                          // 匹配所有類
    Matchers.annotatedWith(Transactional.class), // 匹配 @Transactional 方法
    new TransactionInterceptor()             // 攔截器
);
```

**示例 - 可選 Multibindings**：
```java
// 集合綁定（插件系統常用）
Multibinder<Plugin> multibinder = Multibinder.newSetBinder(binder(), Plugin.class);
multibinder.addBinding().to(PluginA.class);
multibinder.addBinding().to(PluginB.class);

// 注入所有插件
@Inject
public PluginManager(Set<Plugin> plugins) {
    this.plugins = plugins;
}
```

### 4. 智能默認 + 靈活配置

#### 開箱即用（零配置）

```java
// 1. 最簡單的使用
public class Service {
    @Inject
    public Service(Dependency dep) { }  // 自動注入
}

Injector injector = Guice.createInjector();  // 無需模塊
Service service = injector.getInstance(Service.class);  // JIT 綁定
```

#### 漸進式配置（按需調整）

```java
// 2. 添加顯式綁定
Injector injector = Guice.createInjector(new Module() {
    public void configure(Binder binder) {
        binder.bind(Service.class).to(ServiceImpl.class);
    }
});
```

```java
// 3. 添加作用域
binder.bind(Service.class)
      .to(ServiceImpl.class)
      .in(Singleton.class);  // 單例
```

```java
// 4. 添加註解區分
binder.bind(Service.class)
      .annotatedWith(Names.named("special"))
      .to(SpecialServiceImpl.class);
```

```java
// 5. 完整配置（生產環境）
Injector injector = Guice.createInjector(
    Stage.PRODUCTION,                    // 執行階段
    new MainModule(),
    new DatabaseModule(),
    new PrivateModule() {                // 私有模塊
        @Override
        protected void configure() {
            bind(InternalService.class).to(InternalServiceImpl.class);
            expose(PublicService.class); // 暴露公共 API
        }
    }
);
```

### 5. 隱式 vs 顯式綁定平衡

#### 隱式綁定（便利性）

```java
// 1. @ImplementedBy 註解
@ImplementedBy(ServiceImpl.class)
public interface Service { }

// 無需顯式綁定，自動使用 ServiceImpl
injector.getInstance(Service.class);
```

```java
// 2. @ProvidedBy 註解
@ProvidedBy(ServiceProvider.class)
public interface Service { }

// 自動使用 ServiceProvider 創建實例
```

```java
// 3. JIT 綁定（Just-In-Time）
public class ConcreteService {
    @Inject
    public ConcreteService(Dependency dep) { }
}

// 無需顯式綁定，Guice 自動處理
injector.getInstance(ConcreteService.class);
```

**隱式綁定的優勢**：
- ✅ 快速原型開發
- ✅ 減少樣板代碼
- ✅ 適合小型項目

#### 顯式綁定（可控性）

```java
// 1. 基本綁定
bind(Service.class).to(ServiceImpl.class);

// 2. 提供者綁定
bind(Service.class).toProvider(ServiceProvider.class);

// 3. 實例綁定
bind(Service.class).toInstance(new ServiceImpl());

// 4. 構造器綁定
bind(Service.class).toConstructor(ServiceImpl.class.getConstructor(Dependency.class));

// 5. 提供者方法（@Provides）
@Provides
Service provideService(Dependency dep) {
    return new ServiceImpl(dep);
}
```

**顯式綁定的優勢**：
- ✅ 配置集中管理
- ✅ 更好的測試支持（易於 Mock）
- ✅ 清晰的依賴關係
- ✅ 適合大型項目

#### 最佳實踐建議

| 場景 | 推薦方式 | 原因 |
|------|----------|------|
| 接口與實現 | 顯式綁定 | 便於切換實現 |
| 具體類（無接口） | 隱式綁定（JIT） | 簡化配置 |
| 複雜構造邏輯 | @Provides 方法 | 靈活性高 |
| 第三方類 | 顯式綁定 | 無法添加註解 |
| 測試環境 | 顯式綁定 | 易於替換 Mock |

### 6. 流暢 API（EDSL）降低複雜性

#### 嵌入式領域特定語言（Embedded DSL）

**傳統方式 vs Guice 方式**：

```java
// 傳統方式：多個方法調用
Binding<Service> binding = new BindingImpl<>(Service.class);
binding.setTarget(ServiceImpl.class);
binding.setScope(Singleton.class);
binding.setAnnotation(Names.named("special"));
binder.addBinding(binding);
```

```java
// Guice EDSL：鏈式調用，一氣呵成
bind(Service.class)
    .annotatedWith(Names.named("special"))
    .to(ServiceImpl.class)
    .in(Singleton.class);
```

#### 類型安全的鏈式 API

**綁定構建器的類型演化**：
```java
// 1. AnnotatedBindingBuilder<T>
bind(Service.class)
    ↓
// 2. LinkedBindingBuilder<T>
    .annotatedWith(Names.named("special"))
    ↓
// 3. ScopedBindingBuilder
    .to(ServiceImpl.class)
    ↓
// 4. void
    .in(Singleton.class);
```

**編譯期保證正確順序**：
```java
// ✅ 正確：annotatedWith() 在 to() 之前
bind(Service.class).annotatedWith(...).to(ServiceImpl.class);

// ❌ 編譯錯誤：to() 返回的類型沒有 annotatedWith() 方法
bind(Service.class).to(ServiceImpl.class).annotatedWith(...);
```

#### 常見綁定模式

**1. 簡單綁定**：
```java
bind(Service.class).to(ServiceImpl.class);
```

**2. 單例綁定**：
```java
bind(Service.class).to(ServiceImpl.class).in(Singleton.class);
// 或
bind(Service.class).to(ServiceImpl.class).asEagerSingleton();
```

**3. 命名綁定**：
```java
bind(Database.class)
    .annotatedWith(Names.named("mysql"))
    .to(MySQLDatabase.class);

bind(Database.class)
    .annotatedWith(Names.named("postgres"))
    .to(PostgresDatabase.class);

// 注入時指定
@Inject
public Service(@Named("mysql") Database db) { }
```

**4. 實例綁定**：
```java
bind(Config.class).toInstance(new Config("prod"));
```

**5. 提供者綁定**：
```java
bind(Connection.class)
    .toProvider(ConnectionProvider.class)
    .in(Singleton.class);  // 提供者是單例，但每次調用 get() 可能返回新實例
```

**6. 常量綁定**：
```java
bindConstant().annotatedWith(Names.named("port")).to(8080);
bindConstant().annotatedWith(Names.named("hostname")).to("localhost");

// 注入
@Inject
public Server(@Named("port") int port, @Named("hostname") String host) { }
```

### 7. 錯誤處理的平衡

#### 簡潔的異常層次

```
Throwable
    ↓
Exception
    ↓
RuntimeException
    ↓
┌─────────────────────────────┐
│   ConfigurationException     │  ← 配置錯誤（編程錯誤）
├─────────────────────────────┤
│   CreationException          │  ← 注入器創建失敗
├─────────────────────────────┤
│   ProvisionException         │  ← 運行時創建失敗
└─────────────────────────────┘
```

**異常說明**：

| 異常類型 | 觸發時機 | 示例 |
|----------|----------|------|
| `ConfigurationException` | 綁定配置錯誤 | 重複綁定、循環依賴 |
| `CreationException` | 注入器構造失敗 | 缺失綁定、作用域不一致 |
| `ProvisionException` | 實例創建失敗 | 構造器拋出異常 |

#### 詳細的錯誤消息

**示例 1：缺失綁定**
```
1) No implementation for com.example.Service was bound.
  while locating com.example.Service
    for parameter 0 at com.example.Controller.<init>(Controller.java:15)
  while locating com.example.Controller

1 error
```

**示例 2：循環依賴**
```
1) Circular dependency detected:
  → com.example.A (via @Inject constructor)
      ↓
    com.example.B (via @Inject constructor)
      ↓
    com.example.A (via @Inject constructor)

1 error
```

**示例 3：作用域不一致**
```
1) Cannot inject a scoped binding with no scope into a singleton.
  Binding: com.example.Service
  Scope: RequestScoped
  Injected into: com.example.SingletonController

1 error
```

#### 錯誤收集機制

```java
// Guice 會收集所有錯誤，一次性報告
Injector injector = Guice.createInjector(new Module() {
    public void configure(Binder binder) {
        bind(ServiceA.class).to(ServiceAImpl.class);
        bind(ServiceB.class).to(ServiceBImpl.class);  // 缺失依賴
        bind(ServiceC.class).to(ServiceCImpl.class);  // 缺失依賴
    }
});

// 輸出：
// 1) No implementation for DependencyB was bound...
// 2) No implementation for DependencyC was bound...
// 2 errors
```

**優勢**：
- ✅ 不會在第一個錯誤就停止
- ✅ 開發者可以一次性修復所有問題
- ✅ 提高開發效率

### 8. 核心小，生態大

#### 核心 JAR 包

```
guice-<version>.jar
├── com.google.inject (核心)
├── com.google.inject.binder (綁定 API)
├── com.google.inject.internal (實現細節)
├── com.google.inject.spi (SPI)
└── com.google.inject.util (工具)

大小：~700 KB（無依賴）
     ~5 MB（含 Guava 等依賴）
```

#### 官方擴展

| 擴展 | 功能 | JAR 包 |
|------|------|--------|
| **guice-assistedinject** | 工廠模式支持 | `guice-assistedinject-<version>.jar` |
| **guice-servlet** | Servlet/Filter 注入 | `guice-servlet-<version>.jar` |
| **guice-persist** | JPA/Hibernate 集成 | `guice-persist-<version>.jar` |
| **guice-multibindings** | 集合/Map 綁定 | 已包含在核心 |
| **guice-throwingproviders** | 可拋異常的提供者 | `guice-throwingproviders-<version>.jar` |

#### 第三方集成

**Web 框架**：
- Guice Servlet（官方）
- Dropwizard + Guice
- Play Framework + Guice

**持久化**：
- Guice Persist（官方 JPA 支持）
- MyBatis + Guice

**測試**：
- JUnit + Guice
- TestNG + Guice

**其他**：
- Jersey + Guice（REST API）
- Sitebricks（Web 框架）
- Peaberry（OSGi 集成）

#### 工具支持

**IDE 插件**：
- IntelliJ IDEA：內置支持
- Eclipse：通過 SPI 集成

**構建工具**：
- Maven Central：官方發布
- Gradle：無縫集成

**監控工具**：
- 通過 SPI 可以構建：
  - 依賴關係可視化
  - 綁定分析工具
  - 性能監控

---

## 三、關鍵設計原則

### 1. 特性篩選標準

#### 嚴格的准入門檻

每個新功能必須滿足：

```
┌─────────────────────────────────────┐
│  1. 有 ≥3 個真實使用案例             │
│     （不是"或許有人會用"）            │
├─────────────────────────────────────┤
│  2. 不增加核心 API 複雜度            │
│     （可以通過 SPI 實現則不加入核心） │
├─────────────────────────────────────┤
│  3. 有清晰的語義和用途               │
│     （不引入歧義和困惑）              │
├─────────────────────────────────────┤
│  4. 與現有設計一致                   │
│     （不破壞整體架構）                │
└─────────────────────────────────────┘
```

#### 被拒絕的功能示例

**功能請求**：自動掃描 classpath 並註冊所有帶 `@Component` 的類

**拒絕理由**：
- ❌ 違反"顯式優於隱式"原則
- ❌ 啟動時間變慢（大型項目）
- ❌ 難以調試（不清楚哪些類被註冊）
- ❌ 可以通過 Module 顯式註冊達成

**替代方案**：
```java
// 顯式模塊
public class ServicesModule extends AbstractModule {
    @Override
    protected void configure() {
        bind(ServiceA.class);
        bind(ServiceB.class);
        bind(ServiceC.class);
    }
}
```

### 2. 清晰的邊界

#### 四層架構

```
┌──────────────────────────────────────────────┐
│  Layer 4: Applications（用戶應用）            │
│  - 使用注入的對象                             │
│  - 專注於業務邏輯                             │
├──────────────────────────────────────────────┤
│  Layer 3: Modules（配置模塊）                 │
│  - 定義綁定關係                               │
│  - 組織應用結構                               │
├──────────────────────────────────────────────┤
│  Layer 2: Implementations（實現類）           │
│  - 使用 @Inject 註解                          │
│  - 可被注入的類                               │
├──────────────────────────────────────────────┤
│  Layer 1: APIs（公共接口）                    │
│  - Injector, Module, Binder, Provider, Key   │
│  - 框架提供的 API                             │
└──────────────────────────────────────────────┘
```

#### 職責分離

**Module 的職責**：
- ✅ 定義綁定關係
- ✅ 組織應用結構
- ❌ **不應該**包含業務邏輯
- ❌ **不應該**創建實例（除非 @Provides 方法）

**實現類的職責**：
- ✅ 實現業務邏輯
- ✅ 聲明依賴（@Inject）
- ❌ **不應該**知道 Guice 的存在（除 @Inject 註解外）
- ❌ **不應該**直接使用 Injector

**應用代碼的職責**：
- ✅ 啟動注入器
- ✅ 獲取根對象
- ✅ 執行業務邏輯
- ❌ **不應該**頻繁調用 `injector.getInstance()`
- ❌ **不應該**傳遞 Injector 到處跑

### 3. 類型安全優先

#### 泛型支持

**問題**：Java 泛型擦除導致 `List<String>` 和 `List<Integer>` 在運行時無法區分

**Guice 解決方案**：`TypeLiteral<T>`

```java
// 綁定不同的 List 類型
bind(new TypeLiteral<List<String>>() {})
    .toInstance(Arrays.asList("a", "b", "c"));

bind(new TypeLiteral<List<Integer>>() {})
    .toInstance(Arrays.asList(1, 2, 3));

// 注入時類型安全
@Inject
public Service(List<String> names, List<Integer> ids) {
    // names 和 ids 是不同的綁定
}
```

**原理**：
```java
// TypeLiteral 通過匿名內部類捕獲泛型信息
TypeLiteral<List<String>> literal = new TypeLiteral<List<String>>() {};
Type type = literal.getType();  // 返回 List<String>，保留泛型參數
```

#### 編譯期檢查

**對比字符串配置**：

```xml
<!-- Spring XML：運行時才發現錯誤 -->
<bean id="service" class="com.example.Serrvice"> <!-- 拼寫錯誤 -->
    <property name="dependecy" ref="dep"/>         <!-- 拼寫錯誤 -->
</bean>
```

```java
// Guice：編譯期發現錯誤
bind(Service.class).to(Serrvice.class);  // ← 編譯錯誤：找不到類 Serrvice
```

#### Key 系統的類型安全

```java
// Key 結合類型和註解
Key<Database> mysqlKey = Key.get(Database.class, Names.named("mysql"));
Key<Database> postgresKey = Key.get(Database.class, Names.named("postgres"));

// 類型安全的獲取
Database mysql = injector.getInstance(mysqlKey);     // 返回 Database
Database postgres = injector.getInstance(postgresKey); // 返回 Database
```

### 4. Visitor 模式而非反射

#### 傳統反射方式的問題

```java
// 傳統方式：使用反射檢查綁定
Object target = binding.getTarget();  // 返回 Object

if (target instanceof Class) {
    Class<?> clazz = (Class<?>) target;
    // 處理類綁定
} else if (target instanceof Provider) {
    Provider<?> provider = (Provider<?>) target;
    // 處理提供者綁定
}
// ...更多 instanceof 檢查
```

**問題**：
- ❌ 類型不安全（需要強制轉換）
- ❌ 容易遺漏情況（新增綁定類型時）
- ❌ 性能較差（instanceof 檢查）

#### Guice Visitor 模式

```java
// Visitor 模式：類型安全、編譯期檢查
T result = binding.acceptTargetVisitor(new DefaultBindingTargetVisitor<T, R>() {

    @Override
    public R visit(InstanceBinding<? extends T> binding) {
        T instance = binding.getInstance();
        // 編譯期類型安全
        return processInstance(instance);
    }

    @Override
    public R visit(ProviderBinding<? extends T> binding) {
        Provider<? extends T> provider = binding.getProviderBinding();
        // 編譯期類型安全
        return processProvider(provider);
    }

    @Override
    public R visit(LinkedKeyBinding<? extends T> binding) {
        Key<? extends T> linkedKey = binding.getLinkedKey();
        // 編譯期類型安全
        return processLinkedKey(linkedKey);
    }

    // 如果遺漏任何情況，編譯器會警告（如果聲明為抽象類）
});
```

**優勢**：
- ✅ 編譯期類型檢查
- ✅ 無需強制轉換
- ✅ 不會遺漏情況（編譯器保證）
- ✅ 零性能開銷（無反射）

#### Visitor 類型層次

```
BindingTargetVisitor<T, V>           # 訪問綁定目標
├── visit(InstanceBinding)           # 實例綁定
├── visit(ProviderBinding)           # 提供者綁定
├── visit(LinkedKeyBinding)          # 鏈接鍵綁定
├── visit(ProviderKeyBinding)        # 提供者鍵綁定
├── visit(ConstructorBinding)        # 構造器綁定
├── visit(ConvertedConstantBinding)  # 常量轉換綁定
├── visit(ExposedBinding)            # 暴露綁定
└── visit(UntargettedBinding)        # 無目標綁定

BindingScopingVisitor<V>             # 訪問作用域
├── visitNoScoping()                 # 無作用域
├── visitScopeAnnotation()           # 作用域註解
└── visitScope()                     # 作用域實例

ElementVisitor<V>                    # 訪問元素
├── visit(Binding)                   # 綁定
├── visit(InterceptorBinding)        # 攔截器綁定
├── visit(ScopeBinding)              # 作用域綁定
├── visit(TypeConverterBinding)      # 類型轉換綁定
├── visit(ProviderLookup)            # 提供者查找
├── visit(InjectionRequest)          # 注入請求
├── visit(StaticInjectionRequest)    # 靜態注入請求
└── visit(PrivateElements)           # 私有元素
```

---

## 四、核心架構詳解

### 1. Injector 的工作原理

#### 注入器創建過程

```
1. Guice.createInjector(modules...)
           ↓
2. InternalInjectorCreator.build()
           ↓
3. 收集所有 Module 的綁定
   - module.configure(binder)
   - 處理 @Provides 方法
   - install() 遞歸處理子模塊
           ↓
4. 構建綁定圖
   - 解析依賴關係
   - 檢查循環依賴
   - 驗證作用域一致性
           ↓
5. 創建 Injector 實例
   - 準備單例緩存
   - 生成字節碼（如啟用）
   - 返回可用的注入器
```

#### 實例創建過程

```
injector.getInstance(Service.class)
           ↓
1. 查找綁定
   - 檢查顯式綁定
   - 檢查 @ImplementedBy/@ProvidedBy
   - 嘗試 JIT 綁定
           ↓
2. 檢查作用域
   - Singleton：返回緩存實例
   - No Scope：每次創建新實例
   - 自定義作用域：調用 Scope.scope()
           ↓
3. 創建實例
   - 解析構造器參數
   - 遞歸獲取依賴
   - 調用構造器（或使用字節碼生成）
           ↓
4. 成員注入
   - 注入字段（@Inject fields）
   - 注入方法（@Inject methods）
           ↓
5. 返回實例
```

### 2. 綁定類型詳解

#### 1. Linked Binding（鏈接綁定）

```java
bind(Service.class).to(ServiceImpl.class);
```

**內部表示**：
- Source: `Key<Service>`
- Target: `Key<ServiceImpl>`

**創建流程**：
1. 查找 `ServiceImpl` 的綁定
2. 創建 `ServiceImpl` 實例
3. 向上轉型為 `Service`

#### 2. Instance Binding（實例綁定）

```java
bind(Config.class).toInstance(new Config("prod"));
```

**特點**：
- 實例在綁定時就創建（Eager）
- 無作用域（實例已存在）
- 適合配置對象

#### 3. Provider Binding（提供者綁定）

```java
bind(Connection.class).toProvider(ConnectionProvider.class);
```

**創建流程**：
1. 創建 `ConnectionProvider` 實例（可能被注入）
2. 調用 `provider.get()` 獲取 `Connection`
3. 應用作用域裝飾

#### 4. Provider Method Binding（提供者方法綁定）

```java
@Provides
Connection provideConnection(DataSource ds) {
    return ds.getConnection();
}
```

**內部實現**：
- Guice 生成一個 Provider 包裝該方法
- 方法參數會被自動注入
- 支持作用域註解（@Singleton 等）

#### 5. Constructor Binding（構造器綁定）

```java
bind(Service.class).toConstructor(
    ServiceImpl.class.getConstructor(Dependency.class)
);
```

**適用場景**：
- 類有多個構造器
- 需要指定特定構造器
- 第三方類（無法添加 @Inject）

#### 6. Just-in-Time Binding（即時綁定）

```java
// 無顯式綁定
Service service = injector.getInstance(ServiceImpl.class);
```

**創建條件**：
- 具體類（非接口、非抽象類）
- 有無參構造器或唯一的 @Inject 構造器
- 所有依賴都可解析

### 3. 作用域機制

#### Scope 接口

```java
public interface Scope {
    <T> Provider<T> scope(Key<T> key, Provider<T> unscoped);
}
```

**原理**：Decorator 模式包裝 Provider

#### Singleton 實現

```java
public class SingletonScope implements Scope {
    private final ConcurrentMap<Key<?>, Object> cache = new ConcurrentHashMap<>();

    public <T> Provider<T> scope(Key<T> key, Provider<T> unscoped) {
        return new Provider<T>() {
            public T get() {
                // 雙重檢查鎖定
                Object cached = cache.get(key);
                if (cached == null) {
                    synchronized (cache) {
                        cached = cache.get(key);
                        if (cached == null) {
                            cached = unscoped.get();
                            cache.put(key, cached);
                        }
                    }
                }
                return (T) cached;
            }
        };
    }
}
```

#### 自定義作用域示例

**Request Scope（Web 請求作用域）**：
```java
public class RequestScope implements Scope {
    private final ThreadLocal<Map<Key<?>, Object>> values = new ThreadLocal<>();

    public void enter() {
        values.set(new HashMap<>());
    }

    public void exit() {
        values.remove();
    }

    public <T> Provider<T> scope(Key<T> key, Provider<T> unscoped) {
        return new Provider<T>() {
            public T get() {
                Map<Key<?>, Object> scopedObjects = values.get();
                if (scopedObjects == null) {
                    throw new OutOfScopeException("Not in request scope");
                }

                Object current = scopedObjects.get(key);
                if (current == null) {
                    current = unscoped.get();
                    scopedObjects.put(key, current);
                }
                return (T) current;
            }
        };
    }
}
```

**使用**：
```java
// 綁定作用域
bindScope(RequestScoped.class, new RequestScope());
bind(RequestData.class).in(RequestScoped.class);

// Servlet Filter
public class RequestScopeFilter implements Filter {
    @Inject private RequestScope requestScope;

    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {
        requestScope.enter();
        try {
            chain.doFilter(req, res);
        } finally {
            requestScope.exit();
        }
    }
}
```

### 4. AOP 實現

#### 方法攔截

```java
// 定義攔截器
public class TransactionInterceptor implements MethodInterceptor {
    public Object invoke(MethodInvocation invocation) throws Throwable {
        System.out.println("開始事務");
        try {
            Object result = invocation.proceed();
            System.out.println("提交事務");
            return result;
        } catch (Exception e) {
            System.out.println("回滾事務");
            throw e;
        }
    }
}

// 綁定攔截器
bindInterceptor(
    Matchers.any(),                              // 任意類
    Matchers.annotatedWith(Transactional.class), // 帶 @Transactional 的方法
    new TransactionInterceptor()
);
```

#### 字節碼生成原理

**原始類**：
```java
public class UserService {
    @Transactional
    public void saveUser(User user) {
        // ...
    }
}
```

**Guice 生成的代理類**（簡化）：
```java
public class UserService$$EnhancedByGuice extends UserService {
    private final MethodInterceptor[] interceptors;

    @Override
    public void saveUser(User user) {
        MethodInvocation invocation = new MethodInvocation() {
            public Object proceed() {
                return UserService.super.saveUser(user);
            }
        };

        // 執行攔截器鏈
        for (MethodInterceptor interceptor : interceptors) {
            interceptor.invoke(invocation);
        }
    }
}
```

**限制**：
- 無法攔截 final 方法
- 無法攔截 private 方法
- 無法攔截構造器

### 5. Private Modules（私有模塊）

#### 模塊隔離

```java
public class DatabaseModule extends PrivateModule {
    @Override
    protected void configure() {
        // 私有綁定（僅模塊內可見）
        bind(ConnectionPool.class).to(HikariPool.class);
        bind(QueryExecutor.class).to(DefaultQueryExecutor.class);

        // 公共 API（暴露給外部）
        bind(Database.class).to(DatabaseImpl.class);
        expose(Database.class);  // 必須顯式暴露
    }
}
```

**使用**：
```java
Injector injector = Guice.createInjector(new DatabaseModule());

// ✅ 可以獲取暴露的綁定
Database db = injector.getInstance(Database.class);

// ❌ 無法獲取私有綁定
ConnectionPool pool = injector.getInstance(ConnectionPool.class);  // 錯誤
```

**優勢**：
- ✅ 封裝內部實現細節
- ✅ 避免綁定衝突
- ✅ 清晰的模塊 API 邊界
- ✅ 支持多個版本的同一模塊

---

## 五、總結

### Guice 的「輕量級」精髓

| 維度 | 實現方式 | 效果 |
|------|----------|------|
| **API 設計** | 5 個核心接口，28 個核心類 | 學習成本低 |
| **配置方式** | 零 XML，純 Java 註解 | 類型安全，編譯期檢查 |
| **依賴關係** | 4 個核心依賴，總計 ~5 MB | 部署包小 |
| **內存佔用** | JIT 綁定 + 作用域優化 | 內存高效 |
| **啟動速度** | DEVELOPMENT 階段快速啟動 | 開發體驗好 |
| **運行性能** | 字節碼生成，零反射 | 接近手寫代碼 |
| **設計哲學** | "Not a kitchen sink" | 專注核心功能 |

### 功能完整性與簡潔性的平衡

```
         簡潔性 ←────────────────→ 功能性
            ↑                        ↑
            │                        │
     核心 API (28 類)          SPI (51 類)
            │                        │
    90% 用戶使用              10% 高級用戶
            │                        │
     開箱即用                  深度定制
```

**關鍵策略**：
1. **分層架構**：核心簡潔，內部複雜，SPI 強大
2. **可選功能**：按需啟用，不強制使用
3. **智能默認**：零配置可用，漸進式配置
4. **擴展機制**：SPI 而非膨脹核心
5. **類型安全**：編譯期檢查，Visitor 模式
6. **清晰邊界**：Module vs Implementation vs Application

### 適用場景

| 場景 | 推薦程度 | 原因 |
|------|----------|------|
| **小型項目** | ⭐⭐⭐⭐⭐ | 快速上手，零配置 |
| **中型項目** | ⭐⭐⭐⭐⭐ | 模塊化，易於維護 |
| **大型企業應用** | ⭐⭐⭐⭐ | SPI 支持深度定制 |
| **微服務** | ⭐⭐⭐⭐⭐ | 輕量級，快速啟動 |
| **Android 應用** | ⭐⭐⭐ | 較 Dagger 稍重 |
| **性能敏感** | ⭐⭐⭐⭐⭐ | 字節碼生成，零反射 |

### 與其他框架對比

| 特性 | Guice | Spring | Dagger 2 |
|------|-------|--------|----------|
| **配置方式** | Java + 註解 | Java + XML + 註解 | Java + 註解 |
| **編譯期檢查** | 部分 | 否（運行時） | 完全（代碼生成） |
| **啟動速度** | 快 | 慢 | 最快 |
| **學習曲線** | 平緩 | 陡峭 | 平緩 |
| **功能豐富度** | 中 | 高 | 低 |
| **適用平台** | JVM | JVM | JVM + Android |
| **生態系統** | 中 | 最大 | 小 |

### 最佳實踐總結

#### 1. 模塊組織
```java
// ✅ 按功能劃分模塊
new DatabaseModule()
new CacheModule()
new ServiceModule()

// ❌ 一個巨大的模塊
new EverythingModule()
```

#### 2. 綁定策略
```java
// ✅ 接口綁定到實現
bind(Service.class).to(ServiceImpl.class);

// ❌ 實現直接注入
@Inject ServiceImpl service;  // 耦合具體實現
```

#### 3. 作用域使用
```java
// ✅ 無狀態服務：Singleton
bind(Service.class).to(ServiceImpl.class).in(Singleton.class);

// ✅ 有狀態對象：No Scope
bind(Session.class).to(SessionImpl.class);  // 每次新建

// ❌ 所有東西都是 Singleton
bind(Request.class).to(RequestImpl.class).in(Singleton.class);  // 錯誤！
```

#### 4. Provider 使用
```java
// ✅ 延遲加載
@Inject Provider<ExpensiveService> serviceProvider;
service = serviceProvider.get();  // 使用時才創建

// ✅ 多實例
@Inject Provider<Session> sessionProvider;
Session session1 = sessionProvider.get();
Session session2 = sessionProvider.get();  // 不同實例
```

#### 5. 測試友好
```java
// ✅ 使用接口，易於 Mock
public class ServiceTest {
    @Test
    public void test() {
        Dependency mock = Mockito.mock(Dependency.class);
        Injector injector = Guice.createInjector(new AbstractModule() {
            protected void configure() {
                bind(Dependency.class).toInstance(mock);
            }
        });
        Service service = injector.getInstance(Service.class);
        // 測試...
    }
}
```

---

## 參考資源

### 官方文檔
- [Guice User Guide](https://github.com/google/guice/wiki)
- [Guice API JavaDoc](https://google.github.io/guice/api-docs/latest/javadoc/)

### 源代碼位置
- **核心接口**：`core/src/com/google/inject/`
- **內部實現**：`core/src/com/google/inject/internal/`
- **SPI**：`core/src/com/google/inject/spi/`
- **擴展**：各擴展模塊目錄

### 社區資源
- [GitHub 倉庫](https://github.com/google/guice)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/guice)
- [Google Groups](https://groups.google.com/g/google-guice)

---

**文檔生成時間**：2025-11-06
**Guice 版本**：基於當前倉庫最新代碼分析
**分析深度**：完整的源代碼級別分析
