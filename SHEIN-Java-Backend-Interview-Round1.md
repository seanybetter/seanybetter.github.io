## 1. 准备说明

SHEIN（希音）的 Java 后端一面通常由直接的技术面试官（多为团队 Tech Lead 或资深工程师）进行，时长 45–70 分钟。整体节奏是：

1. **3–5 分钟自我介绍**：项目背景、技术栈、最熟悉的方向。
2. **15–25 分钟项目深挖**：针对你简历里的项目逐层追问（业务、架构、难点、指标、踩坑）。
3. **20–30 分钟基础八股**：Java 基础 / 并发 / JVM / MySQL / Redis / 中间件 / 网络。
4. **5–15 分钟手撕代码**：基本是 LeetCode Easy~Medium，少数会上 Hard。
5. **5 分钟反问 + HR 信息确认**。

下面整理常见考点，按出现频率与权重从高到低组织，并附上「面试官追问思路」与「参考答案要点」，方便快速复习。

---

## 2. Java 基础

### 2.1 集合框架

- `HashMap` 的底层结构？JDK 1.7 与 1.8 的区别？
  - 1.7 数组 + 链表，头插法，多线程扩容会成环。
  - 1.8 数组 + 链表 + 红黑树（链表长度 ≥ 8 且数组长度 ≥ 64 时树化），尾插法。
- `HashMap` 扩容机制、负载因子为什么是 0.75？
- `ConcurrentHashMap` 1.7（Segment 分段锁）和 1.8（CAS + synchronized 锁桶）的区别。
- `HashMap`、`Hashtable`、`ConcurrentHashMap` 的差异。
- `ArrayList` 与 `LinkedList`，扩容机制（1.5 倍）、`fail-fast` 与 `fail-safe`。
- `CopyOnWriteArrayList` 的原理与适用场景。
- `LinkedHashMap` 如何实现 LRU？

**追问思路**：put 流程 → hash 扰动函数 → 链表树化 → 红黑树退化 → 多线程问题 → 与 `ConcurrentHashMap` 对比。

### 2.2 面向对象与语言特性

- `==` 与 `equals()` 的区别，重写 `equals()` 为什么必须重写 `hashCode()`？
- `String`、`StringBuilder`、`StringBuffer` 的区别；`String` 为何 final？字符串常量池在哪里（JDK 7 后移到堆）？
- `final`、`finally`、`finalize` 的区别。
- 抽象类 vs 接口；JDK 8 的 `default` 方法，JDK 9 的私有方法。
- 反射的原理与性能开销，为什么 Spring 大量使用反射？
- 泛型擦除、PECS 原则（`? extends T` / `? super T`）。
- 异常体系：`Error`、`Exception`、`RuntimeException`，受检异常 vs 非受检异常。

### 2.3 IO 与 NIO

- BIO / NIO / AIO 的区别。
- NIO 三大核心：`Channel`、`Buffer`、`Selector`；为什么说 NIO 是同步非阻塞？
- 零拷贝（`mmap`、`sendfile`、`FileChannel.transferTo`）原理及在 Kafka、Netty 中的应用。
- Reactor 模型（单 Reactor 单线程 / 单 Reactor 多线程 / 主从 Reactor）。

---

## 3. 并发编程（高频，几乎必问）

### 3.1 线程基础

- 线程的 6 种状态（`NEW`、`RUNNABLE`、`BLOCKED`、`WAITING`、`TIMED_WAITING`、`TERMINATED`）。
- `start()` 与 `run()` 的区别；`sleep()` 与 `wait()` 的区别（是否释放锁、所属类）。
- `interrupt()`、`isInterrupted()`、`Thread.interrupted()` 的区别。
- 守护线程是什么？JVM 何时退出？

### 3.2 synchronized 与锁升级

