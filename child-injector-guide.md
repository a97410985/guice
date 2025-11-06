# Guice Child Injector 使用指南

## 概述

Child Injector 是 Guice 提供的层级依赖注入功能。子 injector 继承父 injector 的配置，但反之不成立。

**API 入口：**
- `Injector.createChildInjector(Module... modules)`
- `Injector.createChildInjector(Iterable<? extends Module> modules)`

## 使用场景

### 1. 创建隔离的依赖注入环境

当你需要在同一个应用中创建多个具有不同配置或作用域的模块时：

```java
Injector parent = Guice.createInjector(new CoreModule());
Injector pluginA = parent.createChildInjector(new PluginAModule());
Injector pluginB = parent.createChildInjector(new PluginBModule());
```

### 2. PrivateModule 的底层实现

PrivateModule 使用 child injector 实现绑定的隐藏和选择性暴露：

```java
public class FooBarBazModule extends PrivateModule {
  protected void configure() {
    bind(Foo.class).to(RealFoo.class);
    expose(Foo.class);  // 只暴露 Foo

    bind(SomeImplementationDetail.class);  // 保持私有
  }
}
```

### 3. 插件系统或模块化架构

每个插件拥有独立的依赖环境，但可以访问核心服务：

```java
// 核心服务在父 injector
Injector core = Guice.createInjector(new CoreServicesModule());

// 各个插件在子 injector 中有独立配置
Injector plugin1 = core.createChildInjector(new Plugin1Module());
Injector plugin2 = core.createChildInjector(new Plugin2Module());
```

### 4. 测试场景

在测试中覆盖部分绑定而不影响主 injector：

```java
Injector production = Guice.createInjector(new ProductionModule());
Injector test = production.createChildInjector(new TestOverridesModule());
```

## 限制和约束

### 1. 不能共享显式绑定

**❌ 错误示例：**
```java
Module bindsA = new AbstractModule() {
  protected void configure() {
    bind(A.class).toInstance(new A());
  }
};

Injector parent = Guice.createInjector(bindsA);
parent.createChildInjector(bindsA);  // 抛出 CreationException
```

**错误信息：**
```
A was bound multiple times.
```

**来源：** `ParentInjectorTest.java:49-61`

---

### 2. 父 Injector 不能覆盖子 Injector 的绑定

一旦子 injector 创建了某个绑定，父 injector 就不能再创建该绑定（即使是 JIT binding）。

**❌ 错误示例：**
```java
Injector parent = Guice.createInjector();
parent.createChildInjector(bindsA);  // 子 injector 绑定了 A
parent.getInstance(A.class);  // 抛出 ConfigurationException
```

**错误信息：**
```
Unable to create binding for A because it was already configured
on one or more child injectors or private modules.
```

**来源：** `ParentInjectorTest.java:64-77`

**实现细节：**
当子 injector 创建绑定时，会调用 `jitBindingData.banKeyInParent(key, ...)` 来阻止父 injector 创建相同的绑定。

```java
// InjectorImpl.java:928
jitBindingData.banKeyInParent(key, bindingData, binding.getSource());
```

---

### 3. 子 Injector 不能绑定父 Injector 的 JIT Binding

如果父 injector 已经创建了 JIT binding，子 injector 不能再创建显式绑定。

**❌ 错误示例：**
```java
Injector parent = Guice.createInjector();
parent.getInstance(A.class);  // 在父 injector 中创建 JIT binding
parent.createChildInjector(bindsA);  // 抛出 CreationException
```

**错误信息：**
```
A just-in-time binding to A was already configured on a parent injector.
```

**来源：** `ParentInjectorTest.java:80-93`

---

### 4. 子 Injector 的绑定对父 Injector 不可见

父 injector 无法访问子 injector 的绑定。

**❌ 错误示例：**
```java
Injector parent = Guice.createInjector();
parent.createChildInjector(bindsB);
parent.getBinding(B.class);  // 抛出 ConfigurationException
```

**来源：** `ParentInjectorTest.java:126-134`

---

## Binding 继承规则

### 子 Injector 继承的内容

子 injector 从父 injector 继承以下配置：

#### ✅ 1. 所有显式绑定

```java
Injector parent = Guice.createInjector(new AbstractModule() {
  protected void configure() {
    bind(B.class).to(RealB.class);
  }
});

Injector child = parent.createChildInjector();
assertSame(RealB.class, child.getInstance(B.class).getClass());
```

**来源：** `ParentInjectorTest.java:109-113`

---

#### ✅ 2. 作用域 (Scopes)

```java
Injector parent = Guice.createInjector(new AbstractModule() {
  protected void configure() {
    bindScope(MyScope.class, Scopes.SINGLETON);
  }
});

Injector child = parent.createChildInjector(new AbstractModule() {
  protected void configure() {
    bind(A.class).in(MyScope.class);  // 使用父 injector 的 scope
  }
});
```

**来源：** `ParentInjectorTest.java:137-155`

---

