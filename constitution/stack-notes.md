# 技术栈附录

`~/.claude/CLAUDE.md`（全局宪法）的配套文件。宪法放通则，这里放按栈整理的具体坑。
每条的形状是：**现象 → 原因 → 做法**。全部来自真实项目的踩坑记录，多数属于「编译通过、测试不报、运行期才静默出错」。

版本相关的条目标了版本；所在项目版本不同时先核实再套用。

---

## Java / Spring

### 事务

- **`@Transactional` 被同类方法自调用时静默失效。** 注解靠代理生效，同类内部互调不经过代理：没事务、不报错、编译和单测都过。
  判别：凡是「循环调用一个带 `@Transactional` 的方法」，先问它俩是不是同一个类。
  做法：把事务方法拆到独立 Bean。
- **`@TransactionalEventListener(AFTER_COMMIT)` 在没有事务上下文时不投递事件。** 与上一条叠加的表现是「记录都标成已投递了，下游一条没收到」。
- **`AFTER_COMMIT` 监听器里出错是静默的**：主事务早已提交，失败只在日志里。验收时单独查下游表。
- **批处理里一条一个事务**：用 `REQUIRES_NEW`，且方法放在独立 Bean 上。一条失败不该回滚整批。
- **「换个事务重试」是为了拿新快照**，不只是重来一次（见下文 MySQL 的 REPEATABLE READ 一条）。就地循环重试多少次都是同一个结果。

### 类型与装配

- **`Integer.valueOf(1).equals(x.getStatus())` 在字段改成枚举后恒为 false。** `equals(Object)` 接受任何类型，编译器抓不到。改列类型后全仓搜这种写法。
- **Bean 属性拷贝对类型不匹配的属性静默跳过**，字段变 null。实体改了类型而传输对象没改，就是一处静默 null。
  做法：Form / VO 与实体每一对互转配一个字段映射测试（每个字段赋值、拷贝、逐个断言），以后任何一边改类型它会先红。
- **状态 / 类型列用枚举，不用 `Integer` 加具名常量**；0/1 标记用 `Boolean`，不要为它造「是否」枚举；真数值保持数值类型，只有哨兵值配具名常量。
- **枚举的取值字段名要与框架约定的访问器对上。** 手写一个返回 null 的访问器糊过编译，校验白名单就成了一串 null，任何取值都判非法。
- **多实现装配用 `List` 加各实现自报类型，不用 `Map<枚举, 处理器>`。** 后者是「枚举键 Map 用字符串查、永远查不到」的温床。候选可能为空时用 `ObjectProvider`，否则启动失败。
- **下层需要反向取数时用依赖倒置**：下层定接口，上层实现并注册为 Bean。不要调整模块顺序去迁就。
- **Lombok `@Data` 的异常类里不要声明 `message` 字段。** 生成的 `getMessage()` 会覆盖 `Throwable.getMessage()`，返回那个从未赋值的字段，全系统的异常提示变成 null。
- **JDK 23 起默认不做 classpath 隐式注解处理**，Lombok 要在编译插件里显式声明 `annotationProcessorPaths`。

### 写法

- **多行 SQL / JSON / 脚本用文本块加 `.formatted()`，不用 `+` 拼接。** 拼接漏一个空格就成了 `FROM tWHERE`，只在走到那个分支时才炸。
  不要用脚本批量把拼接改成文本块，带变量的拼接会被从中间切断。
- **不写内联全限定类名**，用 import。
- **线程池队列要有界。** 无界队列下拒绝策略永不触发，积压全在堆里。不同重要程度的任务用不同的池隔离。
- **业务校验失败默认是用户级错误，不是系统错误。** 混在一起后，「用户重复点了一次」和「数据库连不上」会出现在同一条告警曲线上。

### 构建与依赖

- **不抄传递依赖**，用到什么直接声明什么。
- **成对的库版本要一起管。** 只在依赖管理里声明其中一个，另一个会按 Maven「同深度先声明者胜」被别的依赖拽回旧版。
- **`mvn dependency:analyze` 基于字节码**，靠反射或配置装配的依赖都会被误报成 unused，不能照着告警删。
- **Spring Boot 启动失败后，非守护线程可能把 JVM 吊住不退。** 僵尸进程在 Windows 上锁着 jar 和日志：`clean` 静默失败、启动的还是旧包、读到的是上一轮的堆栈。
  线索：两次报错里的连接 id 和本地端口完全相同。端口被占时换端口，不要盲目 kill（可能是别人的调试实例）。