- `synchronized` 的实现原理：对象头 Mark Word、Monitor、`monitorenter` / `monitorexit`。
- 偏向锁 → 轻量级锁 → 重量级锁 的升级过程；为什么 JDK 15 默认废弃偏向锁？
- `synchronized` 与 `ReentrantLock` 的区别（公平性、可中断、超时、Condition）。

### 3.3 volatile 与 JMM

- `volatile` 的两大语义：可见性、禁止指令重排序（内存屏障 LoadLoad / StoreStore / LoadStore / StoreLoad）。
- 为什么 `volatile` 不能保证原子性？经典的 i++ 反例。
- `happens-before` 8 条规则。
- DCL 单例为什么要加 `volatile`？

### 3.4 AQS 与并发工具

- AQS（`AbstractQueuedSynchronizer`）原理：state + CLH 双向队列 + LockSupport.park/unpark。
- `ReentrantLock` 公平锁与非公平锁的实现差异。
- `CountDownLatch`、`CyclicBarrier`、`Semaphore`、`Phaser` 的区别和使用场景。
- `ReadWriteLock`、`StampedLock`（乐观读）。

### 3.5 线程池（重中之重）

- `ThreadPoolExecutor` 的 7 大核心参数。
- 任务提交流程：核心线程 → 队列 → 非核心线程 → 拒绝策略。
- 4 种拒绝策略：`AbortPolicy`、`CallerRunsPolicy`、`DiscardPolicy`、`DiscardOldestPolicy`。
- `Executors` 提供的几种线程池为什么不推荐使用？（`newFixedThreadPool` 用 `LinkedBlockingQueue` 无界、`newCachedThreadPool` 线程数 `Integer.MAX_VALUE`，OOM 风险）。
- CPU 密集型 vs IO 密集型的线程数估算（N+1 / 2N）。
- 线程池如何监控？动态线程池怎么实现？（美团、Hippo4j 的思路）。

### 3.6 ThreadLocal

- 实现原理：`Thread` 持有 `ThreadLocalMap`，key 是弱引用。
- 内存泄漏的成因和解决（用完调 `remove()`）。
- 线程池场景下的 `ThreadLocal` 污染问题；`InheritableThreadLocal`、`TransmittableThreadLocal`。

### 3.7 并发容器与原子类

- `ConcurrentHashMap` 1.7/1.8 实现细节、`size()` 的实现（`baseCount + CounterCell`）。
- `LongAdder` vs `AtomicLong`：分段累加，减少 CAS 冲突。
- `BlockingQueue` 家族：`ArrayBlockingQueue`、`LinkedBlockingQueue`、`SynchronousQueue`、`PriorityBlockingQueue`、`DelayQueue`、`LinkedTransferQueue`。

### 3.8 经典代码题

- 三个线程交替打印 ABC（`ReentrantLock + Condition` / `Semaphore` / `LockSupport`）。
- 生产者-消费者（`wait/notify` / `BlockingQueue` / `ReentrantLock`）。
- 实现一个简易线程池。

---

## 4. JVM

### 4.1 内存结构

- JVM 内存区域：堆、方法区（元空间）、虚拟机栈、本地方法栈、程序计数器；哪些线程私有、哪些共享？
- 字符串常量池在哪里（JDK 7 后从永久代移到堆）。
- 元空间和永久代的区别，为什么 JDK 8 用元空间替代？

### 4.2 对象创建与内存模型

- 对象在内存中的布局：对象头（Mark Word + Klass Pointer）、实例数据、对齐填充。
- 对象创建流程：类加载检查 → 分配内存（指针碰撞 / 空闲列表）→ 零值初始化 → 设置对象头 → `<init>`。
- TLAB（Thread Local Allocation Buffer）。

### 4.3 垃圾回收