#### ✅ 3. 拦截器 (Interceptors)

```java
Injector parent = Guice.createInjector(new AbstractModule() {
  protected void configure() {
    bindInterceptor(
      Matchers.any(),
      Matchers.returns(Matchers.identicalTo(A.class)),
      returnNullInterceptor
    );
  }
});

Injector child = parent.createChildInjector(new AbstractModule() {
  protected void configure() {
    bind(C.class);  // C 的方法会被父 injector 的拦截器拦截
  }
});
```

**来源：** `ParentInjectorTest.java:166-190`

---

#### ✅ 4. 类型转换器 (Type Converters)

```java
Injector parent = Guice.createInjector(new AbstractModule() {
  protected void configure() {
    convertToTypes(Matchers.any(), listConverter);
  }
});

Injector child = parent.createChildInjector(new AbstractModule() {
  protected void configure() {
    bind(String.class).annotatedWith(Names.named("B")).toInstance("buzz");
  }
});

// 子 injector 可以使用父 injector 的 type converter
List<?> result = child.getInstance(Key.get(List.class, Names.named("B")));
```

**来源：** `ParentInjectorTest.java:193-198`

---

### JIT Binding 的特殊规则

Just-In-Time (JIT) bindings 在父子 injector 之间有特殊的处理逻辑。

#### 规则 1: JIT Bindings 优先在父 Injector 中创建

当子 injector 需要创建 JIT binding 时，会先尝试在父 injector 中创建，这样可以实现跨 injector 共享实例。

**实现代码：** `InjectorImpl.java:893-915`

```java
private <T> BindingImpl<T> createJustInTimeBindingRecursive(
    Key<T> key, Errors errors, boolean jitDisabled, JitLimitation jitType)
    throws ErrorsException {
  // 优先让父 injector 创建 JIT binding
  if (parent != null) {
    try {
      return parent.createJustInTimeBindingRecursive(...);
    } catch (ErrorsException ignored) {
      // 父 injector 创建失败，才在当前 injector 创建
    }
  }

  // 检查是否被禁止
  if (jitBindingData.isBannedKey(key)) {
    throw errors.childBindingAlreadySet(key, sources).toException();
  }

  // 在当前 injector 创建 JIT binding
  BindingImpl<T> binding = createJustInTimeBinding(key, errors, jitDisabled, jitType);
  jitBindingData.banKeyInParent(key, bindingData, binding.getSource());
  jitBindingData.putJitBinding(key, binding);
  return binding;
}
```

**效果示例：**

```java
Injector parent = Guice.createInjector();
Injector child = parent.createChildInjector();

// 两个 injector 返回同一个实例！
assertSame(child.getInstance(A.class), parent.getInstance(A.class));

// 多个子 injector 也共享同一个实例
Injector anotherChild = parent.createChildInjector();
assertSame(anotherChild.getInstance(A.class), parent.getInstance(A.class));

// 孙子 injector 也共享祖先的实例
Injector grandchild = child.createChildInjector();
assertSame(grandchild.getInstance(A.class), parent.getInstance(A.class));
```

**来源：** `ParentInjectorTest.java:96-106`

---

#### 规则 2: 防止绑定冲突

一旦在某个 injector 创建了 JIT binding，会"禁止"其父 injector 创建相同的 key。

**实现代码：** `InjectorImpl.java:921-924`

```java
Set<Object> sources = jitBindingData.getSourcesForBannedKey(key);
if (jitBindingData.isBannedKey(key)) {
  throw errors.childBindingAlreadySet(key, sources).toException();
}
```

---

#### 规则 3: 显式绑定阻止 JIT Binding 提升

要将 JIT binding 固定在当前 injector 而不让它提升到父 injector，需要使用显式绑定。

**重要提示：** `Injector.java:224-232`

> When using hierarchical injectors, extra care is required to ensure that
> bindings are associated with the correct injector. Statements that are
> otherwise unnecessary - such as `bind(ServiceImpl.class);` - become critical
> to associate the binding with this particular injector, otherwise Guice may
> promote the binding to an ancestor injector.

**示例：**

```java
// ❌ ServiceImpl 会被提升到父 injector
Injector child = parent.createChildInjector(new AbstractModule() {
  protected void configure() {
    bind(Service.class).to(ServiceImpl.class);
  }
});

// ✅ 显式绑定 ServiceImpl 防止提升
Injector child = parent.createChildInjector(new AbstractModule() {
  protected void configure() {
    bind(Service.class).to(ServiceImpl.class);
    bind(ServiceImpl.class);  // 关键！强制在当前 injector 中创建
  }
});
```

**注意：** 对于 linked binding `bind(Service.class).to(ServiceImpl.class);`：
- `Service` 的绑定会关联到当前 injector
- `ServiceImpl` 的绑定仍可能被提升到父 injector（除非显式绑定）

---

### 特殊绑定

#### 1. Injector.class

每个 injector 都绑定到自己，这是唯一允许父子 injector 都绑定的 key。