- **资源过滤配置可能让 profile 占位符没被替换**，集成测试启动时报 profile 名非法。先用环境变量指定 profile 绕过，改构建配置前先问。
- **升依赖后不 `clean` 的「编译通过」不可信。** 源码没变时 maven-compiler 的增量判断可能不重编，`target/classes` 还是旧依赖编出来的；到 `mvn test` 才在运行期报 `NoClassDefFoundError`，看上去像测试坏了。
  做法：改完版本号第一次构建一律 `mvn clean ...`。
- **换 starter 之前读它的配置元数据。** 名字相近的 starter 可能编译、单测全过，而真正要的自动配置根本不在里面、yaml 里的配置项也没人读，启动时才因缺 Bean 失败。
  做法：解开 jar 看 `META-INF/spring-configuration-metadata.json` 的前缀与 `AutoConfiguration.imports`；再用 `ApplicationContextRunner` 装上那个自动配置，断言 Bean 存在、属性真绑上了（不用连真的中间件）。改坏 starter 时这条用例要能红，反证一次。
- **构建插件版本显式锁定**（surefire 等）。不写时用的是本机 Maven 自带的默认绑定，换机器、换 Maven 版本就是另一版。
  surefire 3.6 起，在 `@BeforeAll` 里被 `assumeTrue` 整类跳过的测试按用例逐个记为 skipped（3.5 记为 0 个），跳过数会突然变大，实际执行数不变。

### Spring Boot 4 / Jackson 3 / Redisson 4 / Tika 4（版本相关）

- Jackson 3 的包名是 `tools.jackson.*`；`ObjectMapper` 不可变，配置走 `JsonMapper.builder()`；序列化器基类叫 `ValueSerializer` / `ValueDeserializer`；`JacksonException` 是非受检异常。
- `spring-boot-starter-aop` 改名 `spring-boot-starter-aspectj`。
- `@SpringBootApplication(exclude = ...)` 里不能写 classpath 上不存在的类，会直接启动失败。
- `spring.jackson` 的枚举 / 日期开关挪到了 `datatype.*` 下，写错是启动期硬失败。
- Redisson 4 不再把空密码当成「没有密码」：配置里留一行空的密码会对无密码 Redis 照发 AUTH 而启动失败。
- Spring Data Redis 4 默认异步写缓存：写完立刻读偶发读不到，晚到的写可能盖掉刚做的清除。需要读己之写时改回同步。
- **Jackson 3 默认开着 `FAIL_ON_NULL_FOR_PRIMITIVES`**：记录类里的 `int` / `long` 等基本类型字段在 JSON 里缺失时直接抛异常。消息字段改名时，消费方不认旧名就会把发版间隙里的旧消息整条当坏数据丢掉。
  做法：新字段上加 `@JsonAlias("旧名")`（注解仍在 `com.fasterxml.jackson.annotation`），用一条「旧格式能读」的用例钉住，去掉别名时它要红。
- **Spring Boot 4.2 把 4.1 的 `spring-boot-starter-amqp` 拆成了三个**，名字很像、内容完全不同：
  - `spring-boot-starter-amqp`：通用 AMQP 1.0（qpid protonj2），不带 spring-rabbit；
  - `spring-boot-starter-amqp-rabbitmq`：RabbitMQ 的 **AMQP 1.0 客户端**，配置前缀 `spring.amqp.rabbitmq`；
  - `spring-boot-starter-rabbitmq`：**经典 RabbitMQ**（AMQP 0.9.1、`RabbitTemplate`、`spring.rabbitmq.*`），自动配置在 `org.springframework.boot.rabbitmq.autoconfigure`（4.1 时在 `...boot.amqp.autoconfigure`）。
  沿用旧 starter：pom 不报错，`RabbitTemplate` 整包消失才编译失败；选成 `amqp-rabbitmq`：编译、单测都过，启动时缺 `ConnectionFactory`。用经典 Rabbit 的项目换 `spring-boot-starter-rabbitmq`。
- **Apache Tika 4 把 `TikaConfig` 移出了 tika-core**，`Detector.detect` 的签名变成 `(TikaInputStream, Metadata, ParseContext)`。
  做法：`new DefaultDetector()`（就是 3.x 里 `new TikaConfig().getDetector()` 拿到的那个），无状态、可复用。实测 119 个样本与 3.3 的探测结果逐条一致。tika-core 4 多了 commons-secure-xml、commonmark 等运行期传递依赖。

---

## MySQL / MyBatis-Plus

