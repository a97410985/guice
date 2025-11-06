# Guice AOP 實現深度分析

本文檔深入分析 Google Guice 的 AOP（面向切面編程）實現機制，包括技術細節、設計決策和與其他 AOP 框架的對比。

---

## 目錄

- [核心問題](#核心問題)
- [實現機制](#實現機制)
- [運行時執行流程](#運行時執行流程)
- [配置 API](#配置-api)
- [限制與約束](#限制與約束)
- [性能優化](#性能優化)
- [類加載策略](#類加載策略)
- [與 AspectJ 的對比](#與-aspectj-的對比)
- [設計哲學](#設計哲學)
- [最佳實踐](#最佳實踐)
- [源碼參考](#源碼參考)

---

## 核心問題

### Guice 如何實現 AOP？

**答案：Guice 使用 ObjectWeb ASM 進行運行時字節碼生成，而不是 JDK 動態代理或 CGLIB。**

---

## 實現機制

### 1. 字節碼生成技術

Guice 使用 **ObjectWeb ASM** 庫在運行時生成增強類（Enhanced Class）。

**核心實現類**：
- `com.google.inject.internal.aop.Enhancer` - 生成增強類
- `com.google.inject.internal.ProxyFactory` - 管理代理創建
- `com.google.inject.internal.InterceptorStackCallback` - 攔截器鏈執行

**源碼位置**: `core/src/com/google/inject/internal/aop/Enhancer.java:70-122`

### 2. 生成的類結構

Guice 為每個需要攔截的類生成一個子類，命名模式為 `HostClass$$EnhancerByGuice`。

```java
/**
 * Enhanced classes have the following pseudo-Java structure:
 */
public class HostClass$$EnhancerByGuice extends HostClass {

  // InterceptorStackCallbacks，每個增強方法一個
  private final InvocationHandler[] GUICE$HANDLERS;

  // 構造函數接收攔截器數組
  public HostClass$$EnhancerByGuice(InvocationHandler[] handlers, ...) {
    // JVM 允許在調用超類構造函數之前存儲字段
    GUICE$HANDLERS = handlers;
    super(...);
  }

  // 靜態 trampoline 方法用於分發調用
  public static Object GUICE$TRAMPOLINE(int index, Object context, Object[] args) {
    switch (index) {
      case 0: {
        // 構造函數調用
        return new HostClass$$EnhancerByGuice((InvocationHandler[]) context, ...);
      }
      case 1: {
        // 調用原始的未增強方法
        return ((HostClass$$EnhancerByGuice) context).super.instanceMethod(...);
      }
    }
    return null;
  }

  // 增強後的方法
  public final Object instanceMethod(...) {
    // 打包參數並觸發關聯的 InterceptorStackCallback
    return GUICE$HANDLERS[0].invoke(this, null, args);
  }
}
```

### 3. 為什麼不使用 JDK 動態代理？

| 限制 | 說明 |
|------|------|
| **只能代理接口** | JDK 動態代理基於 `java.lang.reflect.Proxy`，只能創建接口實現 |
| **無法繼承具體類** | Guice 需要代理具體類以保持類型兼容性 |
| **無法調用 super** | 需要能夠調用原始方法（super method） |
| **類型檢查問題** | `service instanceof ServiceImpl` 必須返回 true |

### 4. 為什麼不使用 CGLIB？

Guice 選擇自己實現而不是使用 CGLIB 的原因：

1. **輕量級控制** - 只需要方法攔截功能，不需要 CGLIB 的全部特性
2. **依賴管理** - 減少外部依賴
3. **定制優化** - 可以針對 Guice 的使用場景進行優化（如 FastClass）
4. **兼容性** - 更好地控制跨 Java 版本的兼容性

---

## 運行時執行流程

### 完整的調用鏈

**源碼位置**: `core/src/com/google/inject/internal/InterceptorStackCallback.java:37-122`

```java
final class InterceptorStackCallback implements InvocationHandler {
  final Method method;
  final MethodInterceptor[] interceptors;
  final BiFunction<Object, Object[], Object> superInvoker;

  @Override
  public Object invoke(Object proxy, Method unused, Object[] arguments) throws Throwable {
    // 創建調用上下文並開始執行攔截器鏈
    return new InterceptedMethodInvocation(proxy, arguments, 0).proceed();
  }

  private class InterceptedMethodInvocation implements MethodInvocation {
    final Object proxy;
    final Object[] arguments;
    final int interceptorIndex;

    @Override
    public Object proceed() throws Throwable {
      try {
        // 如果所有攔截器都執行完畢，調用原始方法
        return interceptorIndex == interceptors.length
            ? superInvoker.apply(proxy, arguments)
            : interceptors[interceptorIndex].invoke(
                new InterceptedMethodInvocation(proxy, arguments, interceptorIndex + 1));
      } catch (Throwable t) {
        pruneStacktrace(t);  // 清理堆棧追蹤
        throw t;
      }
    }
  }

  /**
   * 自動清理堆棧追蹤，移除 AOP 內部實現細節
   */
  private void pruneStacktrace(Throwable throwable) {
    for (Throwable t = throwable; t != null; t = t.getCause()) {
      StackTraceElement[] stackTrace = t.getStackTrace();
      List<StackTraceElement> pruned = Lists.newArrayList();
      for (StackTraceElement element : stackTrace) {
        String className = element.getClassName();
        // 過濾 Guice AOP 內部類
        if (!className.startsWith(InterceptorStackCallback.class.getName())
            && !className.startsWith(GUICE_INTERNAL_AOP_PACKAGE)
            && !className.contains(ENHANCER_BY_GUICE_MARKER)) {
          pruned.add(element);
        }
      }
      t.setStackTrace(pruned.toArray(new StackTraceElement[0]));
    }
  }
}
```

### 執行步驟詳解

```
1. 應用代碼調用: service.processOrder(order)
   ↓
2. 實際調用到: Service$$EnhancerByGuice.processOrder(order)
   ↓
3. 增強方法執行: GUICE$HANDLERS[0].invoke(this, null, [order])
   ↓
4. InterceptorStackCallback 創建調用鏈
   ↓
5. 按順序執行攔截器:
   - LoggingInterceptor.invoke() → invocation.proceed()
   - TransactionInterceptor.invoke() → invocation.proceed()
   - SecurityInterceptor.invoke() → invocation.proceed()
   ↓
6. 所有攔截器執行完畢後，調用原始方法:
   superInvoker.apply(proxy, arguments)
   ↓
7. 通過 GUICE$TRAMPOLINE 調用 super.processOrder(order)
   ↓
8. 返回結果，逆序執行攔截器的 finally/after 邏輯
   ↓
9. 如果有異常，自動清理堆棧追蹤（移除 AOP 內部痕跡）
   ↓
10. 返回最終結果給應用代碼
```

---

## 配置 API

### bindInterceptor 方法

**源碼位置**: `core/src/com/google/inject/Binder.java:191-212`

```java
/**
 * Binds method interceptor[s] to methods matched by class and method matchers.
 * A method is eligible for interception if:
 *
 * - Guice created the instance the method is on
 * - Neither the enclosing type nor the method is final
 * - And the method is package-private, protected, or public
 */
void bindInterceptor(
    Matcher<? super Class<?>> classMatcher,
    Matcher<? super Method> methodMatcher,
    MethodInterceptor... interceptors);
```

### 基本使用示例

```java
public class TransactionModule extends AbstractModule {
  @Override
  protected void configure() {
    // 為所有帶 @Transactional 註解的方法添加事務攔截
    bindInterceptor(
        Matchers.any(),                              // 任何類
        Matchers.annotatedWith(Transactional.class), // 帶註解的方法
        new TransactionInterceptor()                 // 攔截器實例
    );
  }
}
```

### 攔截器實現（AOP Alliance 標準）

```java
import org.aopalliance.intercept.MethodInterceptor;
import org.aopalliance.intercept.MethodInvocation;

public class LoggingInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    String methodName = invocation.getMethod().getName();
    Object[] args = invocation.getArguments();

    System.out.println("Calling: " + methodName + " with args: " + Arrays.toString(args));
    long start = System.currentTimeMillis();

    try {
      Object result = invocation.proceed();  // 繼續調用鏈
      System.out.println("Success: " + methodName + " returned: " + result);
      return result;
    } catch (Exception e) {
      System.out.println("Error: " + methodName + " threw: " + e.getMessage());
      throw e;
    } finally {
      long duration = System.currentTimeMillis() - start;
      System.out.println("Duration: " + methodName + " took " + duration + "ms");
    }
  }
}
```

### 高級匹配器示例

```java
public class AopModule extends AbstractModule {
  @Override
  protected void configure() {
    // 示例 1: 攔截特定包下的所有類
    bindInterceptor(
        Matchers.inPackage(Package.getPackage("com.example.services")),
        Matchers.any(),
        new PerformanceInterceptor()
    );

    // 示例 2: 攔截特定父類的子類
    bindInterceptor(
        Matchers.subclassesOf(AbstractService.class),
        Matchers.returns(Matchers.subclassesOf(Result.class)),
        new ResultValidationInterceptor()
    );

    // 示例 3: 組合條件（帶特定註解的 public 方法）
    bindInterceptor(
        Matchers.any(),
        Matchers.annotatedWith(Cacheable.class)
            .and(Matchers.not(Matchers.annotatedWith(NoCaching.class))),
        new CachingInterceptor()
    );

    // 示例 4: 多個攔截器（按順序執行）
    bindInterceptor(
        Matchers.annotatedWith(RestController.class),
        Matchers.any(),
        new AuthenticationInterceptor(),  // 先執行
        new LoggingInterceptor(),         // 再執行
        new MetricsInterceptor()          // 最後執行
    );
  }
}
```

### 實際應用場景

#### 事務管理

```java
@Retention(RUNTIME)
@Target(METHOD)
public @interface Transactional {
  Propagation propagation() default Propagation.REQUIRED;
}

public class TransactionInterceptor implements MethodInterceptor {
  @Inject private TransactionManager txManager;

  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    Transactional annotation = invocation.getMethod()
        .getAnnotation(Transactional.class);

    Transaction tx = txManager.begin(annotation.propagation());
    try {
      Object result = invocation.proceed();
      tx.commit();
      return result;
    } catch (Exception e) {
      tx.rollback();
      throw e;
    }
  }
}
```

#### 權限檢查

```java
public class SecurityInterceptor implements MethodInterceptor {
  @Inject private SecurityContext securityContext;

  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    RequiresRole annotation = invocation.getMethod()
        .getAnnotation(RequiresRole.class);

    if (annotation != null) {
      String[] requiredRoles = annotation.value();
      if (!securityContext.hasAnyRole(requiredRoles)) {
        throw new AccessDeniedException(
            "User does not have required role: " + Arrays.toString(requiredRoles)
        );
      }
    }

    return invocation.proceed();
  }
}
```

#### 緩存

```java
public class CachingInterceptor implements MethodInterceptor {
  @Inject private CacheManager cacheManager;

  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    String cacheKey = generateCacheKey(invocation);

    Object cached = cacheManager.get(cacheKey);
    if (cached != null) {
      return cached;
    }

    Object result = invocation.proceed();
    cacheManager.put(cacheKey, result);
    return result;
  }

  private String generateCacheKey(MethodInvocation invocation) {
    return invocation.getMethod().getName() + ":"
        + Arrays.hashCode(invocation.getArguments());
  }
}
```

---

## 限制與約束

### 可以攔截的方法

**源碼位置**: `core/src/com/google/inject/Binder.java:193-199`

| 條件 | 說明 |
|------|------|
| ✅ **由 Guice 創建** | 必須通過 `Injector.getInstance()` 或依賴注入獲取 |
| ✅ **非 final 類** | 類不能聲明為 final |
| ✅ **非 final 方法** | 方法不能聲明為 final |
| ✅ **Public 方法** | 可以攔截 |
| ✅ **Protected 方法** | 可以攔截 |
| ✅ **Package-private 方法** | 使用 Unsafe 策略時可以攔截 |

### 無法攔截的情況

| 限制 | 原因 |
|------|------|
| ❌ **Private 方法** | 子類無法重寫私有方法 |
| ❌ **Static 方法** | 靜態方法不屬於實例，無法通過代理攔截 |
| ❌ **Final 方法/類** | 無法創建子類或重寫方法 |
| ❌ **構造函數** | 對象創建時攔截器尚未初始化 |
| ❌ **預先存在的實例** | 使用 `bind(Foo.class).toInstance(foo)` 綁定的實例 |
| ❌ **Object.finalize()** | JVM 特殊處理的方法 |
| ❌ **直接 new 創建** | `new Service()` 創建的對象不經過 Guice |

### 常見陷阱示例

```java
// ❌ 錯誤：這不會被攔截
public class Service {
  @Transactional
  public void publicMethod() {
    privateHelper();  // 內部調用
  }

  @Transactional
  private void privateHelper() {
    // 這個方法不會被攔截，因為是 private
  }
}

// ❌ 錯誤：這不會被攔截
Service service = new Service();  // 直接 new，沒經過 Guice
service.publicMethod();  // 不會觸發攔截器

// ✅ 正確：這會被攔截
@Inject Provider<Service> serviceProvider;
Service service = serviceProvider.get();  // 由 Guice 創建
service.publicMethod();  // 會觸發攔截器

// ❌ 錯誤：final 類無法被代理
@Singleton
public final class FinalService {  // final 類
  @Transactional
  public void method() { }
}

// ❌ 錯誤：self-invocation 不會被攔截
public class Service {
  @Transactional
  public void outerMethod() {
    this.innerMethod();  // 這是 this 調用，不經過代理
  }

  @Transactional
  public void innerMethod() {
    // 從 outerMethod 調用時不會被攔截
  }
}
```

---

## 性能優化

### FastClass 機制

**源碼位置**: `core/src/com/google/inject/internal/aop/FastClass.java:56-80`

Guice 使用 FastClass 避免反射調用的性能開銷：

```java
/**
 * Generates fast-classes.
 *
 * Each fast-class instance acts like a bound invoker to the
 * appropriate constructor or method of the host class.
 */
public final class HostClass$$FastClassByGuice implements BiFunction {

  private final int index; // 綁定的 trampoline 索引

  public HostClass$$FastClassByGuice(int index) {
    this.index = index;
  }

  public Object apply(Object context, Object args) {
    // 直接調用靜態 trampoline，避免反射
    return GUICE$TRAMPOLINE(index, context, (Object[]) args);
  }
}
```

### 代理類共享

**源碼位置**: `core/src/com/google/inject/internal/ProxyFactory.java:71-76`

```java
// 如果沒有適用的切面，直接返回，不生成代理
if (applicableAspects.isEmpty()) {
  enhancer = null;
  interceptors = ImmutableMap.of();
  callbacks = null;
  return;
}
```

### 性能特徵

| 階段 | 性能影響 |
|------|----------|
| **首次類加載** | ⚠️ 字節碼生成有一次性開銷（通常幾毫秒） |
| **代理類創建** | ✅ 只生成一次，跨 Injector 共享 |
| **實例創建** | ✅ 後續實例化非常快 |
| **方法調用** | ✅ FastClass 避免反射，接近原生速度 |
| **攔截器鏈** | ⚠️ 每個攔截器增加少量開銷（納秒級） |

### 性能測試示例

```java
@Test
public void performanceComparison() {
  // 無攔截器
  Injector plainInjector = Guice.createInjector();
  Service plain = plainInjector.getInstance(Service.class);

  // 有攔截器
  Injector aopInjector = Guice.createInjector(new AbstractModule() {
    @Override
    protected void configure() {
      bindInterceptor(Matchers.any(), Matchers.any(), new NoOpInterceptor());
    }
  });
  Service proxied = aopInjector.getInstance(Service.class);

  // 測試
  long plainTime = measureMethodCalls(plain, 1_000_000);
  long proxiedTime = measureMethodCalls(proxied, 1_000_000);

  System.out.println("Plain: " + plainTime + "ms");
  System.out.println("Proxied: " + proxiedTime + "ms");
  System.out.println("Overhead: " + ((proxiedTime - plainTime) * 100.0 / plainTime) + "%");

  // 典型結果：開銷約 5-10%（取決於方法複雜度）
}
```

---

## 類加載策略

**源碼位置**: `core/src/com/google/inject/internal/aop/ClassDefining.java:23-80`

Guice 提供了多種類加載策略來適應不同的環境和需求。

### 策略選項

```java
public enum CustomClassLoadingOption {
  OFF,        // 使用 sun.misc.Unsafe（默認）
  ANONYMOUS,  // Java 15+ hidden classes
  BRIDGE,     // 需要時使用子 ClassLoader
  CHILD       // 總是使用獨立 ClassLoader
}
```

### 詳細對比

| 策略 | 描述 | 優勢 | 劣勢 | 適用場景 |
|------|------|------|------|----------|
| **OFF (默認)** | 使用 `sun.misc.Unsafe` 在同一 ClassLoader 中定義類 | • 可攔截 package-private<br>• 最快的性能<br>• 代理類和原始類在同一包 | • 需要 Unsafe 可用<br>• Java 9+ 需要額外配置 | 大多數應用 |
| **ANONYMOUS** | 使用 Java 15+ 的 hidden classes | • 易於 GC<br>• 不會污染 ClassLoader 命名空間<br>• 更安全 | • 僅 Java 15+<br>• 無法通過名稱加載 | Java 15+ 應用 |
| **BRIDGE** | 按需使用子 ClassLoader | • 兼容性好<br>• 按需創建 ClassLoader | • 無法攔截 package-private<br>• 輕微性能開銷 | 受限環境 |
| **CHILD** | 總是使用獨立 ClassLoader | • 隔離性好<br>• 兼容性最好 | • 無法攔截 package-private<br>• 最高內存開銷<br>• ClassLoader 洩漏風險 | 特殊隔離需求 |

### 配置方式

```java
// 通過系統屬性配置
System.setProperty("guice_custom_class_loading", "CHILD");

// 或通過環境變量
// export GUICE_CUSTOM_CLASS_LOADING=ANONYMOUS

// 然後創建 Injector
Injector injector = Guice.createInjector(modules);
```

### ClassLoader 層次結構

```
OFF 策略:
┌─────────────────────────┐
│  Application ClassLoader │
│  ├─ Service.class        │
│  └─ Service$$EnhancerByGuice.class  // 同一 ClassLoader
└─────────────────────────┘

CHILD 策略:
┌─────────────────────────┐
│  Application ClassLoader │
│  └─ Service.class        │
│      ↑ parent            │
│      │                   │
│  ┌───┴──────────────────┐│
│  │ Guice Bridge ClassLoader │
│  │ └─ Service$$EnhancerByGuice.class │
│  └─────────────────────┘│
└─────────────────────────┘
```

---

## 與 AspectJ 的對比

**重要發現**：通過代碼庫搜索，Guice 中完全沒有 AspectJ 的引用，這是兩個完全獨立的實現。

### 核心差異表

| 維度 | Guice AOP | AspectJ |
|------|-----------|---------|
| **實現方式** | 運行時字節碼生成（ASM） | 編譯時織入（ajc）或加載時織入（LTW） |
| **作用範圍** | 僅方法攔截 | 完整 AOP：方法、字段、構造、初始化等 |
| **配置方式** | Java API (`bindInterceptor`) | 註解 (`@Aspect`) 或 XML |
| **切入點語言** | Java Matcher API | AspectJ 切入點表達式語言 |
| **攔截對象** | 僅 Guice 創建的對象 | 任何對象（包括 new 創建的） |
| **性能開銷** | 運行時生成代理類 | 編譯時織入無運行時開銷 |
| **學習曲線** | 簡單（單一 API） | 陡峭（完整 AOP 概念） |
| **依賴** | Guice + ASM | AspectJ 編譯器/織入器 |
| **集成度** | 與 DI 深度集成 | 獨立的 AOP 框架 |
| **標準接口** | AOP Alliance | AspectJ 特有 |
| **IDE 支持** | 標準 Java 調試 | 需要 AspectJ 插件 |

### 功能對比

#### 支持的切入點類型

| 切入點類型 | Guice AOP | AspectJ |
|-----------|-----------|---------|
| 方法執行 | ✅ | ✅ |
| 方法調用 | ❌ | ✅ |
| 構造函數執行 | ❌ | ✅ |
| 字段訪問 | ❌ | ✅ |
| 字段修改 | ❌ | ✅ |
| 異常處理 | ❌ | ✅ |
| 對象初始化 | ❌ | ✅ |
| 靜態初始化 | ❌ | ✅ |

#### 通知類型

| 通知類型 | Guice AOP | AspectJ |
|---------|-----------|---------|
| Around | ✅ (唯一支持) | ✅ |
| Before | ⚠️ (需手動實現) | ✅ |
| After | ⚠️ (需手動實現) | ✅ |
| AfterReturning | ⚠️ (需手動實現) | ✅ |
| AfterThrowing | ⚠️ (需手動實現) | ✅ |

### 代碼示例對比

#### Guice AOP 實現

```java
// 模塊配置
public class MyModule extends AbstractModule {
  @Override
  protected void configure() {
    bindInterceptor(
        Matchers.any(),
        Matchers.annotatedWith(Transactional.class),
        new TransactionInterceptor()
    );
  }
}

// 攔截器實現
public class TransactionInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    System.out.println("Before");
    try {
      Object result = invocation.proceed();
      System.out.println("After returning");
      return result;
    } catch (Exception e) {
      System.out.println("After throwing");
      throw e;
    }
  }
}

// 業務類
public class OrderService {
  @Transactional
  public void placeOrder(Order order) {
    // 業務邏輯
  }
}

// 使用（必須通過 Guice）
@Inject OrderService orderService;
orderService.placeOrder(order);  // 會被攔截
```

#### AspectJ 實現

```java
// 切面定義
@Aspect
public class TransactionAspect {

  @Around("execution(* com.example..*.*(..)) && @annotation(Transactional)")
  public Object aroundTransactional(ProceedingJoinPoint pjp) throws Throwable {
    System.out.println("Before");
    try {
      Object result = pjp.proceed();
      System.out.println("After returning");
      return result;
    } catch (Exception e) {
      System.out.println("After throwing");
      throw e;
    }
  }

  @Before("execution(* com.example..*.*(..))")
  public void logBefore(JoinPoint jp) {
    System.out.println("Method: " + jp.getSignature());
  }

  @AfterReturning(pointcut = "execution(* find*(..))", returning = "result")
  public void logResult(Object result) {
    System.out.println("Returned: " + result);
  }
}

// 業務類
public class OrderService {
  @Transactional
  public void placeOrder(Order order) {
    // 業務邏輯
  }
}

// 使用（可以任意創建）
OrderService service = new OrderService();  // 直接 new 也會被攔截
service.placeOrder(order);  // 會被攔截
```

### 選擇建議

#### 選擇 Guice AOP 當：

- ✅ 已經使用 Guice 作為 DI 容器
- ✅ 只需要簡單的方法攔截
- ✅ 希望配置簡單、學習成本低
- ✅ 不想引入複雜的編譯時織入流程
- ✅ 主要關注點是事務、日誌、安全等方法級別的橫切關注點

#### 選擇 AspectJ 當：

- ✅ 需要完整的 AOP 能力（字段訪問、構造函數等）
- ✅ 需要攔截非 DI 容器創建的對象
- ✅ 對性能要求極高（編譯時織入零運行時開銷）
- ✅ 需要更複雜的切入點表達式
- ✅ 已經有團隊成員熟悉 AspectJ

#### 混合使用：

```java
// 可以在 Guice 項目中部分使用 AspectJ
public class MyModule extends AbstractModule {
  @Override
  protected void configure() {
    // Guice AOP：用於 DI 管理的對象
    bindInterceptor(
        Matchers.any(),
        Matchers.annotatedWith(Transactional.class),
        new TransactionInterceptor()
    );
  }
}

// AspectJ：用於需要特殊切入點的場景
@Aspect
public class FieldAccessAspect {
  @Before("get(* com.example.model.*.password)")
  public void auditPasswordAccess() {
    // 審計密碼字段訪問（Guice AOP 無法做到）
  }
}
```

---

## 設計哲學

### Guice 的實用主義

從 Guice README 可以看到其核心設計理念：

> **"Guice is not a kitchen sink. We justify each feature with at least three use cases."**
>
> Guice 不是大雜燴。我們用至少三個使用場景來證明每個特性的必要性。

這個哲學體現在 AOP 實現上：

1. **有限但實用的功能**
   - 只提供方法攔截，這已經覆蓋 90% 的實際需求
   - 不追求完整的 AOP 規範

2. **與 DI 深度集成**
   - AOP 作為 DI 的自然擴展
   - 不需要額外的配置文件或編譯步驟

3. **簡單易用**
   - 單一 API：`bindInterceptor()`
   - 使用標準的 AOP Alliance 接口
   - 不需要學習複雜的切入點語言

4. **避免魔法**
   - 清晰的匹配器 API
   - 明確的執行順序
   - 透明的錯誤信息

### 與 Spring AOP 的相似性

Spring 後來也採用了類似的實用主義方法：

```java
// Spring AOP (早期 XML 配置)
<aop:config>
  <aop:aspect ref="loggingAspect">
    <aop:before pointcut="execution(* com.example..*.*(..))" method="logBefore"/>
  </aop:aspect>
</aop:config>

// Spring AOP (現代註解配置) - 與 Guice 理念相似
@Configuration
@EnableAspectJAutoProxy
public class AppConfig {
  @Bean
  public LoggingAspect loggingAspect() {
    return new LoggingAspect();
  }
}
```

兩者都認識到：
- 大多數應用不需要完整的 AOP
- 方法攔截足以解決大部分問題
- 簡單性比完整性更重要

---

## 最佳實踐

### 1. 合理使用攔截器

```java
// ✅ 好：攔截器職責單一
public class LoggingInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    log.info("Calling: {}", invocation.getMethod().getName());
    Object result = invocation.proceed();
    log.info("Returned: {}", result);
    return result;
  }
}

// ❌ 壞：攔截器做太多事
public class GodInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    // 日誌
    log.info("...");
    // 事務
    Transaction tx = txManager.begin();
    // 安全檢查
    checkSecurity();
    // 性能監控
    long start = System.currentTimeMillis();
    // ... 過於複雜
  }
}
```

### 2. 注意 self-invocation 陷阱

```java
// ❌ 問題：內部調用不會被攔截
public class OrderService {
  @Inject private OrderService self;  // 注入自己

  public void processOrder(Order order) {
    // 這個調用不會被攔截（直接 this 調用）
    this.validateOrder(order);

    // ✅ 這樣才會被攔截
    self.validateOrder(order);
  }

  @Transactional
  public void validateOrder(Order order) {
    // ...
  }
}
```

### 3. 性能考慮

```java
// ✅ 好：避免在攔截器中做重操作
public class CachingInterceptor implements MethodInterceptor {
  private final ConcurrentHashMap<String, Object> cache = new ConcurrentHashMap<>();

  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    String key = computeCacheKey(invocation);

    // 快速路徑：緩存命中
    Object cached = cache.get(key);
    if (cached != null) {
      return cached;
    }

    // 慢速路徑：執行方法並緩存
    Object result = invocation.proceed();
    cache.put(key, result);
    return result;
  }

  private String computeCacheKey(MethodInvocation inv) {
    // 簡單快速的 key 生成
    return inv.getMethod().getName() + Arrays.hashCode(inv.getArguments());
  }
}
```

### 4. 錯誤處理

```java
// ✅ 好：妥善處理異常
public class RetryInterceptor implements MethodInterceptor {
  private static final int MAX_RETRIES = 3;

  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    int attempts = 0;
    while (true) {
      try {
        return invocation.proceed();
      } catch (TransientException e) {
        if (++attempts >= MAX_RETRIES) {
          throw e;
        }
        log.warn("Retry attempt {} for {}", attempts, invocation.getMethod());
        Thread.sleep(1000 * attempts);
      }
    }
  }
}
```

### 5. 測試友好

```java
// ✅ 好：攔截器可以獨立測試
@Test
public void testLoggingInterceptor() {
  LoggingInterceptor interceptor = new LoggingInterceptor();

  MethodInvocation mockInvocation = mock(MethodInvocation.class);
  when(mockInvocation.proceed()).thenReturn("result");
  when(mockInvocation.getMethod()).thenReturn(MyClass.class.getMethod("myMethod"));

  Object result = interceptor.invoke(mockInvocation);

  assertEquals("result", result);
  verify(mockInvocation).proceed();
}

// 集成測試
@Test
public void testWithGuice() {
  Injector injector = Guice.createInjector(new AbstractModule() {
    @Override
    protected void configure() {
      bindInterceptor(Matchers.any(), Matchers.any(), new CountingInterceptor());
    }
  });

  Service service = injector.getInstance(Service.class);
  service.method();

  assertEquals(1, CountingInterceptor.count.get());
}
```

### 6. 調試技巧

```java
// 添加調試攔截器
public class DebugInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    Method method = invocation.getMethod();
    Object[] args = invocation.getArguments();

    System.out.println("=== Interceptor Chain Debug ===");
    System.out.println("Target: " + invocation.getThis().getClass().getName());
    System.out.println("Method: " + method.getName());
    System.out.println("Arguments: " + Arrays.toString(args));
    System.out.println("Thread: " + Thread.currentThread().getName());

    long start = System.nanoTime();
    try {
      Object result = invocation.proceed();
      System.out.println("Result: " + result);
      return result;
    } catch (Throwable t) {
      System.out.println("Exception: " + t.getClass().getName() + ": " + t.getMessage());
      throw t;
    } finally {
      long duration = System.nanoTime() - start;
      System.out.println("Duration: " + duration / 1_000_000.0 + "ms");
      System.out.println("==============================");
    }
  }
}
```

### 7. 避免常見錯誤

```java
// ❌ 錯誤：忘記調用 proceed()
public class BadInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    log.info("Before");
    // 忘記調用 proceed()，方法永遠不會執行！
    return null;
  }
}

// ❌ 錯誤：多次調用 proceed()
public class BadInterceptor2 implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    Object result1 = invocation.proceed();  // 第一次
    Object result2 = invocation.proceed();  // 第二次 - 錯誤！
    return result2;
  }
}

// ❌ 錯誤：在錯誤的線程調用 proceed()
public class BadInterceptor3 implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    CompletableFuture<Object> future = CompletableFuture.supplyAsync(() -> {
      try {
        return invocation.proceed();  // 線程安全問題！
      } catch (Throwable t) {
        throw new RuntimeException(t);
      }
    });
    return future.get();
  }
}

// ✅ 正確：簡單明了
public class GoodInterceptor implements MethodInterceptor {
  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    // before logic
    Object result = invocation.proceed();  // 只調用一次
    // after logic
    return result;
  }
}
```

---

## 源碼參考

### 核心類

| 類 | 路徑 | 職責 |
|----|------|------|
| **Binder** | `core/src/com/google/inject/Binder.java:191-212` | AOP 配置 API |
| **ProxyFactory** | `core/src/com/google/inject/internal/ProxyFactory.java` | 代理工廠，管理增強類創建 |
| **Enhancer** | `core/src/com/google/inject/internal/aop/Enhancer.java` | 字節碼生成，創建增強子類 |
| **InterceptorStackCallback** | `core/src/com/google/inject/internal/InterceptorStackCallback.java` | 攔截器鏈執行 |
| **FastClass** | `core/src/com/google/inject/internal/aop/FastClass.java` | 性能優化，避免反射 |
| **ClassDefining** | `core/src/com/google/inject/internal/aop/ClassDefining.java` | 類加載策略 |

### 測試類

| 類 | 路徑 | 內容 |
|----|------|------|
| **MethodInterceptionTest** | `core/test/com/google/inject/MethodInterceptionTest.java` | 完整的使用示例和邊界情況測試 |
| **DefaultMethodInterceptionTest** | `core/test/com/google/inject/DefaultMethodInterceptionTest.java` | 默認方法攔截測試 |

### 關鍵代碼片段位置

- **增強類結構**: `Enhancer.java:84-119`
- **攔截器鏈執行**: `InterceptorStackCallback.java:70-81`
- **堆棧追蹤清理**: `InterceptorStackCallback.java:108-122`
- **可攔截方法條件**: `Binder.java:193-199`
- **類加載策略選擇**: `ClassDefining.java:63-79`

### 依賴庫

- **ObjectWeb ASM**: 字節碼操作
- **AOP Alliance**: 標準攔截器接口 (`org.aopalliance.intercept.MethodInterceptor`)

---

## 總結

### Guice AOP 的核心特點

1. **技術實現**
   - 使用 ObjectWeb ASM 進行字節碼生成
   - 創建繼承原始類的增強子類
   - 通過 FastClass 優化性能

2. **設計理念**
   - 實用主義：只做必要的功能
   - 簡單性：單一 API，易於學習
   - 集成性：與 DI 深度結合

3. **適用場景**
   - 方法級別的橫切關注點
   - Guice 管理的對象
   - 需要簡單配置的項目

4. **與 AspectJ 的差異**
   - Guice：運行時、方法級、簡單
   - AspectJ：編譯時、全功能、複雜

### 何時使用 Guice AOP

- ✅ 事務管理
- ✅ 日誌記錄
- ✅ 安全檢查
- ✅ 性能監控
- ✅ 緩存
- ✅ 重試邏輯

### 何時不使用 Guice AOP

- ❌ 需要攔截字段訪問
- ❌ 需要攔截構造函數
- ❌ 需要攔截靜態方法
- ❌ 對象不是由 Guice 創建
- ❌ 需要極致性能（考慮 AspectJ 編譯時織入）

---

## 附錄：完整示例

### 示例 1：事務管理系統

```java
// 1. 定義註解
@Retention(RUNTIME)
@Target(METHOD)
public @interface Transactional {
  Propagation value() default Propagation.REQUIRED;
  boolean readOnly() default false;
}

// 2. 實現攔截器
public class TransactionInterceptor implements MethodInterceptor {
  @Inject private TransactionManager txManager;

  @Override
  public Object invoke(MethodInvocation invocation) throws Throwable {
    Transactional txAnnotation = invocation.getMethod().getAnnotation(Transactional.class);

    if (txAnnotation.readOnly()) {
      return executeInReadOnlyTransaction(invocation);
    } else {
      return executeInTransaction(invocation, txAnnotation.value());
    }
  }

  private Object executeInTransaction(MethodInvocation invocation, Propagation propagation)
      throws Throwable {
    Transaction tx = txManager.begin(propagation);
    try {
      Object result = invocation.proceed();
      tx.commit();
      return result;
    } catch (Exception e) {
      tx.rollback();
      throw e;
    }
  }

  private Object executeInReadOnlyTransaction(MethodInvocation invocation) throws Throwable {
    Transaction tx = txManager.beginReadOnly();
    try {
      return invocation.proceed();
    } finally {
      tx.close();
    }
  }
}

// 3. 配置模塊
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

// 4. 使用
public class UserService {
  @Transactional
  public void createUser(User user) {
    // 自動包裝在事務中
    userDao.insert(user);
  }

  @Transactional(readOnly = true)
  public User findUser(long id) {
    return userDao.findById(id);
  }
}
```

### 示例 2：多攔截器組合

```java
public class WebModule extends AbstractModule {
  @Override
  protected void configure() {
    // 為 REST 控制器添加多個攔截器
    bindInterceptor(
        Matchers.annotatedWith(RestController.class),
        Matchers.any(),
        new AuthenticationInterceptor(),   // 1. 先驗證身份
        new AuthorizationInterceptor(),    // 2. 再檢查權限
        new ValidationInterceptor(),       // 3. 驗證參數
        new LoggingInterceptor(),          // 4. 記錄日誌
        new MetricsInterceptor()           // 5. 收集指標
    );
  }
}

// 執行順序：
// AuthenticationInterceptor.invoke()
//   → AuthorizationInterceptor.invoke()
//     → ValidationInterceptor.invoke()
//       → LoggingInterceptor.invoke()
//         → MetricsInterceptor.invoke()
//           → 實際方法執行
//         ← MetricsInterceptor returns
//       ← LoggingInterceptor returns
//     ← ValidationInterceptor returns
//   ← AuthorizationInterceptor returns
// ← AuthenticationInterceptor returns
```

---

**文檔版本**: 1.0
**基於 Guice 版本**: 7.0.0
**最後更新**: 2025-11-06
**作者**: Guice 源碼分析
