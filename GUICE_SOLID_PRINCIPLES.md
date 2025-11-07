# Guice 如何體現 SOLID 原則

## 概述

Google Guice 是一個輕量級的依賴注入框架，其架構設計完美體現了 SOLID 原則。本文檔深入分析 Guice 如何實踐這些軟體設計原則，特別是**依賴反轉原則（Dependency Inversion Principle, DIP）**。

---

## 目錄

1. [依賴反轉原則 (DIP)](#1-依賴反轉原則-dip-)
2. [單一職責原則 (SRP)](#2-單一職責原則-srp)
3. [開閉原則 (OCP)](#3-開閉原則-ocp)
4. [里氏替換原則 (LSP)](#4-里氏替換原則-lsp)
5. [接口隔離原則 (ISP)](#5-接口隔離原則-isp)
6. [設計模式與 SOLID](#6-設計模式與-solid)
7. [實際應用範例](#7-實際應用範例)
8. [架構總結](#8-架構總結)

---

## 1. 依賴反轉原則 (DIP) ⭐

### 1.1 原則定義

**依賴反轉原則**指出：
- 高層模組不應依賴低層模組，兩者都應依賴抽象
- 抽象不應依賴細節，細節應依賴抽象

### 1.2 Guice 的抽象層設計

Guice 定義了清晰的接口層，形成穩定的抽象：

#### 核心抽象接口

**Injector 接口** (`core/src/com/google/inject/Injector.java`)
```java
public interface Injector {
  <T> T getInstance(Key<T> key);
  <T> Provider<T> getProvider(Key<T> key);
  <T> Binding<T> getBinding(Key<T> key);
  void injectMembers(Object instance);
  Injector createChildInjector(Iterable<? extends Module> modules);
}
```
**職責**：負責獲取實例和注入依賴

**Module 接口** (`core/src/com/google/inject/Module.java`)
```java
@FunctionalInterface
public interface Module {
  void configure(Binder binder);
}
```
**職責**：定義依賴綁定配置

**Provider 接口** (`core/src/com/google/inject/Provider.java`)
```java
public interface Provider<T> extends jakarta.inject.Provider<T> {
  T get();
}
```
**職責**：提供對象創建策略（延遲初始化、多實例、循環依賴處理）

**Binder 接口** (`core/src/com/google/inject/Binder.java`)
```java
public interface Binder {
  <T> AnnotatedBindingBuilder<T> bind(Class<T> type);
  <T> AnnotatedBindingBuilder<T> bind(TypeLiteral<T> typeLiteral);
  void install(Module module);
  void bindScope(Class<? extends Annotation> annotation, Scope scope);
}
```
**職責**：配置依賴關係

**Scope 接口** (`core/src/com/google/inject/Scope.java`)
```java
public interface Scope {
  <T> Provider<T> scope(Key<T> key, Provider<T> unscoped);
}
```
**職責**：控制對象生命週期（單例、請求作用域等）

### 1.3 依賴反轉的架構層次

```
┌──────────────────────────────────────────────────────────┐
│                   高層模組（業務邏輯）                        │
│          PaymentProcessor, OrderService, etc.            │
│                        ↓ 依賴 ↓                           │
├──────────────────────────────────────────────────────────┤
│              抽象接口層（穩定的抽象）                         │
│      PaymentGateway, EmailService, Database, etc.        │
│                        ↑ 實現 ↑                           │
├──────────────────────────────────────────────────────────┤
│                 低層模組（具體實現）                         │
│    StripeGateway, SendGridEmail, MySQLDatabase, etc.     │
└──────────────────────────────────────────────────────────┘
                           ↑
                           │ 配置
                           │
┌──────────────────────────────────────────────────────────┐
│                  Guice 模組（配置層）                       │
│             Module: 連接抽象和具體實現                      │
│     bind(Interface.class).to(Implementation.class)       │
└──────────────────────────────────────────────────────────┘
```

### 1.4 實踐方式

#### 傳統方式 vs Guice 方式

**傳統方式（違反 DIP）**：
```java
public class PaymentProcessor {
  // 直接依賴具體實現 - 緊耦合
  private StripePaymentGateway gateway = new StripePaymentGateway();

  public void process(Order order) {
    gateway.processPayment(order.getTotal());
  }
}
```

**Guice 方式（符合 DIP）**：
```java
// 1. 定義抽象接口
public interface PaymentGateway {
  void processPayment(BigDecimal amount);
}

// 2. 高層模組依賴抽象
public class PaymentProcessor {
  private final PaymentGateway gateway;

  @Inject  // 依賴注入
  PaymentProcessor(PaymentGateway gateway) {
    this.gateway = gateway;
  }

  public void process(Order order) {
    gateway.processPayment(order.getTotal());
  }
}

// 3. 低層模組實現抽象
public class StripePaymentGateway implements PaymentGateway {
  @Override
  public void processPayment(BigDecimal amount) {
    // Stripe 具體實現
  }
}

// 4. 模組配置綁定
public class PaymentModule extends AbstractModule {
  @Override
  protected void configure() {
    bind(PaymentGateway.class).to(StripePaymentGateway.class);
  }
}
```

### 1.5 依賴反轉的三個層次

#### 第一層：對象創建的反轉

```java
// Before: 類自己創建依賴
public class Service {
  private Database db = new MySQLDatabase();  // 硬編碼
}

// After: 框架注入依賴
public class Service {
  private final Database db;

  @Inject
  Service(Database db) {
    this.db = db;
  }
}
```

#### 第二層：配置的反轉

```java
// 配置獨立於使用
public class DatabaseModule extends AbstractModule {
  @Override
  protected void configure() {
    // 可以輕鬆切換實現，無需修改 Service 類
    bind(Database.class).to(MySQLDatabase.class);
    // bind(Database.class).to(PostgreSQLDatabase.class);
  }
}
```

#### 第三層：生命週期的反轉

```java
// 對象的生命週期由框架控制
bind(Database.class)
  .to(MySQLDatabase.class)
  .in(Singleton.class);  // 框架決定何時創建、複用、銷毀
```

### 1.6 實際範例（來自 Guice 示例代碼）

**Printer 接口** (`examples/guice-demo/src/main/java/com/example/Printer.java`)
```java
public interface Printer {
  void printMessage(String message);
}
```

**App 類** (`examples/guice-demo/src/main/java/com/example/App.java`)
```java
public class App {
  private final Printer printer;
  private final String message;

  @Inject
  App(Printer printer, @Message String message) {
    this.printer = printer;  // 依賴抽象，不是具體實現
    this.message = message;
  }

  public void run() {
    printer.printMessage(message);
  }
}

// 配置模組
static class MessageModule extends AbstractModule {
  @Provides
  @Message
  String provideMessage() {
    return "Hello, Guice!";
  }
}

// 使用
public static void main(String[] args) {
  Printer consolePrinter = new Printer() {
    @Override
    public void printMessage(String message) {
      System.out.println(message);
    }
  };

  App app = Guice.createInjector(
      new MessageModule(),
      new AbstractModule() {
        @Override
        protected void configure() {
          bind(Printer.class).toInstance(consolePrinter);
        }
      }
  ).getInstance(App.class);

  app.run();
}
```

### 1.7 依賴反轉的好處

| 好處 | 說明 | Guice 實現 |
|------|------|-----------|
| **可測試性** | 輕鬆注入 Mock 對象 | `bind(Service.class).to(MockService.class)` |
| **靈活性** | 切換實現無需修改代碼 | 修改 Module 配置即可 |
| **可維護性** | 高層代碼不受低層變化影響 | 接口穩定，實現可變 |
| **解耦合** | 無硬編碼依賴 | 通過注入獲取依賴 |
| **可擴展性** | 輕鬆添加新實現 | 實現接口並配置綁定 |
| **配置集中** | 依賴關係集中管理 | Module 統一配置 |

---

## 2. 單一職責原則 (SRP)

### 2.1 原則定義

一個類應該只有一個引起它變化的原因。

### 2.2 Guice 的實踐

每個接口和類都有明確的單一職責：

| 接口/類 | 職責 | 文件位置 |
|---------|------|----------|
| `Injector` | 獲取和注入實例 | `core/src/com/google/inject/Injector.java` |
| `Binder` | 配置綁定規則 | `core/src/com/google/inject/Binder.java` |
| `Module` | 定義綁定配置 | `core/src/com/google/inject/Module.java` |
| `Provider` | 提供實例 | `core/src/com/google/inject/Provider.java` |
| `Scope` | 管理生命週期 | `core/src/com/google/inject/Scope.java` |
| `Key` | 唯一標識依賴 | `core/src/com/google/inject/Key.java` |
| `Binding` | 映射 Key 到提供策略 | `core/src/com/google/inject/Binding.java` |
| `MembersInjector` | 注入字段和方法 | `core/src/com/google/inject/MembersInjector.java` |

### 2.3 職責分離示意

```
創建對象     ← Provider
配置綁定     ← Binder / Module
獲取實例     ← Injector
注入成員     ← MembersInjector
控制生命週期 ← Scope
標識依賴     ← Key
綁定映射     ← Binding
```

### 2.4 代碼示例

```java
// Injector - 只負責實例獲取
public interface Injector {
  <T> T getInstance(Key<T> key);
  void injectMembers(Object instance);
}

// Provider - 只負責創建實例
public interface Provider<T> {
  T get();
}

// MembersInjector - 只負責成員注入
public interface MembersInjector<T> {
  void injectMembers(T instance);
}

// Scope - 只負責生命週期管理
public interface Scope {
  <T> Provider<T> scope(Key<T> key, Provider<T> unscoped);
}
```

---

## 3. 開閉原則 (OCP)

### 3.1 原則定義

軟體實體應對擴展開放，對修改封閉。

### 3.2 Guice 的擴展機制

#### 3.2.1 通過 Module 擴展

```java
// 無需修改框架，添加自定義模組即可擴展
public class CustomModule extends AbstractModule {
  @Override
  protected void configure() {
    // 綁定新的服務
    bind(Service.class).to(CustomService.class);

    // 使用 Provider 提供複雜對象
    bind(Logger.class).toProvider(LoggerProvider.class);

    // 綁定多個實現
    Multibinder<Plugin> pluginBinder =
        Multibinder.newSetBinder(binder(), Plugin.class);
    pluginBinder.addBinding().to(PluginA.class);
    pluginBinder.addBinding().to(PluginB.class);
  }

  @Provides  // 使用 @Provides 方法擴展
  @Singleton
  CustomConfig provideConfig() {
    return new CustomConfig();
  }
}
```

#### 3.2.2 通過自定義 Scope 擴展

```java
// 自定義作用域 - 擴展框架功能
public class RequestScope implements Scope {
  @Override
  public <T> Provider<T> scope(Key<T> key, Provider<T> unscoped) {
    return new Provider<T>() {
      public T get() {
        Map<Key<?>, Object> scopedObjects =
            getCurrentRequest().getAttributes();
        T current = (T) scopedObjects.get(key);
        if (current == null) {
          current = unscoped.get();
          scopedObjects.put(key, current);
        }
        return current;
      }
    };
  }
}

// 註冊自定義作用域
public class WebModule extends AbstractModule {
  @Override
  protected void configure() {
    bindScope(RequestScoped.class, new RequestScope());
  }
}
```

#### 3.2.3 通過 SPI 擴展（Visitor 模式）

位於 `core/src/com/google/inject/spi/`：

```java
// 可以擴展來檢查和處理不同類型的綁定
public interface BindingTargetVisitor<T, V> {
  V visit(InstanceBinding<? extends T> binding);
  V visit(ProviderInstanceBinding<? extends T> binding);
  V visit(LinkedKeyBinding<? extends T> binding);
  V visit(ConstructorBinding<? extends T> binding);
  V visit(ConvertedConstantBinding<? extends T> binding);
  V visit(ProviderBinding<? extends T> binding);
}

// 自定義 Visitor 擴展功能
public class MyBindingVisitor<T> implements BindingTargetVisitor<T, String> {
  @Override
  public String visit(InstanceBinding<? extends T> binding) {
    return "Instance: " + binding.getInstance();
  }

  @Override
  public String visit(LinkedKeyBinding<? extends T> binding) {
    return "Linked to: " + binding.getLinkedKey();
  }
  // ... 其他實現
}
```

#### 3.2.4 通過 MethodInterceptor 擴展（AOP）

```java
// 添加橫切關注點，無需修改原始類
public class TransactionInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    Transaction txn = beginTransaction();
    try {
      Object result = invocation.proceed();
      txn.commit();
      return result;
    } catch (Exception e) {
      txn.rollback();
      throw e;
    }
  }
}

// 配置攔截器
public class TransactionModule extends AbstractModule {
  @Override
  protected void configure() {
    bindInterceptor(
      Matchers.any(),
      Matchers.annotatedWith(Transactional.class),
      new TransactionInterceptor()
    );
  }
}
```

---

## 4. 里氏替換原則 (LSP)

### 4.1 原則定義

子類型必須能夠替換其基類型。

### 4.2 Guice 的實踐

#### 4.2.1 Binding 實現層次

位於 `core/src/com/google/inject/internal/`：

```java
// 抽象基類
abstract class BindingImpl<T> implements Binding<T> {
  private final InjectorImpl injector;
  private final Key<T> key;
  private final Object source;
  private final Scoping scoping;

  public Provider<T> getProvider() {
    // 通用實現
  }

  public Key<T> getKey() {
    return key;
  }
}

// 所有子類都可以替換 Binding<T>
class InstanceBindingImpl<T> extends BindingImpl<T> { ... }
class LinkedBindingImpl<T> extends BindingImpl<T> { ... }
class ProviderInstanceBindingImpl<T> extends BindingImpl<T> { ... }
class ConstructorBindingImpl<T> extends BindingImpl<T> { ... }
class LinkedProviderBindingImpl<T> extends BindingImpl<T> { ... }
class UntargettedBindingImpl<T> extends BindingImpl<T> { ... }
class ExposedBindingImpl<T> extends BindingImpl<T> { ... }
class ConvertedConstantBindingImpl<T> extends BindingImpl<T> { ... }
```

#### 4.2.2 LSP 的保證

```java
// 無論底層是哪種 Binding 實現，使用方式完全相同
Binding<Service> binding = injector.getBinding(Key.get(Service.class));
// binding 可能是：
// - InstanceBindingImpl
// - LinkedBindingImpl
// - ProviderInstanceBindingImpl
// - ConstructorBindingImpl
// 等任何實現

// 使用方式統一，保證可替換性
Provider<Service> provider = binding.getProvider();
Service service = provider.get();
Key<Service> key = binding.getKey();
```

#### 4.2.3 Provider 的替換性

```java
// 所有 Provider 實現都可以互相替換
Provider<Database> provider1 = () -> new MySQLDatabase();
Provider<Database> provider2 = Providers.of(dbInstance);
Provider<Database> provider3 = new CustomProvider();

// 使用方式相同
bind(Database.class).toProvider(provider1);
bind(Database.class).toProvider(provider2);
bind(Database.class).toProvider(provider3);
```

---

## 5. 接口隔離原則 (ISP)

### 5.1 原則定義

客戶端不應被迫依賴它不使用的方法。

### 5.2 Guice 的小接口設計

Guice 的所有接口都非常小而專注：

| 接口 | 方法數量 | 核心方法 |
|------|---------|---------|
| `Module` | 1 | `configure(Binder)` |
| `Provider<T>` | 1 | `T get()` |
| `MembersInjector<T>` | 1 | `void injectMembers(T)` |
| `Scope` | 1 核心方法 | `<T> Provider<T> scope(...)` |

### 5.3 代碼示例

```java
// Module - 函數式接口，只有一個方法
@FunctionalInterface
public interface Module {
  void configure(Binder binder);
}

// Provider - 只有一個核心方法
public interface Provider<T> {
  T get();
}

// MembersInjector - 只有一個方法
public interface MembersInjector<T> {
  void injectMembers(T instance);
}

// Scope - 只有一個核心方法
public interface Scope {
  <T> Provider<T> scope(Key<T> key, Provider<T> unscoped);
}
```

### 5.4 對比：違反 ISP 的設計

```java
// 反例：臃腫的接口（Guice 沒有這樣做）
public interface MonolithicDI {
  void configure();
  Object getInstance(Class<?> type);
  void inject(Object target);
  void registerScope(Scope scope);
  void addInterceptor(Interceptor interceptor);
  void bindConstant(String name, Object value);
  void enableCircularProxies(boolean enable);
  void setStage(Stage stage);
  // ... 更多方法
}

// 客戶端被迫依賴不需要的方法
```

### 5.5 Guice 的優勢

```java
// 客戶端只需要實現需要的接口
public class MyModule implements Module {
  @Override
  public void configure(Binder binder) {
    // 只需實現一個方法
  }
}

// 如果只需要提供實例，實現 Provider
public class MyProvider implements Provider<Service> {
  @Override
  public Service get() {
    return new ServiceImpl();
  }
}
```

---

## 6. 設計模式與 SOLID

Guice 使用多種設計模式來實現 SOLID 原則：

### 6.1 策略模式（Strategy Pattern）

**Provider 作為對象創建策略**：

```java
// 不同的創建策略，統一接口
Provider<Database> singletonProvider =
    () -> SingletonDatabase.getInstance();

Provider<Database> perCallProvider =
    () -> new Database();

Provider<Database> pooledProvider =
    () -> connectionPool.get();

Provider<Database> lazyProvider =
    Providers.memoize(() -> new ExpensiveDatabase());

// 使用相同的 Provider 接口
bind(Database.class).toProvider(singletonProvider);
```

### 6.2 裝飾器模式（Decorator Pattern）

**Scope 裝飾 Provider**：

```java
public class Scopes {
  public static final Scope SINGLETON = new Scope() {
    public <T> Provider<T> scope(Key<T> key, Provider<T> unscoped) {
      return new Provider<T>() {
        private volatile T instance;

        public T get() {
          if (instance == null) {
            synchronized (this) {
              if (instance == null) {
                instance = unscoped.get();  // 裝飾原始 Provider
              }
            }
          }
          return instance;
        }
      };
    }
  };
}
```

### 6.3 建造者模式（Builder Pattern）

**Fluent Binding Builder**：

```java
bind(Service.class)                      // AnnotatedBindingBuilder
  .annotatedWith(Names.named("primary")) // LinkedBindingBuilder
  .to(ServiceImpl.class)                 // ScopedBindingBuilder
  .in(Singleton.class);                  // 應用作用域

// 鏈式調用，逐步構建綁定配置
```

### 6.4 模板方法模式（Template Method Pattern）

**AbstractModule 的設計**：

```java
public abstract class AbstractModule implements Module {
  private Binder binder;

  @Override
  public final synchronized void configure(Binder builder) {
    this.binder = builder;
    try {
      configure();  // 模板方法 - 子類重寫
    } finally {
      this.binder = null;
    }
  }

  // 子類重寫這個方法
  protected void configure() {}

  // 提供便利方法
  protected <T> AnnotatedBindingBuilder<T> bind(Class<T> clazz) {
    return binder().bind(clazz);
  }
}
```

### 6.5 訪問者模式（Visitor Pattern）

**Binding 檢查和處理**：

```java
public interface BindingTargetVisitor<T, V> {
  V visit(InstanceBinding<? extends T> binding);
  V visit(ProviderInstanceBinding<? extends T> binding);
  V visit(LinkedKeyBinding<? extends T> binding);
  V visit(ConstructorBinding<? extends T> binding);
  // ...
}

// 使用 Visitor 檢查綁定
binding.acceptTargetVisitor(new BindingTargetVisitor<Service, String>() {
  public String visit(LinkedKeyBinding<? extends Service> binding) {
    return "Linked to: " + binding.getLinkedKey();
  }
  // ... 其他方法
});
```

### 6.6 工廠模式（Factory Pattern）

```java
// ConstructionProxyFactory - 創建構造代理
interface ConstructionProxyFactory<T> {
  ConstructionProxy<T> create();
}

// Provider 本身就是工廠模式
public interface Provider<T> {
  T get();  // 工廠方法
}
```

---

## 7. 實際應用範例

### 7.1 完整的電商支付系統示例

#### 7.1.1 定義抽象接口（依賴反轉）

```java
// 支付閘道接口
public interface PaymentGateway {
  PaymentResult processPayment(BigDecimal amount, PaymentMethod method);
  void refund(String transactionId, BigDecimal amount);
}

// 郵件服務接口
public interface EmailService {
  void sendReceipt(String email, Receipt receipt);
  void sendNotification(String email, String message);
}

// 訂單倉儲接口
public interface OrderRepository {
  void save(Order order);
  Order findById(String orderId);
  List<Order> findByCustomerId(String customerId);
}

// 日誌記錄接口
public interface Logger {
  void log(String message);
  void error(String message, Throwable t);
}
```

#### 7.1.2 高層業務邏輯（依賴抽象）

```java
// 支付處理器 - 只依賴抽象接口
public class PaymentProcessor {
  private final PaymentGateway gateway;
  private final EmailService emailService;
  private final OrderRepository orderRepo;
  private final Logger logger;

  @Inject
  PaymentProcessor(
      PaymentGateway gateway,
      EmailService emailService,
      OrderRepository orderRepo,
      Logger logger) {
    this.gateway = gateway;
    this.emailService = emailService;
    this.orderRepo = orderRepo;
    this.logger = logger;
  }

  public void processOrder(Order order) {
    try {
      // 處理支付
      PaymentResult result = gateway.processPayment(
          order.getTotal(),
          order.getPaymentMethod()
      );

      // 更新訂單狀態
      order.markAsPaid(result.getTransactionId());
      orderRepo.save(order);

      // 發送收據
      Receipt receipt = Receipt.from(order, result);
      emailService.sendReceipt(order.getCustomerEmail(), receipt);

      logger.log("Order processed: " + order.getId());
    } catch (PaymentException e) {
      logger.error("Payment failed for order: " + order.getId(), e);
      throw e;
    }
  }

  public void refundOrder(String orderId) {
    Order order = orderRepo.findById(orderId);
    gateway.refund(order.getTransactionId(), order.getTotal());
    order.markAsRefunded();
    orderRepo.save(order);
    emailService.sendNotification(
        order.getCustomerEmail(),
        "Your order has been refunded"
    );
  }
}
```

#### 7.1.3 低層實現（實現抽象接口）

```java
// Stripe 支付閘道實現
public class StripePaymentGateway implements PaymentGateway {
  private final String apiKey;

  @Inject
  StripePaymentGateway(@Named("stripe.apiKey") String apiKey) {
    this.apiKey = apiKey;
  }

  @Override
  public PaymentResult processPayment(BigDecimal amount, PaymentMethod method) {
    // Stripe API 調用
    Stripe.apiKey = apiKey;
    Charge charge = Charge.create(params);
    return new PaymentResult(charge.getId(), charge.getStatus());
  }

  @Override
  public void refund(String transactionId, BigDecimal amount) {
    Refund.create(params);
  }
}

// SendGrid 郵件服務實現
public class SendGridEmailService implements EmailService {
  private final SendGrid sendGrid;

  @Inject
  SendGridEmailService(@Named("sendgrid.apiKey") String apiKey) {
    this.sendGrid = new SendGrid(apiKey);
  }

  @Override
  public void sendReceipt(String email, Receipt receipt) {
    Email from = new Email("noreply@example.com");
    Email to = new Email(email);
    Content content = new Content("text/html", receipt.toHtml());
    Mail mail = new Mail(from, "Your Receipt", to, content);
    sendGrid.api(mail);
  }

  @Override
  public void sendNotification(String email, String message) {
    // SendGrid 發送邏輯
  }
}

// MySQL 訂單倉儲實現
public class MySQLOrderRepository implements OrderRepository {
  private final DataSource dataSource;

  @Inject
  MySQLOrderRepository(DataSource dataSource) {
    this.dataSource = dataSource;
  }

  @Override
  public void save(Order order) {
    // JDBC 保存邏輯
  }

  @Override
  public Order findById(String orderId) {
    // JDBC 查詢邏輯
    return null;
  }

  @Override
  public List<Order> findByCustomerId(String customerId) {
    // JDBC 查詢邏輯
    return List.of();
  }
}

// SLF4J 日誌實現
public class Slf4jLogger implements Logger {
  private final org.slf4j.Logger logger;

  @Inject
  Slf4jLogger(@Named("logger.name") String name) {
    this.logger = LoggerFactory.getLogger(name);
  }

  @Override
  public void log(String message) {
    logger.info(message);
  }

  @Override
  public void error(String message, Throwable t) {
    logger.error(message, t);
  }
}
```

#### 7.1.4 生產環境配置

```java
// 生產環境模組
public class ProductionModule extends AbstractModule {
  @Override
  protected void configure() {
    // 綁定具體實現
    bind(PaymentGateway.class).to(StripePaymentGateway.class);
    bind(EmailService.class).to(SendGridEmailService.class);
    bind(OrderRepository.class).to(MySQLOrderRepository.class);
    bind(Logger.class).to(Slf4jLogger.class);

    // 綁定配置值
    bindConstant().annotatedWith(Names.named("stripe.apiKey"))
        .to(System.getenv("STRIPE_API_KEY"));
    bindConstant().annotatedWith(Names.named("sendgrid.apiKey"))
        .to(System.getenv("SENDGRID_API_KEY"));
    bindConstant().annotatedWith(Names.named("logger.name"))
        .to("PaymentSystem");
  }

  @Provides
  @Singleton
  DataSource provideDataSource() {
    HikariConfig config = new HikariConfig();
    config.setJdbcUrl(System.getenv("DB_URL"));
    config.setUsername(System.getenv("DB_USER"));
    config.setPassword(System.getenv("DB_PASS"));
    return new HikariDataSource(config);
  }
}
```

#### 7.1.5 測試環境配置

```java
// 測試模組 - 使用 Mock 實現
public class TestModule extends AbstractModule {
  @Override
  protected void configure() {
    // 綁定 Mock 實現
    bind(PaymentGateway.class).to(MockPaymentGateway.class);
    bind(EmailService.class).to(MockEmailService.class);
    bind(OrderRepository.class).to(InMemoryOrderRepository.class);
    bind(Logger.class).to(ConsoleLogger.class);

    bindConstant().annotatedWith(Names.named("logger.name"))
        .to("TestPaymentSystem");
  }
}

// Mock 實現
public class MockPaymentGateway implements PaymentGateway {
  @Override
  public PaymentResult processPayment(BigDecimal amount, PaymentMethod method) {
    return new PaymentResult("MOCK_TXN_" + UUID.randomUUID(), "SUCCESS");
  }

  @Override
  public void refund(String transactionId, BigDecimal amount) {
    // Mock 退款
  }
}

public class MockEmailService implements EmailService {
  private final List<String> sentEmails = new ArrayList<>();

  @Override
  public void sendReceipt(String email, Receipt receipt) {
    sentEmails.add(email);
  }

  @Override
  public void sendNotification(String email, String message) {
    sentEmails.add(email);
  }

  public List<String> getSentEmails() {
    return sentEmails;
  }
}
```

#### 7.1.6 使用示例

```java
// 生產環境
public class ProductionApp {
  public static void main(String[] args) {
    Injector injector = Guice.createInjector(new ProductionModule());
    PaymentProcessor processor = injector.getInstance(PaymentProcessor.class);

    Order order = createOrder();
    processor.processOrder(order);
  }
}

// 測試
public class PaymentProcessorTest {
  @Test
  public void testPaymentProcessing() {
    Injector injector = Guice.createInjector(new TestModule());
    PaymentProcessor processor = injector.getInstance(PaymentProcessor.class);

    Order order = createTestOrder();
    processor.processOrder(order);

    // 驗證
    MockEmailService emailService =
        (MockEmailService) injector.getInstance(EmailService.class);
    assertTrue(emailService.getSentEmails().contains(order.getCustomerEmail()));
  }
}
```

### 7.2 依賴反轉的價值體現

```
PaymentProcessor（高層）無需修改
         ↓
    只修改 Module 配置
         ↓
輕鬆切換實現（低層）

生產環境：Stripe + SendGrid + MySQL
測試環境：Mock + Mock + InMemory
開發環境：Sandbox + Console + H2
```

---

## 8. 架構總結

### 8.1 SOLID 原則實現總覽

| SOLID 原則 | Guice 的實現 | 核心文件 | 價值 |
|-----------|-------------|---------|------|
| **單一職責 (SRP)** | 每個接口只有一個職責 | `Injector.java`, `Binder.java`, `Provider.java` | 易於理解和維護 |
| **開閉原則 (OCP)** | 通過 Module、Scope、Visitor 擴展 | `Module.java`, `Scope.java`, `spi/` | 無需修改即可擴展 |
| **里氏替換 (LSP)** | 所有 Binding 實現可互換 | `internal/BindingImpl.java` | 靈活替換實現 |
| **接口隔離 (ISP)** | 小而專注的接口 | 所有核心接口 | 降低耦合度 |
| **依賴反轉 (DIP)** | 完全基於抽象編程 | 整個架構 | 高度可測試和可維護 |

### 8.2 Guice 架構層次

```
┌───────────────────────────────────────────────────────────┐
│              公共 API (com.google.inject)                  │
│   Injector, Module, Binder, Provider, Key, Binding        │
│               ↓ 使用者只依賴這一層 ↓                        │
└───────────────────────────────────────────────────────────┘
                           ↓
┌───────────────────────────────────────────────────────────┐
│              SPI (com.google.inject.spi)                   │
│   Visitors, Elements, Dependencies, InjectionPoint        │
│            ↓ 工具和擴展使用這一層 ↓                         │
└───────────────────────────────────────────────────────────┘
                           ↓
┌───────────────────────────────────────────────────────────┐
│         實現層 (com.google.inject.internal)                │
│   InjectorImpl, BindingImpl*, InternalFactory,            │
│   ConstructorInjector, MembersInjectorImpl, Scoping       │
│              ↓ 內部實現細節 ↓                              │
└───────────────────────────────────────────────────────────┘
```

### 8.3 依賴流向

```
使用者代碼
    ↓ 依賴
抽象接口（穩定）
    ↑ 實現
具體實現（可變）
    ↑ 配置
  Module
```

### 8.4 核心設計模式

| 模式 | 用途 | 位置 |
|------|------|------|
| **策略模式** | Provider 提供不同創建策略 | `Provider.java` |
| **裝飾器模式** | Scope 裝飾 Provider | `Scope.java`, `Scoping.java` |
| **訪問者模式** | 檢查和處理綁定 | `spi/BindingTargetVisitor.java` |
| **建造者模式** | Fluent API 構建綁定 | `binder/BindingBuilder.java` |
| **模板方法模式** | AbstractModule 定義流程 | `AbstractModule.java` |
| **工廠模式** | Provider 創建對象 | `Provider.java` |

### 8.5 為什麼 Guice 是優秀的架構範例

1. **依賴反轉是基石**
   - 高層不依賴低層，都依賴抽象
   - 配置集中化，易於管理
   - 完全解耦，易於測試

2. **單一職責清晰**
   - 每個接口職責單一
   - 易於理解和維護
   - 降低修改風險

3. **開放封閉平衡**
   - 對擴展開放（Module、Scope、SPI）
   - 對修改封閉（核心 API 穩定）

4. **接口設計精巧**
   - 小而專注的接口
   - 函數式接口支持 Lambda
   - 降低實現負擔

5. **可替換性保證**
   - 所有實現都遵循契約
   - 測試和生產環境無縫切換

### 8.6 實際收益

| 收益 | 說明 |
|------|------|
| **可測試性** | 輕鬆注入 Mock，單元測試簡單 |
| **可維護性** | 依賴集中管理，修改影響小 |
| **可擴展性** | 新增功能無需修改現有代碼 |
| **靈活性** | 環境切換只需更換 Module |
| **可讀性** | 依賴關係清晰明確 |
| **解耦性** | 模組間無硬編碼依賴 |

---

## 9. 關鍵文件索引

### 9.1 核心接口（抽象層）

- `core/src/com/google/inject/Injector.java` - 注入器接口
- `core/src/com/google/inject/Module.java` - 模組接口
- `core/src/com/google/inject/Binder.java` - 綁定器接口
- `core/src/com/google/inject/Provider.java` - 提供者接口
- `core/src/com/google/inject/Scope.java` - 作用域接口
- `core/src/com/google/inject/Key.java` - 依賴標識
- `core/src/com/google/inject/Binding.java` - 綁定接口
- `core/src/com/google/inject/MembersInjector.java` - 成員注入器

### 9.2 核心實現

- `core/src/com/google/inject/AbstractModule.java` - 抽象模組基類
- `core/src/com/google/inject/internal/InjectorImpl.java` - 注入器實現
- `core/src/com/google/inject/internal/BindingImpl.java` - 綁定基類
- `core/src/com/google/inject/internal/InternalFactory.java` - 內部工廠
- `core/src/com/google/inject/internal/ConstructorInjector.java` - 構造函數注入
- `core/src/com/google/inject/internal/MembersInjectorImpl.java` - 成員注入實現
- `core/src/com/google/inject/internal/Scoping.java` - 作用域實現

### 9.3 SPI（擴展點）

- `core/src/com/google/inject/spi/BindingTargetVisitor.java` - 綁定訪問者
- `core/src/com/google/inject/spi/BindingScopingVisitor.java` - 作用域訪問者
- `core/src/com/google/inject/spi/Element.java` - 配置元素
- `core/src/com/google/inject/spi/InjectionPoint.java` - 注入點

### 9.4 示例代碼

- `examples/guice-demo/src/main/java/com/example/App.java` - 示例應用
- `examples/guice-demo/src/main/java/com/example/Printer.java` - 示例接口

---

## 10. 結論

Guice 是一個教科書級別的依賴注入框架，完美詮釋了 SOLID 原則：

1. **依賴反轉原則**是 Guice 的核心，通過抽象接口層實現高層和低層的解耦
2. **單一職責原則**確保每個組件職責清晰，易於維護
3. **開閉原則**使框架易於擴展而無需修改核心代碼
4. **里氏替換原則**保證所有實現可以無縫替換
5. **接口隔離原則**提供小而專注的接口，降低耦合

這些原則的結合使 Guice 成為一個高度可測試、可維護、可擴展的框架，為開發者提供了構建松耦合、高內聚系統的強大工具。

---

**文檔版本**: 1.0
**生成日期**: 2025-11-07
**基於代碼庫**: Google Guice (主分支)