- 判断对象死亡：引用计数法 vs 可达性分析；GC Roots 包含哪些。
- 4 种引用：强、软、弱、虚；分别的应用场景。
- 垃圾回收算法：标记-清除、标记-复制、标记-整理、分代收集。
- 收集器：CMS（标记-清除，4 阶段）、G1（Region、记忆集 RSet、SATB）、ZGC（着色指针、读屏障，亚毫秒级）、Shenandoah。
- CMS 的缺点（碎片、Concurrent Mode Failure、Promotion Failure）。
- G1 的 Mixed GC、Humongous Object（>region/2）。
- 新生代 Minor GC 触发条件、老年代 Full GC 触发条件。
- Stop-The-World 是什么？哪些阶段会 STW？

### 4.4 类加载

- 类加载过程：加载 → 验证 → 准备 → 解析 → 初始化。
- 双亲委派机制；为什么要破坏双亲委派？典型场景：Tomcat、SPI、JDBC、OSGi。
- `ClassLoader` 的层级：Bootstrap、Extension（Platform）、Application、自定义。

### 4.5 调优与排查

- 常用工具：`jps`、`jstack`、`jmap`、`jstat`、`jinfo`、`jcmd`、`Arthas`、`MAT`、`JProfiler`。
- CPU 飙高如何排查？（top -H -p pid → printf '%x' tid → jstack 找对应栈）。
- OOM 类型：堆溢出、栈溢出、元空间溢出、直接内存溢出；如何分析 dump 文件？
- 常见 JVM 参数：`-Xmx -Xms -Xmn -XX:MetaspaceSize -XX:+UseG1GC -XX:MaxGCPauseMillis`。

---

## 5. MySQL

### 5.1 索引

- B+ 树为什么作为索引？相比 B 树、红黑树、跳表的优势？
- 聚簇索引与非聚簇索引；InnoDB 与 MyISAM 的差异。
- 回表、覆盖索引、最左前缀原则、索引下推（ICP）。
- 联合索引 `(a,b,c)` 在 `where a=? and c=?` 时如何走索引？
- 索引失效场景：函数计算、隐式类型转换、`like '%xx'`、`or` 未全部加索引、`!=`、`is not null`。

### 5.2 事务与锁

- ACID 的实现：A 靠 undo log，C 靠应用 + 约束，I 靠锁 + MVCC，D 靠 redo log。
- 4 种隔离级别 + 各自解决的问题（脏读、不可重复读、幻读）。
- MVCC 的实现：隐藏字段（`trx_id`、`roll_pointer`）+ undo log + ReadView。
- RC 与 RR 下 ReadView 生成时机的区别。
- 锁分类：表锁、行锁、记录锁、间隙锁（Gap Lock）、临键锁（Next-Key Lock）、插入意向锁。
- 死锁是怎么产生的？如何排查（`show engine innodb status`）和预防？
- `select ... for update` 加什么锁？

### 5.3 日志

- redo log（物理日志，循环写，崩溃恢复）vs binlog（逻辑日志，追加写，主从复制）vs undo log（多版本控制 + 回滚）。
- 两阶段提交（2PC）流程：prepare → 写 binlog → commit；为什么需要？
- `sync_binlog` 与 `innodb_flush_log_at_trx_commit` 双 1 配置。

### 5.4 性能优化

- 慢查询如何排查？`EXPLAIN` 关键字段（`type`、`key`、`rows`、`Extra`）。
- 一条 SQL 执行流程：连接器 → 查询缓存（8.0 移除）→ 解析器 → 优化器 → 执行器 → 存储引擎。
- 分库分表：垂直 vs 水平；分片键如何选；扩容方案（双写、一致性 hash）。
- 大表 `count(*)` 慢怎么办？`count(*)`、`count(1)`、`count(字段)` 区别。
- 深分页 `limit 100000, 10` 怎么优化？（延迟关联、游标 / 书签法）。

---

## 6. Redis

### 6.1 数据结构与底层

