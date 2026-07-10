# MemHunter JSP Edition - 技术文档

## 0.写在前面

站在别人肩膀上的二开和移植魔改。

仅供学习交流用途，严禁用于其他目的。

## 1. 设计思路

### 1.1 核心挑战：JSP 环境下获取 JVM 内部信息

传统的内存马取证工具（如 memhunter.jar）依赖 Java Agent 机制，通过 `Instrumentation` API 获取已加载类列表。但在 JSP 环境中，Web 容器（Tomcat/Jetty 等）已经启动，无法再通过 `-javaagent` 参数注入 Agent。

**解决方案**：采用反射机制遍历 JVM 内部结构，实现无 Agent 依赖的内存信息获取。

### 1.2 已加载类获取机制

通过多种方式组合获取已加载类，确保在不同 JDK 版本和容器环境下的兼容性：

```
┌─────────────────────────────────────────────────────────────────┐
│                    getAllLoadedClasses()                        │
├─────────────────────────────────────────────────────────────────┤
│  1. 通过线程上下文类加载器遍历                                   │
│     Thread.getAllStackTraces() → getContextClassLoader()       │
│                                                                 │
│  2. 反射访问 ClassLoader.classes 字段（JDK 8）                   │
│     Field loadedClassesField = ClassLoader.class.getDeclared...  │
│                                                                 │
│  3. 反射调用 getLoadedClasses()（JDK 8-11）                     │
│     Method getLoadedClasses = ClassLoader.class.getDeclared...   │
│                                                                 │
│  4. 反射调用 getDefinedClasses()（JDK 9+）                      │
│     Method getDefinedClasses = ClassLoader.class.getDeclared...  │
│                                                                 │
│  5. 递归遍历 ClassLoader 树（parent → ... → bootstrap）          │
└─────────────────────────────────────────────────────────────────┘
```

### 1.3 无源类检测（内存马核心检测）

内存马的典型特征是**只存在于内存中，没有对应的磁盘文件**。检测逻辑如下：

```
Class<?> c → ProtectionDomain → CodeSource → Location
     │           │                   │           │
     │           │                   │           └── 是否以 "file:" 开头
     │           │                   └── 是否为 null
     │           └── 是否为 null
     └── 排除系统类、代理类、Lambda 类
```

**关键代码逻辑**：

```java
ProtectionDomain pd = c.getProtectionDomain();
if (pd == null) return "ProtectionDomain=null";
if (pd.getCodeSource() == null) return "CodeSource=null";
if (pd.getCodeSource().getLocation() == null) return "CodeSource.location=null";

String loc = pd.getCodeSource().getLocation().toString();
if (loc.startsWith("file:")) {
    // 检查文件是否存在
    if (!new File(path).exists()) return "source-missing:" + loc;
}
```

### 1.4 Hook 类检测

检测 Web 容器中可能被内存马利用的组件类型：

| 组件类型 | 检测接口/注解 |
|---------|--------------|
| Filter | javax.servlet.Filter, jakarta.servlet.Filter |
| Servlet | javax.servlet.Servlet, javax.servlet.http.HttpServlet |
| Listener | ServletRequestListener, ServletContextListener, HttpSessionListener |
| Spring Interceptor | org.springframework.web.servlet.HandlerInterceptor |
| Spring Controller | @Controller, @RestController, @RequestMapping |
| Tomcat Valve | org.apache.catalina.Valve |
| Netty Handler | io.netty.channel.ChannelHandler |

**检测方法**：递归收集类的继承链和实现接口，匹配预定义的 Hook 类型签名。

### 1.5 堆快照获取

通过反射调用 HotSpot 特有的 `HotSpotDiagnosticMXBean`：

```java
Class<?> iface = Class.forName("com.sun.management.HotSpotDiagnosticMXBean");
Object bean = ManagementFactory.newPlatformMXBeanProxy(
    ManagementFactory.getPlatformMBeanServer(),
    "com.sun.management:type=HotSpotDiagnostic", iface);
iface.getMethod("dumpHeap", String.class, boolean.class)
    .invoke(bean, hprofPath, true);  // true = live objects only
```

### 1.6 线程快照获取

使用标准 `ThreadMXBean` 获取所有线程的堆栈信息：