- **时间戳只认数据库一个时钟。** `create_time` / `update_time` 由 DDL 的 `DEFAULT CURRENT_TIMESTAMP` 与 `ON UPDATE CURRENT_TIMESTAMP` 产生，代码里不填，自定义 `UPDATE` 里也不写 `update_time = now()`。
  没有 `ON UPDATE` 兜底的时间列（审批时间之类）必须显式写。
- **MyBatis-Plus 的 `@TableField(fill = ...)` 只要存在，INSERT 就会带上该列且跳过判空**，null 被显式写入并覆盖 DDL 默认值。停掉填充处理器不够，注解要一起摘。
- **JDBC 连接串要锁定会话时区**：`connectionTimeZone=<时区>&forceConnectionTimeZoneToSession=true`。
  `serverTimezone` 只影响 Java 对象转换，不改变会话时区，也不影响 `now()` 的求值。
  排查：`SELECT @@session.time_zone, now();` 与应用时间对比。
  手工客户端和诊断脚本同样要带，否则脚本里的 `now()` 是另一个时区，不报错，只是差一截。
- **REPEATABLE READ 下「捕获重复键异常后就地重查」是失效的。** 一致性视图在第一次读时固定，赢家后提交的行不在本事务快照里，于是「插入报重复、重查查不到」。
  做法：重查改当前读（`FOR UPDATE`），或抛异常回滚、换新事务重试。
- **表、列、索引的清单从 `information_schema` 取**，不靠搜 DDL 文件——建表语句常分散在基线和历史迁移里，按文件搜天然漏表。索引名、列定义也别凭记忆写。
- **条件更新当并发闸**：`UPDATE ... WHERE id = ? AND status = <旧值>`，看影响行数，0 行就放弃后续全部动作。
- **唯一索引是兜底**。手输的业务键在服务层先查重、给人话提示，别让 SQL 异常直接抛给用户。
- **各环境数值不同的自增 ID 不做引用键**，用业务编码。业务编码创建后不可改。
- **新建表的时间列写全默认值与 `ON UPDATE`**，否则时间不会自动产生或刷新。
- **数据库与缓存各存一份的状态（库存等）要一起重置。**
- **升级脚本可重复执行**：建表、加列都带存在性守卫。
- **表改名不停机：同名兼容视图。** 改名的同时建一个旧名字的视图，每一列都直接引用新表的列（列改名时 `新列 AS 旧列`），它就是可插入的：旧版代码的 INSERT、SELECT 原样穿过去，JDBC 的 `getGeneratedKeys()` 照常拿回自增 id（MySQL 8.4 实测）。用 `SQL SECURITY INVOKER`，不依赖建视图的账号；收口时再删视图。
  ⚠️ 对视图做分区维护等 DDL 会报错：旧版代码里如果还有按旧表名做 DDL 的定时任务，它和改名脚本要放在同一个维护窗口里。
- **写在 SQL 字面量里的枚举取值**（`WHERE audience_type = 'ALL'`）漏了一个，那类数据对所有人不可见、不报错。做法：一条用例读 mapper XML，断言枚举每个值都出现、SQL 里没有枚举外的值。
- **MySQL 8.4 默认 `caching_sha2_password`**：不走 SSL 的连接在一个刚起的实例上第一次登录，没有 `allowPublicKeyRetrieval=true` 会报「Public Key Retrieval is not allowed」。服务端缓存了认证之后就不再要求，所以「在老库上好好的」。本机工具连新容器时注意。

---

## 前端（Vue / TypeScript / Node）

### 与后端的契约

- **大整数 ID 一律当字符串**，不做算术、不 `parseInt`、不和数字字面量比较。同一字段的 JSON 类型可能随值的大小变化，业务量小时看不出来。
- **金额走定点数库**，不 `Number()` 后 `toFixed`。余额展示向下取整：宁可少显示一分，不能多一分。
- **不带时区的时间字符串不要 `new Date()`**，各浏览器解析不一致。倒计时用服务端下发的剩余秒数，不用「服务端时间减本地时间」。
- **401 不止一种**：未登录要清会话跳登录，密码输错要原样抛给调用方展示提示。一视同仁的结果是输错密码被弹回登录页还看不到原因。
- **错误提示里露出 traceId**，用户截图报障时能一次定位到服务端日志。
- **会被缓存的前端（PWA、长期不刷新的页面）意味着旧版前端会读到新版接口。** 0/1 改成 true/false 这类形状变化，`item.flag === 0` 在旧版上静默变成恒假。内部改了类型，接口出口仍转回原来的形状，真要改走先扩后收。
- **前端加解密库（`sm-crypto`、`crypto-js` 等）升级前，补一条与后端共用常量的黄金向量用例**：同一明文加密结果必须等于后端测试里那串、能解开它。这类库换个小版本就可能改输出格式，表现是全员登录不了。