- 5 种基础类型 + 3 种特殊类型（HyperLogLog、Geo、Bitmap）。
- 底层编码：String（int / embstr / raw）、List（quicklist / listpack）、Hash（listpack / hashtable）、Set（intset / listpack / hashtable）、ZSet（listpack / skiplist + dict）。
- 为什么 ZSet 使用跳表而不是红黑树？
- Redis 的 SDS 相比 C 字符串的优势。

### 6.2 持久化

- RDB（快照）vs AOF（追加日志）的优劣对比。
- AOF 重写机制；`appendfsync`（always / everysec / no）。
- 混合持久化（RDB + AOF，Redis 4.0+）。

### 6.3 高可用与集群

- 主从复制流程（全量 PSYNC + 增量 + repl_backlog）。
- 哨兵（Sentinel）选主流程：Raft 选 leader → 选最优 slave → slaveof no one → 通知客户端。
- Cluster 模式：16384 个 slot、Gossip 协议、为什么是 16384？
- 脑裂问题及 `min-slaves-to-write` 配置。

### 6.4 缓存常见问题

- 缓存穿透：布隆过滤器、缓存空值。
- 缓存击穿：互斥锁、热点 key 永不过期。
- 缓存雪崩：过期时间加随机、多级缓存、熔断降级。
- 缓存与数据库一致性：先删缓存再更库 vs 先更库再删缓存？延迟双删、Canal 订阅 binlog。
- 热 key、大 key 的危害与排查（`redis-cli --hotkeys` / `--bigkeys`）。

### 6.5 分布式锁

- `SET key value NX EX` + 唯一标识 + Lua 脚本释放锁。
- 锁续期：Redisson 的看门狗（Watchdog）。
- RedLock 算法及其争议（Martin Kleppmann vs antirez）。

### 6.6 高性能原因

- 纯内存、单线程（Redis 6 引入多线程 IO）、IO 多路复用（epoll）、高效数据结构、自定义 RESP 协议。

---

## 7. Spring / SpringBoot / SpringCloud

### 7.1 IOC / AOP

- Bean 生命周期：实例化 → 属性填充 → `Aware` → `BeanPostProcessor.before` → `init` → `BeanPostProcessor.after` → 使用 → 销毁。
- 三级缓存如何解决循环依赖？为什么必须三级（提前暴露 ObjectFactory，支持 AOP 代理）？
- 构造器注入的循环依赖能否解决？（不能，Spring 抛 `BeanCurrentlyInCreationException`）。
- AOP 实现方式：JDK 动态代理（接口）vs CGLIB（继承），SpringBoot 2.x 默认 CGLIB。
- `@Transactional` 失效场景：自调用、private、异常类型不匹配、try-catch 吞掉异常、多线程、传播行为不当。

### 7.2 SpringBoot

- 自动配置原理：`@SpringBootApplication` → `@EnableAutoConfiguration` → `AutoConfigurationImportSelector` → `META-INF/spring.factories`（2.7+ 改为 `META-INF/spring/...AutoConfiguration.imports`）。
- starter 的设计思路；如何自定义一个 starter。
- 内嵌 Tomcat 的启动流程。

### 7.3 SpringMVC

- 一次请求处理流程：`DispatcherServlet` → `HandlerMapping` → `HandlerAdapter` → `Controller` → `ViewResolver`。
- `@RequestParam`、`@PathVariable`、`@RequestBody` 区别。

### 7.4 SpringCloud / 微服务

- 注册中心对比：Eureka（AP）、Nacos（AP/CP 可切换）、Zookeeper（CP）、Consul。
- 配置中心：Nacos、Apollo。
- 网关：Gateway vs Zuul；过滤器链。
- 熔断限流：Hystrix（已停更）、Sentinel、Resilience4j；常见限流算法（计数器、滑动窗口、漏桶、令牌桶）。
- 分布式事务：2PC / 3PC、TCC、Saga、本地消息表、可靠消息（RocketMQ 事务消息）、Seata（AT/TCC/Saga/XA）。