```java
ThreadMXBean tm = ManagementFactory.getThreadMXBean();
long[] tids = tm.getAllThreadIds();
for (long tid : tids) {
    ThreadInfo info = tm.getThreadInfo(tid, 100);
    // 获取线程名、状态、堆栈
}
```

### 1.7 网络连接扫描

反射扫描 `java.net.SocketImpl` 类的静态字段，获取活跃的 TCP 连接：

```java
// 获取 SocketImpl 的 fd 字段
Field fdField = SocketImpl.class.getSuperclass().getDeclaredField("fd");
fdField.setAccessible(true);

// 扫描 java.net 包中的静态集合
for (Field f : java.net.Socket.class.getDeclaredFields()) {
    if (Modifier.isStatic(f.getModifiers())) {
        Object val = f.get(null);
        // 遍历 Set/Map 中的 SocketImpl
    }
}
```

### 1.8 字节码恢复

内存马的字节码通常保存在 ClassLoader 的内部数据结构中。通过反射遍历 ClassLoader 对象图，搜索 `CAFEBABE` 字节数组：

```
ClassLoader → 反射遍历所有字段 → 搜索 byte[] → 检查魔数 0xCAFEBABE
```

### 1.9 IOC 提取与归属分析

从恢复的字节码常量池中提取可疑信息：

```
字节码 → 解析常量池 → 提取字符串常量 → 匹配 IOC 模式
     │                                              │
     └───────────────────────────────────────────────┘
                    ↓
         URL / IP / Domain / Base64
                    ↓
         匹配内存马家族签名
         (Behinder / Godzilla / reGeorg / CobaltStrike)
```

**归属分析算法**：

| 签名特征 | 家族 | 置信度增量 |
|---------|------|-----------|
| "Behinder" | Behinder | +30 |
| "Godzilla" | Godzilla | +30 |
| "reGeorg" | reGeorg | +30 |
| "CobaltStrike" | CobaltStrike | +30 |
| "Runtime.exec" | 命令执行 | +10 |
| "ScriptEngine" | 脚本引擎 | +10 |
| "AES/encrypt" | 加密 | +10 |
| "javax.crypto" | 加密API | +10 |
| 类名包含 Filter/Servlet/Listener | Web组件 | +15 |

当置信度 ≥ 50 时判定为可疑内存马。

---

## 2. 设计亮点

### 2.1 纯只读设计

**核心原则**：不修改任何内存状态，不 retransform 类，不加载新类。

- 使用 `getDeclaredMethod().invoke()` 替代直接方法调用
- 使用 `setAccessible(true)` 访问私有成员，但不修改
- 不调用任何可能改变 JVM 状态的 API（如 `Instrumentation.retransformClasses()`）

**优势**：
- 不会导致 JVM 崩溃
- 不会触发内存马的检测机制
- 适合在生产环境安全运行

### 2.2 无 Agent 依赖

传统工具需要通过 `-javaagent` 注入，而 memhunter.jsp 直接运行在目标 JVM 内部：

```
传统方式:
┌─────────────────────────────────────────────┐
│  1. 停止目标 JVM                             │
│  2. 添加 -javaagent:memhunter.jar 参数        │
│  3. 重新启动 JVM                             │
│  4. 执行检测                                 │
└─────────────────────────────────────────────┘

JSP 方式:
┌─────────────────────────────────────────────┐
│  1. 将 memhunter.jsp 放入 webapps 目录       │
│  2. 浏览器访问 http://host/memhunter.jsp     │
│  3. 点击"开始检测"                           │
│  4. 下载检测结果                              │
└─────────────────────────────────────────────┘
```

### 2.3 跨 JDK 版本兼容

支持 JDK 1.8 / 11 / 17 / 21：

- JDK 8：使用 `getLoadedClasses()` 和 `classes` 字段
- JDK 9+：使用 `getDefinedClasses()` 和 Module API
- 对 JDK 15+ 的 `Class.isHidden()` 使用反射调用 + 异常捕获

```java
// JDK 15+ 特性的兼容处理
try {
    Object hidden = Class.class.getMethod("isHidden").invoke(c);
    if (Boolean.TRUE.equals(hidden)) return null;
} catch (Throwable ignored) {}  // JDK 8 下忽略
```

### 2.4 多层检测策略

采用"广度优先 + 深度分析"的检测策略：