```java
Injector parent = Guice.createInjector(new AbstractModule() {
  protected void configure() {
    bind(D.class);
  }
});

Injector child = parent.createChildInjector(new AbstractModule() {
  protected void configure() {
    bind(E.class);
  }
});

D d = child.getInstance(D.class);
assertSame(d.injector, child);  // D 在 child 中绑定，注入 child injector

E e = child.getInstance(E.class);
assertSame(e.injector, parent);  // E 的 JIT binding 提升到 parent，注入 parent injector
```

**来源：** `ParentInjectorTest.java:214-230`

---

#### 2. Singleton 作用域

Singleton 在各自的 injector 中是独立的，不共享实例。

PrivateModule 文档说明：
> The scope of a binding is constrained to its environment. A singleton bound
> in a private module will be unique to its environment. But a binding for the
> same type in a different private module will yield a different instance.

**来源：** `PrivateModule.java:75-77`

---

## JIT Binding 创建策略

Guice 创建 JIT binding 的策略（按优先级）：

1. **Internalizing Providers** - 如果请求 `Provider<T>`，委托给 `T` 的绑定
2. **Converting constants** - 类型转换
3. **@ImplementedBy 和 @ProvidedBy 注解** - 仅适用于无注解的 key
4. **Raw type 的构造函数** - 仅适用于无注解的 key

**来源：** `InjectorImpl.java:933-944`

```java
/**
 * Returns a new just-in-time binding created by resolving {@code key}.
 * The strategies used to create just-in-time bindings are:
 *
 * <ol>
 *   <li>Internalizing Providers. If the requested binding is for
 *       {@code Provider<T>}, we delegate to the binding for {@code T}.
 *   <li>Converting constants.
 *   <li>ImplementedBy and ProvidedBy annotations. Only for unannotated keys.
 *   <li>The constructor of the raw type. Only for unannotated keys.
 * </ol>
 */
private <T> BindingImpl<T> createJustInTimeBinding(
    Key<T> key, Errors errors, boolean jitDisabled, JitLimitation jitType)
    throws ErrorsException {
  // ... 实现代码
}
```

---

## 实践建议

### 1. 明确绑定的归属

使用 child injector 时，要明确哪些绑定应该在哪个 injector 中创建。

```java
// 推荐：明确指定
parent.createChildInjector(new AbstractModule() {
  protected void configure() {
    bind(Service.class).to(ServiceImpl.class);
    bind(ServiceImpl.class);  // 明确在 child 中创建
  }
});
```

### 2. 使用显式绑定控制 JIT Binding 位置

如果不想让 JIT binding 提升到父 injector，使用显式绑定：

```java
bind(MyClass.class);  // 强制在当前 injector 创建
```

### 3. 避免绑定冲突

- 不要在父子 injector 中绑定相同的 key
- 先创建 child injector，再从 parent 获取实例（避免 JIT binding 冲突）

### 4. 理解作用域的隔离性

每个 injector 的 singleton 是独立的，如果需要共享单例，应该在父 injector 中绑定。

### 5. 查询父 injector

```java
Injector parent = Guice.createInjector(moduleA);
Injector child = parent.createChildInjector(moduleB);

assertSame(parent, child.getParent());
assertNull(parent.getParent());
```

**来源：** `ParentInjectorTest.java:116-123`

---

## 相关 API

### 创建 Child Injector

```java
Injector createChildInjector(Iterable<? extends Module> modules)
Injector createChildInjector(Module... modules)
```

### 获取父 Injector

```java
Injector getParent()  // 顶层 injector 返回 null
```

### 查询绑定

```java
Map<Key<?>, Binding<?>> getBindings()  // 不包括父 injector 的绑定
Map<Key<?>, Binding<?>> getAllBindings()  // 不包括父 injector 的绑定
```

注意：`getBindings()` 和 `getAllBindings()` 都不包括从父 injector 继承的绑定。

**来源：** `Injector.java:96-115`

---

## 总结

Child Injector 是 Guice 提供的强大功能，允许创建层级化的依赖注入环境。关键要点：

1. **继承性：** 子 injector 继承父 injector 的所有配置（绑定、作用域、拦截器、转换器）
2. **单向性：** 父 injector 无法访问子 injector 的绑定
3. **JIT 提升：** JIT bindings 会尽可能在父 injector 中创建以实现共享
4. **冲突预防：** 严格的规则防止父子 injector 之间的绑定冲突
5. **显式控制：** 使用显式绑定可以精确控制绑定的创建位置

合理使用 child injector 可以实现模块化、插件化的架构设计，同时保持依赖注入的优势。

---

## 参考代码

- `core/src/com/google/inject/Injector.java` - 接口定义和文档
- `core/src/com/google/inject/internal/InjectorImpl.java` - 实现逻辑
- `core/test/com/google/inject/ParentInjectorTest.java` - 测试用例
- `core/src/com/google/inject/PrivateModule.java` - PrivateModule 实现