---

## 8. 消息队列

> SHEIN 大量使用 RocketMQ / Kafka，会问得比较深。

- Kafka 与 RocketMQ 的对比（吞吐、延迟、事务、顺序、生态）。
- Kafka 的 ISR、HW、LEO；为什么 Kafka 高吞吐？（顺序写、零拷贝、批量、分区并发、PageCache）。
- 如何保证消息不丢失？（生产端 ack=-1 + 重试；Broker 多副本 + 刷盘策略；消费端手动提交 offset）。
- 如何保证消息不重复消费？（业务幂等：唯一键、状态机、Token、去重表 / Redis）。
- 如何保证顺序消费？（单分区单消费者、RocketMQ 顺序消息）。
- 消息积压怎么处理？（扩消费者 + 扩 partition、临时转储、批量消费、提升下游处理能力）。
- RocketMQ 事务消息流程（half message → 本地事务 → commit/rollback → 回查）。
- 延时消息实现（RocketMQ 内置 18 个等级；Kafka 一般用时间轮 + 内部 topic）。

---

## 9. 网络与操作系统

- TCP 三次握手、四次挥手；为什么不是两次？为什么 `TIME_WAIT` 是 2MSL？
- TCP 拥塞控制（慢启动、拥塞避免、快重传、快恢复）。
- HTTP 与 HTTPS 的区别；TLS 握手过程；HTTPS 性能优化。
- HTTP/1.1、HTTP/2（多路复用、头部压缩 HPACK、Server Push）、HTTP/3（QUIC、基于 UDP）。
- 长连接、Keep-Alive、连接池。
- IO 多路复用：select / poll / epoll 的区别；epoll 的水平触发与边缘触发。
- 进程与线程的区别；协程是什么？Java 中的 Loom 虚拟线程。
- 用户态与内核态切换的开销。

---

## 10. 设计模式与设计能力

### 10.1 常考设计模式

- 单例：饿汉、懒汉、DCL、静态内部类、枚举（Effective Java 推荐）。
- 工厂、策略、模板方法、责任链（Spring 拦截器、网关过滤器）、观察者、装饰器（IO 流）、代理（动态代理 / Spring AOP）、建造者。
- Spring 中用了哪些设计模式？（工厂、单例、代理、模板、观察者、责任链、装饰器、适配器）。

### 10.2 系统设计（高频场景）

> SHEIN 是跨境电商，会偏向电商、海量商品、秒杀、库存场景。

- **秒杀系统设计**：
  - 前端：静态化、CDN、按钮防抖、验证码 / 滑块。
  - 网关：限流（令牌桶）、黑名单、风控。
  - 应用：库存预热到 Redis、Lua 原子扣减、消息队列异步下单、最终一致性。
  - 兜底：超卖防护、防刷、降级。
- **库存扣减方案**：DB 悲观锁、乐观锁（version）、Redis 预扣 + DB 异步对账、分段库存（解决热点）。
- **订单号生成**：UUID、雪花算法 Snowflake（时钟回拨问题如何解决）、号段模式（美团 Leaf）、Redis incr。
- **短链系统**、**Feed 流（推 / 拉 / 推拉结合）**、**评论系统**、**优惠券系统**。
- **分布式 ID 方案对比**：UUID、DB 自增、号段、Snowflake、TinyID、Leaf、Uidgenerator。

---

## 11. 手撕代码（一面常见题）

> 一面的算法题强度：简单到中等；要求边界正确、思路清晰、能口述复杂度。