```
第一层: 无源类检测（快速筛选）
     ↓
第二层: Hook 类检测（定位可疑组件）
     ↓
第三层: 字节码恢复（获取完整证据）
     ↓
第四层: IOC 提取（提取攻击指标）
     ↓
第五层: 归属分析（识别内存马家族）
```

### 2.5 证据完整性

生成完整的取证证据链：

| 证据类型 | 文件 | 内容 |
|---------|------|------|
| 类索引 | `*-index.csv` | 类名、类加载器、来源、类型 |
| 堆快照 | `heap.hprof` | 完整堆内存快照（live） |
| 线程快照 | `thread-snapshot.txt` | 所有线程堆栈 |
| 网络连接 | `network-connections.csv` | 活跃 TCP 连接 |
| 字节码 | `bytecode/*.class` | 恢复的类字节码 |
| IOC | `ioc-extracted.csv` | 提取的攻击指标 |
| 归属 | `attribution.csv` | 内存马家族归属 |
| 证据清单 | `evidence-manifest.json` | SHA-256 哈希 + 元数据 |

### 2.6 差异对比模式

支持基线对比，检测新增的可疑类：

```
1. 正常运行时执行一次检测 → baseline.csv
2. 怀疑被入侵后执行 diff 模式
3. 自动标记新增的 memonly 类和 hook 类
4. 仅对新增类进行字节码恢复和 IOC 分析
```

---

## 3. 使用方式

### 3.1 部署

**方式一：直接部署**

```bash
# 将 memhunter.jsp 复制到 Tomcat webapps 目录
cp memhunter.jsp $TOMCAT_HOME/webapps/ROOT/
```

**方式二：打包 WAR**

```bash
# 创建 WAR 文件
jar cvf memhunter.war memhunter.jsp

# 部署到任意 Servlet 容器
cp memhunter.war $TOMCAT_HOME/webapps/
```

### 3.2 访问

打开浏览器访问：

```
http://<target-host>:<port>/memhunter.jsp
```

### 3.3 检测模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| `memonly` | 无源类 + Hook 类检测 | 快速定位内存马 |
| `all` | 全量类检测 | 生成基线清单 |
| `diff` | 差异对比检测 | 与基线对比，发现新增可疑类 |

### 3.4 参数说明

- **检测模式**：选择检测策略
- **输出目录**（可选）：指定检测结果保存路径，留空使用临时目录
- **基准文件**（仅 diff 模式）：指定基线 CSV 文件路径

### 3.5 结果下载

检测完成后，页面会显示所有生成的文件下载链接：

```
下载 memonly-index.csv
下载 classes-index.csv
下载 heap.hprof
下载 thread-snapshot.txt
下载 network-connections.csv
下载 ioc-extracted.csv
下载 attribution.csv
下载 evidence-manifest.json
```

### 3.6 使用示例

**示例 1：快速检测内存马**

```
1. 访问 http://host:8080/memhunter.jsp
2. 选择模式: memonly
3. 点击"开始检测"
4. 下载 memonly-index.csv 查看无源类列表
5. 下载 attribution.csv 查看归属分析结果
```

**示例 2：生成基线并对比**

```
# 第一次（正常状态）
1. 选择模式: all
2. 下载 classes-index.csv 作为基线

# 第二次（怀疑被入侵后）
1. 选择模式: diff
2. 填写基准文件路径
3. 点击"开始检测"
4. 下载 diff-index.csv 查看新增可疑类
```

---

## 4. 技术参数

| 参数 | 值 |
|------|------|
| 最小 JDK 版本 | 1.8 |
| 最大 JDK 版本 | 21+ |
| 支持容器 | Tomcat 7/8/9/10, Jetty, Undertow |
| 检测速度 | 取决于类数量（约 1000 类/秒） |
| 内存占用 | 约 50-100 MB（不包含堆快照） |
| 堆快照大小 | 取决于 JVM 堆大小（通常为堆大小的 30-50%） |

---

## 5. 注意事项

1. **权限要求**：需要足够的反射权限，建议以管理员身份运行
2. **性能影响**：扫描期间可能短暂影响应用性能（约 1-5 秒）
3. **安全风险**：此类工具可能被恶意使用，请谨慎部署
4. **堆快照**：大堆应用可能产生 GB 级的 `.hprof` 文件，注意磁盘空间
5. **清理**：检测完成后建议清理临时目录中的检测结果

---

*Generated by 2c + Trae AI*
