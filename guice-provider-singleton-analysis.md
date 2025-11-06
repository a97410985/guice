# Guice Provider 和 Singleton 深度分析

## 目录

- [一、Provider 和 @Provides 方法的执行时机和缓存策略](#一provider-和-provides-方法的执行时机和缓存策略)
  - [1. Provider 的执行时机](#1-provider-的执行时机)
  - [2. Provider 的缓存策略](#2-provider-的缓存策略)
  - [3. @Provides 方法的执行时机和缓存](#3-provides-方法的执行时机和缓存)
- [二、Singleton Scope 如何保证线程安全](#二singleton-scope-如何保证线程安全)
  - [1. 双重检查锁（Double-Checked Locking）模式](#1-双重检查锁double-checked-locking模式)
  - [2. 三层锁机制](#2-三层锁机制)
  - [3. 死锁检测机制](#3-死锁检测机制)
  - [4. 循环依赖的处理](#4-循环依赖的处理)
  - [5. 线程安全保障总结](#5-线程安全保障总结)
  - [6. 性能优化](#6-性能优化)
- [三、关键源代码参考](#三关键源代码参考)

---

## 一、Provider 和 @Provides 方法的执行时机和缓存策略

### 1. Provider 的执行时机

Provider 的 `get()` 方法采用**按需调用（on-demand）**策略，即只有在需要实例时才会调用。

#### 核心执行流程

```
用户调用 Provider<T>.get()
  ↓
InternalContext 创建
  ↓
InternalFactory.get(context, dependency, linked)
  ↓
[如果有作用域] Scope.scope(key, unscoped)
  ↓
creator.get() [通过 MethodHandle 调用]
  ↓
返回实例（如果是 singleton 则缓存）
```

#### 关键实现位置

- **MethodHandle 调用方式**
  `core/src/com/google/inject/internal/InternalMethodHandles.java:53`

  ```java
  private static final MethodHandle PROVIDER_GET_HANDLE =
      findVirtualOrDie(jakarta.inject.Provider.class, "get", methodType(Object.class));
  ```

- **直接调用实现**
  `core/src/com/google/inject/internal/ProviderInternalFactory.java:195`

  ```java
  t = provider.get();
  ```

- **作用域适配器调用**
  `core/src/com/google/inject/internal/InternalFactoryToScopedProviderAdapter.java:66`

  ```java
  T t = provider.get();
  ```

#### Provider 接口定义

**文件：** `core/src/com/google/inject/Provider.java`

```java
public interface Provider<T> extends jakarta.inject.Provider<T> {
  @Override
  T get();
}
```

**关键特性：**
- 继承自 Jakarta Inject 标准的 Provider 接口
- 用于提供类型 T 的实例
- 可以直接注入以获取多个实例或延迟初始化的实例
- 是 Scope 实现的基础（Scope 装饰 Provider）

---

### 2. Provider 的缓存策略

Guice 实现了**多层缓存架构**，不同层级针对不同的优化目标：

#### 缓存层级总览

| 缓存层级 | 实现位置 | 机制 | 缓存时机 |
|---------|---------|------|---------|
| **Singleton 结果缓存** | SingletonScope | volatile 字段 + 双重检查锁 | 首次成功创建后 |
| **MethodHandle CallSite** | ForSingletonScope.SingletonCallSite | MutableCallSite.setTarget() | Singleton 初始化后 |
| **Provider 实例缓存** | Binding 实现类 | 字段存储 | 绑定时 |
| **Factory Handle 缓存** | InternalFactory.handleCache | MethodHandle 缓存 | 首次执行时 |

#### 无作用域的 Provider（默认行为）

**特性：**
- 每次调用 `get()` 都会创建新实例
- **不缓存**结果
- 适用于原型（Prototype）模式

**示例：**
```java
bind(Bob.class).toProvider(BobProvider.class);

// 每次获取都是新实例
Bob bob1 = injector.getInstance(Bob.class);
Bob bob2 = injector.getInstance(Bob.class);
assertNotSame(bob1, bob2);  // true - 不同实例
```

#### Singleton 作用域的 Provider

**文件：** `core/src/com/google/inject/internal/SingletonScope.java:155-194`

**核心实现：**
```java
volatile Object instance;  // 使用 volatile 确保可见性

@SuppressWarnings("DoubleCheckedLocking")
@Override
public T get() {
    // 缓存 volatile 变量用于已初始化对象的常见情况
    final Object initialInstance = instance;  // ① 第一次检查（无锁）

    if (initialInstance == null) {
        // 获取创建锁并检测潜在的锁循环
        final ListMultimap<Thread, Key<?>> locksCycle =
            creationLock.lockOrDetectPotentialLocksCycle();

        try {
            // ② 第二次检查（持锁状态）
            if (instance == null) {
                // ③ 调用 Provider.get() 创建实例
                T provided = creator.get();
                Object providedNotNull = provided == null ? NULL : provided;

                // ④ 缓存结果到 volatile 字段
                instance = providedNotNull;
            }
        } finally {
            // ⑤ 释放锁
            creationLock.unlock();
        }
    }

    // ⑥ 快速路径：直接返回缓存值
    return (initialInstance == NULL) ? null : (T) initialInstance;
}
```

**SingletonScope 的关键特性（Lines 81-93）：**

1. **单一实例保证** - 每个 Key 最多创建一个实例
2. **快速缓存返回** - 初始化后的调用通过双重检查锁优化快速返回
3. **异常不缓存** - 创建过程中的异常不会被缓存，允许重试
4. **并行创建** - 不同的 singleton 可以并行创建
5. **跨线程等待** - 多线程请求同一 singleton 时，后续线程等待（带死锁检测）
6. **循环代理返回** - 检测到依赖循环时返回代理
7. **最小化阻塞** - 仅在代理创建和初始化时进行阻塞同步

#### ForSingletonScope 的 MethodHandle 优化

**文件：** `core/src/com/google/inject/internal/InternalFactoryToScopedProviderAdapter.java:119-273`

这是一个针对 Singleton 的高级优化：

**实例缓存：**
```java
@LazyInit
private volatile Object value = UNINITIALIZED_VALUE;

@Override
public T get() {
    Object value = this.value;
    if (value != UNINITIALIZED_VALUE) {
        return (T) value;  // 返回缓存值
    }

    T t = super.get(context, dependency, linked);

    // 不缓存循环代理
    if (!context.areCircularProxiesEnabled() || !BytecodeGen.isCircularProxy(t)) {
        this.value = t;  // 缓存结果
    }

    return t;
}
```

**MutableCallSite 优化：**
```java
static final class SingletonCallSite extends MutableCallSite {
    Object boostrapCallSite(Object result, InternalContext context, Dependency<?> dependency) {
        // 初始化完成后，将调用点替换为常量
        if (!context.areCircularProxiesEnabled() || !BytecodeGen.isCircularProxy(result)) {
            setTarget(getHandleForConstant(source, result));  // 将调用点修补为常量
            MutableCallSite.syncAll(new MutableCallSite[] {this});
        }
        return result;
    }
}
```

这允许 JIT 编译器在初始化后将 singleton 访问内联为常量值，性能接近直接字段访问。

---

### 3. @Provides 方法的执行时机和缓存

#### @Provides 注解定义

**文件：** `core/src/com/google/inject/Provides.java`

```java
@Documented
@Target(METHOD)
@Retention(RUNTIME)
@Keep
public @interface Provides {}
```

#### @Provides 方法发现与处理

**主处理器：** `core/src/com/google/inject/internal/ProviderMethodsModule.java`

**发现流程：**
1. `ProviderMethodsModule.forModule()` 包装模块以扫描 @Provides 方法
2. `ProvidesMethodScanner` 识别 @Provides 方法及其变体：
   - `@Provides` - 普通提供者方法
   - `@ProvidesIntoSet` - 贡献到多重绑定
   - `@ProvidesIntoMap` - 贡献到映射绑定
   - `@ProvidesIntoOptional` - 可选绑定
3. 遍历类层次结构获取所有声明的方法
4. 验证方法签名并检测覆盖
5. 提取方法上的作用域注解
6. 为每个发现的 @Provides 方法创建 `ProviderMethod` 实例

#### @Provides 方法本质上就是 Provider

**文件：** `core/src/com/google/inject/internal/ProviderMethod.java:176-190`

```java
public void configure(Binder binder) {
    binder = binder.withSource(method);

    if (scopeAnnotation != null) {
        // 有作用域：结果会被缓存
        binder.bind(key).toProvider(this).in(scopeAnnotation);
    } else {
        // 无作用域：每次调用都创建新实例
        binder.bind(key).toProvider(this);
    }

    if (exposed) {
        ((PrivateBinder) binder).expose(key);
    }
}
```

**关键点：**
- `ProviderMethod` 类实现了 `Provider<T>` 接口
- 通过 `.toProvider(this)` 将自身绑定为 Provider
- 缓存策略完全取决于作用域注解

#### 缓存行为示例

**无缓存示例：**
```java
@Provides
Bob provideBob(Dagny dagny) {
    return new Bob(dagny);
}

// 每次调用都创建新实例
Bob bob1 = injector.getInstance(Bob.class);
Bob bob2 = injector.getInstance(Bob.class);
assertNotSame(bob1, bob2);  // true
```

**有缓存示例：**
```java
@Provides
@Singleton
Dagny provideDagny() {
    return new Dagny();
}

// 单例：返回缓存的实例
Dagny dagny1 = injector.getInstance(Dagny.class);
Dagny dagny2 = injector.getInstance(Dagny.class);
assertSame(dagny1, dagny2);  // true
```

#### 测试证据

**文件：** `core/test/com/google/inject/spi/ProviderMethodsTest.java:84-99`

```java
@Test
public void testProviderMethods() {
    Injector injector = Guice.createInjector(this);

    Bob bob = injector.getInstance(Bob.class);
    Bob clone = injector.getInstance(Bob.class);

    // Bob 不是 singleton，每次都是新实例
    assertNotSame(bob, clone);

    // Daughter 是 singleton，返回相同实例
    assertSame(bob.getDaughter(), clone.getDaughter());
}

@Provides
Bob provideBob(final Dagny dagny) {
    return new Bob(dagny);  // 不缓存
}

@Provides
@Singleton
Dagny provideDagny() {
    return new Dagny();  // SingletonScope 缓存
}
```

#### @Provides 方法的三种实现策略

**文件：** `core/src/com/google/inject/internal/ProviderMethod.java:65-112`

1. **MethodHandleProviderMethod (Lines 418-469)**
   使用 `MethodHandle.invokeWithArguments()` 调用

2. **FastClassProviderMethod (Lines 323-364)**
   使用字节码生成的 `BiFunction` 调用

3. **ReflectionProviderMethod (Lines 369-412)**
   回退使用 `method.invoke()` 反射调用

#### 依赖注入

- 使用 `InjectionPoint.forMethod()` 提取参数依赖
- Guice 在调用方法时自动注入参数
- 循环依赖通过代理创建处理（SingletonScope:217-250）

---

## 二、Singleton Scope 如何保证线程安全

Guice 的 SingletonScope 实现了**多层次的线程安全保障机制**，确保在多线程环境下的正确性和高性能。

### 1. 双重检查锁（Double-Checked Locking）模式

**文件：** `core/src/com/google/inject/internal/SingletonScope.java:107, 155-194`

#### 完整实现

```java
@SuppressWarnings("DoubleCheckedLocking")
volatile Object instance;  // ① volatile 确保可见性和禁止重排序

@Override
public T get() {
    // ② 第一次检查（无锁，快速路径）
    // 缓存 volatile 变量以避免多次 volatile 读取
    final Object initialInstance = instance;

    if (initialInstance == null) {
        // ③ 获取锁（带死锁检测）
        final ListMultimap<Thread, Key<?>> locksCycle =
            creationLock.lockOrDetectPotentialLocksCycle();

        try {
            // ④ 第二次检查（持锁状态，防止重复创建）
            if (instance == null) {
                // 检测到循环依赖时返回代理
                if (locksCycle.size() > 1) {
                    // ... 创建并返回循环代理
                }

                // ⑤ 创建实例
                T provided = creator.get();
                Object providedNotNull = provided == null ? NULL : provided;

                // ⑥ 写入 volatile 字段缓存结果
                instance = providedNotNull;
            }
        } finally {
            // ⑦ 释放锁
            creationLock.unlock();
        }
    }

    // ⑧ 快速返回路径
    return (initialInstance == NULL) ? null : (T) initialInstance;
}
```

#### 为什么这个 DCL 是安全的

**Java 5+ 内存模型保证：**
- `instance` 声明为 `volatile`
- Volatile 写之前的所有操作对后续 volatile 读可见
- 防止指令重排序
- 确保对象完全初始化后才对其他线程可见

**关键安全点：**
1. 第一次检查（line 159）：无锁快速路径，读取 volatile
2. 获取锁后第二次检查（line 176）：防止多线程重复创建
3. 创建后写入 volatile（line 194）：确保完整对象发布
4. 局部变量缓存（line 159, 258）：避免多次 volatile 读取开销

**代码注释说明（Lines 105, 175）：**
```java
// Line 105:
// cache volatile variable for the usual case of already initialized object

// Line 175:
// This case happens when multiple threads try to provision
// an unscoped singleton at the same time. We need to make
// sure that only one of the threads creates the singleton.
```

---

### 2. 三层锁机制

SingletonScope 使用三种不同级别的锁来处理不同的同步需求：

#### ① CycleDetectingLock（创建锁）

**文件：** `core/src/com/google/inject/internal/SingletonScope.java:138`

```java
final CycleDetectingLock<Key<?>> creationLock =
    cycleDetectingLockFactory.create(key);
```

**特性：**
- **每个单例绑定一个独立的锁**（细粒度锁定）
- 不同的单例可以**并行创建**，互不阻塞
- 支持**死锁检测**
- 支持**重入**
- 基于 `ReentrantLock` 实现

**使用位置：**
- Line 170: `creationLock.lockOrDetectPotentialLocksCycle()`
- Line 209: `creationLock.unlock()` (finally 块)

#### ② proxyCycleLock（代理循环锁）

**文件：** `core/src/com/google/inject/internal/SingletonScope.java:115, 217`

```java
final Object proxyCycleLock = new Object();

synchronized (proxyCycleLock) {
    if (instance == null) {
        if (invocationHandler == null) {
            invocationHandler = new DelegatingInvocationHandler();
        }
        T proxy = (T) BytecodeGen.newCircularProxy(rawType, invocationHandler);
        return proxy;
    }
}
```

**用途：**
- 协调代理创建和实例初始化
- 保护 `invocationHandler` 字段的访问
- 处理循环依赖时的代理创建

**关键点：**
- 使用简单的 Object 监视器锁
- 作用域仅限于代理创建逻辑
- 与 creationLock 不同，这是一个 monitor lock

#### ③ CycleDetectingLockFactory 类锁

**文件：** `core/src/com/google/inject/internal/CycleDetectingLock.java:145, 172, 190`

```java
synchronized (CycleDetectingLockFactory.class) {
    // 全局线程跟踪映射的保护
    lockThreadIsWaitingOn.put(currentThread, lockWeWant);
    locksOwnedByThread.put(currentThread, this);
}
```

**用途：**
- 保护全局死锁检测的元数据
- 维护两个静态映射：
  - `lockThreadIsWaitingOn`: 跟踪每个线程正在等待的锁
  - `locksOwnedByThread`: 跟踪每个线程持有的锁

**全局映射（Lines 80-81, 101-102）：**
```java
// 跟踪线程正在等待的锁
private static final Map<Thread, CycleDetectingLock<?>> lockThreadIsWaitingOn =
    new WeakHashMap<>();

// 跟踪线程持有的锁
private static final SetMultimap<Thread, CycleDetectingLock<?>> locksOwnedByThread =
    MultimapBuilder.hashKeys().hashSetValues().build();
```

#### 锁层级总结

| 锁类型 | 粒度 | 用途 | 性能影响 |
|--------|------|------|----------|
| **CycleDetectingLock** | 每个 Key 一个 | 单例创建同步 | 低（不同 Key 可并行） |
| **proxyCycleLock** | 每个 Scope Provider 一个 | 代理创建同步 | 低（仅循环依赖时） |
| **CycleDetectingLockFactory.class** | 全局 | 死锁检测元数据 | 极低（短暂持有） |

---

### 3. 死锁检测机制

**文件：** `core/src/com/google/inject/internal/CycleDetectingLock.java:251-276`

#### 核心算法

```java
private ListMultimap<Thread, ID> detectPotentialLocksCycle() {
    // 检测锁的持有者是否在等待当前线程
    // 如果形成循环，返回循环信息而不是阻塞

    Thread thread = Thread.currentThread();
    Thread lockOwner = lock.getOwner();

    if (lockOwner == null || lockOwner == thread) {
        return ImmutableListMultimap.of();  // 无循环
    }

    // 遍历锁等待链
    CycleDetectingLock<?> waitedOnLock = lockThreadIsWaitingOn.get(lockOwner);

    // 构建循环路径
    ListMultimap<Thread, ID> cycle = ...;

    return cycle;  // 返回循环信息
}
```

#### 工作原理

1. **跟踪锁依赖关系**
   维护线程到锁的映射关系

2. **检测等待环**
   - 当前线程想要获取锁 L1
   - L1 的持有者是线程 T2
   - T2 正在等待锁 L2
   - L2 的持有者是当前线程
   - 形成循环：当前线程 → L1 → T2 → L2 → 当前线程

3. **提前返回**
   检测到潜在死锁时，返回循环信息而不是阻塞

4. **Guice 循环依赖处理**
   SingletonScope 接收到循环信息后，创建代理而不是实际实例

#### 重入支持

**文件：** `core/src/com/google/inject/internal/CycleDetectingLock.java:132, 179, 202`

```java
private volatile int lockReentranceCount;

public ListMultimap<Thread, ID> lockOrDetectPotentialLocksCycle() {
    // 检查是否重入
    if (lock.isHeldByCurrentThread()) {
        lockReentranceCount++;  // 增加重入计数
        return ImmutableListMultimap.of();
    }

    // 非重入情况：检测循环并获取锁
    // ...
}

public void unlock() {
    if (lockReentranceCount > 0) {
        lockReentranceCount--;  // 减少重入计数
        return;
    }

    // 真正释放锁
    // ...
}
```

---

### 4. 循环依赖的处理

当 Guice 检测到循环依赖时，会创建一个代理对象来打破循环。

#### 代理创建

**文件：** `core/src/com/google/inject/internal/SingletonScope.java:220-239`

```java
// 检测到循环依赖
if (locksCycle.size() > 1) {
    // 创建代理
    synchronized (proxyCycleLock) {
        if (instance == null) {
            if (invocationHandler == null) {
                invocationHandler = new DelegatingInvocationHandler();
            }

            // 创建循环代理
            T proxy = (T) BytecodeGen.newCircularProxy(rawType, invocationHandler);

            // 将代理设置为临时实例
            instance = proxy;

            // 返回代理供依赖使用
            return proxy;
        }
    }
}
```

#### DelegatingInvocationHandler - 线程安全的代理委托

**文件：** `core/src/com/google/inject/internal/DelegatingInvocationHandler.java`

```java
final class DelegatingInvocationHandler<T> implements InvocationHandler {

    // ① volatile 委托字段确保可见性
    volatile Object delegate = UNINITIALIZED_PROXY;

    @Override
    public Object invoke(Object proxy, Method method, Object[] args)
        throws Throwable {
        // ② Volatile 读取
        Object delegate = this.delegate;

        if (delegate == UNINITIALIZED_PROXY) {
            throw new IllegalStateException("This is a proxy used to support"
                + " circular references involving providers.");
        }

        // ③ 委托给真实对象
        return method.invoke(delegate, args);
    }

    // ④ 设置真实委托对象
    void setDelegate(Object delegate) {
        this.delegate = delegate;  // Volatile 写
    }
}
```

#### 代理初始化流程

```java
// SingletonScope.java:241-250
synchronized (proxyCycleLock) {
    if (invocationHandler != null && instance == t) {
        // 代理已创建，现在设置真实委托
        invocationHandler.setDelegate(t);  // Volatile 写
        instance = null;  // 清除代理引用

        // 唤醒等待的线程
        proxyCycleLock.notifyAll();
    }
}
```

#### 线程安全保证

1. **Volatile 委托字段**
   确保委托设置对所有线程立即可见

2. **代理创建同步**
   proxyCycleLock 确保只创建一个 InvocationHandler

3. **委托设置同步**
   setDelegate() 使用 volatile 写，无需额外同步

4. **等待/通知机制**
   proxyCycleLock 上的 wait/notifyAll 协调初始化

---

### 5. 线程安全保障总结

| 方面 | 保障 | 机制 |
|------|------|------|
| **单一实例** | 每个 Key 只创建一个实例 | CycleDetectingLock + 双重检查 |
| **可见性** | 跨线程变化立即可见 | volatile 字段 + happens-before |
| **死锁预防** | 不会与 Guice 锁死锁 | CycleDetectingLock 循环检测 |
| **重入安全** | 同一线程可重新获取锁 | 重入计数跟踪 |
| **异常安全** | 失败不会缓存实例 | finally 块释放锁 |
| **并行创建** | 不同单例并行创建 | 每个 Key 独立锁，非全局锁 |
| **循环依赖** | 通过代理处理 | 代理 + volatile 委托 |
| **对象发布** | 完全初始化后才可见 | volatile 写的 happens-before |

---

### 6. 性能优化

#### 快速路径（Hot Path）- 已初始化的情况

**文件：** `core/src/com/google/inject/internal/SingletonScope.java:159-160`

```java
// 无竞争情况下的性能
final Object initialInstance = instance;  // ① 单次 volatile 读取
if (initialInstance == null) {
    // 罕见路径：仅在首次创建时进入
}
// ② 直接返回，无需加锁
return (initialInstance == NULL) ? null : (T) initialInstance;
```

**性能特点：**
- **单次 volatile 读取** - 几乎等同于普通字段读取（现代 JVM）
- **无锁** - 完全无同步开销
- **无方法调用** - 内联友好
- **接近直接字段访问的性能**

#### 慢速路径（Slow Path）- 首次创建

```java
if (initialInstance == null) {
    // ① 获取锁（需要同步开销）
    creationLock.lockOrDetectPotentialLocksCycle();

    try {
        // ② 双重检查（防止重复创建）
        if (instance == null) {
            // ③ 创建实例（实际工作）
            T provided = creator.get();

            // ④ Volatile 写入（发布对象）
            instance = providedNotNull;
        }
    } finally {
        // ⑤ 释放锁
        creationLock.unlock();
    }
}
```

**性能特点：**
- **仅执行一次** - 每个 singleton 生命周期内只执行一次
- **锁开销** - 必要的同步成本
- **死锁检测开销** - 保证安全的代价
- **可接受** - 一次性成本，后续调用全部走快速路径

#### ForSingletonScope 的额外优化

**文件：** `core/src/com/google/inject/internal/InternalFactoryToScopedProviderAdapter.java`

**MutableCallSite 优化：**
```java
// 初始化后，将调用点替换为常量
setTarget(getHandleForConstant(source, result));
MutableCallSite.syncAll(new MutableCallSite[] {this});
```

**效果：**
- JIT 编译器可以将 singleton 访问**内联为常量**
- 性能进一步提升，接近编译时常量
- 消除方法调用开销

#### 性能对比

| 场景 | 操作 | 性能 |
|------|------|------|
| **已初始化 Singleton** | 1 次 volatile 读 + 1 次比较 | ~1-2 ns |
| **未初始化 Singleton** | 锁获取 + 创建 + 锁释放 | ~100-1000 ns（取决于创建成本） |
| **普通 Provider** | 每次创建新实例 | 取决于构造成本 |
| **ForSingletonScope（优化后）** | 内联常量访问 | <1 ns |

---

## 三、关键源代码参考

### 核心功能文件映射

| 功能 | 文件路径 | 关键代码行 | 说明 |
|------|---------|-----------|------|
| **Provider 接口** | `core/src/com/google/inject/Provider.java` | - | Provider 接口定义 |
| **Provider 执行** | `core/src/com/google/inject/internal/ProviderInternalFactory.java` | 195 | 直接调用 provider.get() |
| **MethodHandle 调用** | `core/src/com/google/inject/internal/InternalMethodHandles.java` | 53 | MethodHandle 方式调用 |
| **@Provides 注解** | `core/src/com/google/inject/Provides.java` | - | 注解定义 |
| **@Provides 处理** | `core/src/com/google/inject/internal/ProviderMethod.java` | 176-190 | 配置绑定和作用域 |
| **@Provides 扫描** | `core/src/com/google/inject/internal/ProviderMethodsModule.java` | 111-142 | 方法发现和扫描 |
| **Singleton 缓存** | `core/src/com/google/inject/internal/SingletonScope.java` | 107, 155-194 | 双重检查锁实现 |
| **死锁检测** | `core/src/com/google/inject/internal/CycleDetectingLock.java` | 251-276 | 锁循环检测算法 |
| **循环代理** | `core/src/com/google/inject/internal/DelegatingInvocationHandler.java` | 26, 57-59 | Volatile 委托处理 |
| **作用域适配器** | `core/src/com/google/inject/internal/InternalFactoryToScopedProviderAdapter.java` | 66, 119-273 | ForSingletonScope 优化 |
| **Provider 工具** | `core/src/com/google/inject/util/Providers.java` | - | 工具 Provider 实现 |
| **Scope 接口** | `core/src/com/google/inject/Scope.java` | - | Scope 抽象定义 |
| **Singleton 注解** | `core/src/com/google/inject/Singleton.java` | - | @Singleton 注解 |
| **字节码生成** | `core/src/com/google/inject/internal/BytecodeGen.java` | - | 循环代理生成 |

### Provider 相关类层次

```
jakarta.inject.Provider<T>
    ↑
com.google.inject.Provider<T>
    ↑
    ├── ProviderMethod<T>                 (实现 @Provides 方法)
    ├── ConstantProvider<T>               (常量提供者)
    ├── InternalFactoryToScopedProviderAdapter  (作用域适配器)
    └── [用户自定义 Provider 实现]
```

### Scope 相关类层次

```
com.google.inject.Scope
    ↑
    ├── SingletonScope                    (单例作用域)
    ├── ThreadLocalScope                  (线程本地作用域)
    ├── NoScope                           (无作用域)
    └── [自定义 Scope 实现]
```

### 测试文件参考

| 测试文件 | 测试内容 |
|---------|---------|
| `core/test/com/google/inject/spi/ProviderMethodsTest.java` | @Provides 方法功能测试 |
| `core/test/com/google/inject/SingletonScopeTest.java` | Singleton 作用域测试 |
| `core/test/com/google/inject/internal/CycleDetectingLockTest.java` | 死锁检测测试 |
| `core/test/com/google/inject/CircularDependencyTest.java` | 循环依赖处理测试 |

### 关键概念速查

#### Provider 执行时机
- **无作用域**: 每次调用 `get()` 都执行
- **Singleton**: 第一次调用执行，后续返回缓存
- **自定义 Scope**: 取决于 Scope 实现

#### 缓存策略
- **无作用域**: 不缓存，每次创建新实例
- **@Singleton**: 缓存在 volatile 字段，双重检查锁保护
- **异常**: 不缓存，允许重试

#### 线程安全
- **Volatile 字段**: 确保可见性
- **双重检查锁**: 高性能单例创建
- **CycleDetectingLock**: 防止死锁
- **代理机制**: 处理循环依赖

#### 性能优化
- **快速路径**: 单次 volatile 读取，无锁
- **并行创建**: 每个 Key 独立锁
- **MethodHandle**: JIT 内联优化
- **MutableCallSite**: 常量折叠优化

---

## 总结

Guice 的 Provider 和 Singleton 实现展示了高度优化的依赖注入框架设计：

1. **灵活的执行策略** - Provider 支持按需创建和作用域缓存
2. **多层缓存架构** - 从结果缓存到 MethodHandle 优化
3. **严格的线程安全** - 多重锁机制和 volatile 保证
4. **智能的死锁预防** - 循环检测和代理机制
5. **极致的性能优化** - 快速路径几乎无开销

这些设计使得 Guice 在保证正确性的同时，提供了接近手写代码的性能表现。