| 频率 | 题目 | 涉及考点 |
| --- | --- | --- |
| ★★★★★ | 反转链表（迭代 + 递归）| 指针操作 |
| ★★★★★ | 两数之和 | 哈希表 |
| ★★★★ | 三数之和 | 排序 + 双指针 |
| ★★★★ | 合并两个有序链表 / K 个有序链表 | 链表 / 优先队列 |
| ★★★★ | 二叉树的层序遍历 / 锯齿层序 | BFS |
| ★★★★ | LRU 缓存 | LinkedHashMap / 双向链表 + HashMap |
| ★★★★ | 最长无重复子串 | 滑动窗口 |
| ★★★ | 接雨水 | 双指针 / 单调栈 |
| ★★★ | 岛屿数量 | DFS / BFS / 并查集 |
| ★★★ | 数组中第 K 大的元素 | 快速选择 / 堆 |
| ★★★ | 螺旋矩阵 | 模拟 |
| ★★★ | 字符串相加 / 大数相加 | 模拟进位 |
| ★★ | 翻转字符串中的单词 | 双指针 |
| ★★ | 最长回文子串 | 中心扩散 / DP |
| ★★ | 二叉树最近公共祖先 | 递归 |
| ★★ | 用两个栈实现队列 | 栈 |
| ★ | 单例模式（手写 DCL）| 并发 |
| ★ | 三个线程交替打印 ABC | 并发 |
| ★ | 实现一个简单的阻塞队列 | 并发 |

---

## 12. 项目深挖（必问，决定通过率）

围绕你简历上的项目，面试官会按以下维度依次追问，建议提前准备 STAR 模型回答：

1. **背景与业务**：是什么业务？日活 / QPS / 数据量？你在团队中扮演什么角色？
2. **整体架构**：画一画？为什么这么选型？有没有备选方案对比？
3. **难点与亮点**：最有挑战的点是什么？你是怎么解决的？带来了多少收益（量化）？
4. **关键技术细节**：
   - 高并发：限流、降级、熔断、缓存、异步、削峰。
   - 数据一致性：分布式事务、补偿、对账。
   - 性能优化：JVM 调优、SQL 优化、缓存设计、批处理。
5. **故障与复盘**：线上有没有出过问题？根因是什么？如何复盘的？做了什么改进？
6. **如果重做**：现在让你重新设计，你会怎么改？

**自检清单**：

- [ ] 每个项目都能讲清 QPS、TPS、RT、数据量、机器规格。
- [ ] 每个技术选型都有「为什么不用 X」的对比答案。
- [ ] 每个亮点都能下钻到代码 / 配置层面的实现细节。
- [ ] 准备 1–2 个真实踩坑故事（OOM、死锁、缓存击穿、消息积压等）。

---

## 13. 软素质 & 反问环节

### 常见软素质问题

- 你最近在学什么新技术？
- 工作中遇到过最大的困难是什么？怎么解决的？
- 和同事 / 产品有过冲突吗？怎么处理的？
- 为什么想来 SHEIN？了解我们业务吗？
- 有没有其他 offer？期望薪资？

### 推荐反问

- 团队当前的业务方向和未来 1 年规划？
- 团队的技术栈、规模、人员构成？
- 入职后我会负责哪一块？是新业务还是存量系统？
- 团队的 on-call、加班、晋升机制如何？
- 您觉得我今天的表现哪里还可以加强？

---

## 14. 复习建议

1. **优先级**：项目 ≥ 并发 ≥ MySQL ≥ JVM ≥ Redis ≥ Spring ≥ MQ ≥ 网络 ≥ 算法 ≥ 设计模式。
2. **复习节奏**：先把上面每节的「高频题」过一遍能口述，再针对自己薄弱的部分深挖源码。
3. **手撕练习**：LeetCode HOT 100 + 剑指 Offer，重点把「链表 / 二叉树 / 双指针 / 滑动窗口 / 动态规划」练熟。
4. **场景题**：电商秒杀、库存、订单、优惠券、推荐 Feed 至少各准备一套自己的方案。
5. **模拟面试**：找朋友或用录音自问自答，重点训练「30 秒说清思路 + 主动引导面试官」。

祝面试顺利，早日拿到 SHEIN 的 offer！