### 状态与交互

- **只认最后一次请求。** 切换条件会连续触发请求，乱序回来的旧结果要丢弃（记序号比对）。
- **判空口径全项目一致**：`[]` 是 truthy，`!arr` 判不出空数组。同一份数据的所有判断点用同一种判法。
- **看到的值不等于模型里的值。** 程序化赋值不一定触发模型更新，事件里读到的可能是 DOM 字符串。用变更事件维护本地草稿，提交时只读草稿、不碰 DOM。
- **向导类表单用单一状态源**，收拢在一个响应式对象里。
- **用字符串 id 查注册表的地方大小写敏感且静默降级**（编辑器语言、编解码器）。

### 模板与样式

- **直写在 HTML 里的模板，驼峰属性会被浏览器小写。** prop 可以用短横线写法绕过，**插槽名没有这条退路**，表现是自定义内容整片空白且不报错。做法：模板放进 `<script type="text/x-template">`。单文件组件不受影响。
- Tailwind v4 的 important 是后缀：`text-purple-600!`。

### 构建与发布

- **缺失的构建产物必须回 404**，不能被兜底规则返回成首页；入口 HTML 不缓存，带哈希的产物长缓存；前端补一层「取不到分块就重载一次」的自愈，并带冷却窗口。
- **service worker 脚本的缓存头可能被 CDN 覆盖**，要在边缘侧配置才守得住。
- **dev server 不加全匹配代理**，否则页面与源码模块请求也被转发走，直接白屏且控制台没有错误。
- **锁文件入库，流水线用 `npm ci`**；依赖版本精确锁定。
- **peer 依赖冲突就退版本，不用 `--force` / `--legacy-peer-deps` 硬装。** 例：TypeScript 7 与 `typescript-eslint` 8.x（peer `<6.1.0`）—— 硬装之后 lint 的类型规则跑在它不认识的编译器上，不报错，结论也不可信。
- **Prettier 3.9 → 3.10 后，没改过的文件 `format:check` 变红**（solvela C 端实测：7 个文件 11 行，未查变更日志）。从 diff 看是两类叠加：含中文的行按字符数没超 `printWidth`、按中文占两格才超的被折开；旧版放过的超长写法（模板字符串、三元表达式、JSX 属性、箭头函数返回对象）也被折开。先看 diff 确认只是排版、没有逻辑变化，再 `--write`。别把「含中文」当成唯一原因 —— 11 行里只有 5 行含中文。
- **Node 25 起全局多了一个 `localStorage`**，没给 `--localstorage-file` 时值是 `undefined`。会不会出事取决于 vitest / jsdom 的版本：
  - 有的组合里 jsdom 环境见名字已被占就不再覆盖，测试里 `localStorage.xxx()` 报「读取 undefined 的属性」，看上去像用例或业务代码坏了。
  - vitest 5.0 + jsdom 29 + Node 26 实测（english-buddy，2026-11-20）：读写正常，只是每次跑都打印 `ExperimentalWarning: localStorage is not available…`。
  做法：不管哪种，vitest 的 `test.execArgv` 都加 `--no-experimental-webstorage`（Node 22 也认这个旧名，短名 `--no-webstorage` 只有 25+ 认），再留一个「写进 localStorage、重新读回来」的测试，换版本时真踩到会报出来。别凭告警断定读写坏了，也别凭没报错断定没事。
- **界面类改动用可量化的信号验证**（像素采样、class 种类数、模拟输入后读绑定值），不靠「没报错」。区分「没报错」和「真的对」。
- **浏览器自动化时每次操作前重新取元素**，不复用上一次的坐标。

---

## 部署与运维

- **数据服务不发布端口。** 调试用回环绑定或 SSH 隧道。
- **真实 IP 头只有在入口唯一时才可信。** 一旦给后面的服务加了对外端口，任何人都能伪造那个头。
- **没有鉴权的监控端点只绑回环**，不接公网入口；监控抓独立的管理端口，不走业务端口。
- **定时任务只在一个进程里跑。** 多一个进程跑调度，就是发放与结算重复执行。
- **密钥分清哪些上线后不能改**，并写在示例配置里每一把的旁边。
- **只观察不拦截的开关要写明切换判据**，否则它永远是摄像头。
