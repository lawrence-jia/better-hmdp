# hm-dianping 项目技术文档

## 1. 项目概述

`hm-dianping` 是一个基于 Spring Boot 的本地生活点评类后端项目，业务形态类似大众点评。项目围绕用户登录、店铺浏览、优惠券秒杀、探店博客、点赞、关注、关注 Feed、附近商铺、用户签到等场景展开。

项目核心不只是传统 CRUD，而是集中展示 Redis 在高并发业务中的典型实践：验证码与 token 登录态、缓存穿透、缓存击穿、分布式锁、全局唯一 ID、Lua 原子脚本、Redis Stream 异步下单、ZSet 点赞与 Feed 流、Set 共同关注、GEO 附近商铺、Bitmap 签到统计等。

## 2. 技术栈总览

| 分类 | 技术 | 版本/配置 | 作用 |
|---|---|---|---|
| 语言 | Java | 1.8 | 后端开发语言 |
| 框架 | Spring Boot | 2.3.12.RELEASE | 应用启动、自动配置、依赖整合 |
| Web | Spring MVC | spring-boot-starter-web | REST API、请求映射、JSON 响应 |
| 构建 | Maven | pom.xml | 依赖管理、编译、测试、打包 |
| ORM | MyBatis-Plus | 3.4.3 | Mapper、Service、分页、条件构造器 |
| 数据库 | MySQL | mysql-connector-java 5.1.47 | 业务数据持久化 |
| 缓存/中间件 | Redis | Spring Data Redis + Lettuce | 缓存、登录态、秒杀、Feed、签到等 |
| Redis 客户端 | Lettuce | 6.1.6.RELEASE | Redis 连接客户端 |
| 连接池 | Commons Pool2 | Spring Boot 管理 | Lettuce 连接池 |
| 分布式锁 | Redisson | 3.13.6 | 防止重复下单、跨 JVM 锁互斥 |
| 工具库 | Hutool | 5.7.17 | UUID、随机数、Bean 拷贝、JSON |
| 简化代码 | Lombok | 1.18.36 | Getter/Setter、日志等样板代码生成 |
| 脚本 | Lua | seckill.lua / unlock.lua | Redis 端原子操作 |

## 3. 项目结构

```text
better-hm-dianping
├── pom.xml
├── docs
│   ├── README.md
│   ├── hm-dianping-0.0.1-SNAPSHOT.jar
│   ├── hmdp-frontend.zip
│   └── hmdp.sql
└── src
    ├── main
    │   ├── java/com/hmdp
    │   │   ├── HmDianPingApplication.java
    │   │   ├── config
    │   │   ├── controller
    │   │   ├── dto
    │   │   ├── entity
    │   │   ├── mapper
    │   │   ├── service
    │   │   ├── service/impl
    │   │   └── utils
    │   └── resources
    │       ├── application.yaml
    │       ├── seckill.lua
    │       ├── unlock.lua
    │       ├── db/hmdp.sql
    │       └── mapper/VoucherMapper.xml
    └── test
        └── java/com/hmdp
```

## 4. 分层架构

项目采用典型 Spring Boot 后端分层：

```text
Controller 层：接收 HTTP 请求，返回统一 Result
    ↓
Service 接口层：定义业务能力
    ↓
ServiceImpl 实现层：实现核心业务逻辑，协调 MySQL 与 Redis
    ↓
Mapper 层：基于 MyBatis-Plus 访问数据库
    ↓
MySQL：保存业务主数据

Utils / Config：缓存、ID、拦截器、锁、异常处理等基础能力
Redis：缓存、状态、队列、计数、排行、地理位置等高性能能力
```

### 4.1 Controller 层

| 控制器 | 路径前缀 | 职责 |
|---|---|---|
| UserController | `/user` | 验证码、登录、当前用户、用户详情、签到 |
| ShopController | `/shop` | 店铺详情、店铺更新、分类分页、附近商铺 |
| ShopTypeController | `/shop-type` | 店铺类型查询 |
| VoucherController | `/voucher` | 优惠券新增、秒杀券新增、店铺优惠券查询 |
| VoucherOrderController | `/voucher-order` | 秒杀下单 |
| BlogController | `/blog` | 探店博客、热门博客、点赞、点赞列表、关注 Feed |
| FollowController | `/follow` | 关注、取关、是否关注、共同关注 |
| UploadController | `/upload` | 图片上传、图片删除 |
| BlogCommentsController | `/blog-comments` | 评论相关接口 |

### 4.2 Service 层

大多数接口继承 MyBatis-Plus 的 `IService<T>`，实现类继承 `ServiceImpl<Mapper, Entity>`，可直接使用 `save`、`getById`、`updateById`、`query()`、`update()`、`page()`、`listByIds()` 等通用能力。

| 接口 | 实现类 | 业务 |
|---|---|---|
| IUserService | UserServiceImpl | 验证码登录、用户创建、签到、连续签到统计 |
| IShopService | ShopServiceImpl | 店铺缓存、查询、更新、附近商铺 |
| IShopTypeService | ShopTypeServiceImpl | 店铺类型查询 |
| IVoucherService | VoucherServiceImpl | 优惠券、秒杀券、秒杀库存初始化 |
| IVoucherOrderService | VoucherOrderServiceImpl | 秒杀资格判断、异步下单、一人一单 |
| IBlogService | BlogServiceImpl | 探店博客、点赞、Feed 流 |
| IFollowService | FollowServiceImpl | 关注关系、共同关注 |
| IUserInfoService | UserInfoServiceImpl | 用户详情 |
| IBlogCommentsService | BlogCommentsServiceImpl | 博客评论 |

### 4.3 Mapper 与数据库层

启动类通过 `@MapperScan("com.hmdp.mapper")` 扫描 Mapper。复杂 SQL 位于 `src/main/resources/mapper/VoucherMapper.xml`，用于店铺优惠券与秒杀券的联表查询。

| 实体 | 表 | 说明 |
|---|---|---|
| User | tb_user | 用户基础信息 |
| UserInfo | tb_user_info | 用户详情 |
| Shop | tb_shop | 店铺信息 |
| ShopType | tb_shop_type | 店铺分类 |
| Voucher | tb_voucher | 优惠券基础表 |
| SeckillVoucher | tb_seckill_voucher | 秒杀券库存和时间 |
| VoucherOrder | tb_voucher_order | 优惠券订单 |
| Blog | tb_blog | 探店笔记 |
| BlogComments | tb_blog_comments | 笔记评论 |
| Follow | tb_follow | 关注关系 |

## 5. 配置说明

配置文件：`src/main/resources/application.yaml`。默认端口为 `8081`。MySQL、Redis 支持通过环境变量覆盖。Jackson 配置为忽略 null 字段。MyBatis-Plus 实体别名包为 `com.hmdp.entity`。

注意：`RedissonConfig` 当前硬编码 `redis://127.0.0.1:6379`，未读取 `application.yaml` 的 Redis 环境变量。如果 Redis 地址变化，需要同步调整。

## 6. 登录与鉴权原理

相关类：`UserServiceImpl`、`UserController`、`RefreshTokenInterceptor`、`LoginInterceptor`、`UserHolder`、`MvcConfig`。

### 6.1 验证码登录

1. `/user/code` 校验手机号格式。
2. 使用 Hutool `RandomUtil.randomNumbers(6)` 生成验证码。
3. 将验证码写入 Redis，key 为 `login:code:{phone}`，并设置 TTL。
4. `/user/login` 从 Redis 读取验证码并校验。
5. 根据手机号查询 `tb_user`，不存在则自动创建用户。
6. 生成随机 token。
7. 将用户转换为 `UserDTO`，只保留脱敏字段。
8. 将 `UserDTO` 写入 Redis Hash，key 为 `login:token:{token}`。
9. 设置 token TTL，返回 token 给前端。

该方案属于无状态登录，服务端不依赖 HTTP Session，而是通过 Redis 保存 token 对应的登录用户信息，适合多实例部署。

### 6.2 双拦截器机制

`RefreshTokenInterceptor` 拦截所有请求：读取 token、查询 Redis、恢复用户上下文、刷新 TTL、请求结束后清理 ThreadLocal。

`LoginInterceptor` 只拦截需要登录的接口。如果 `UserHolder.getUser()` 为空，返回 401；否则放行。`MvcConfig` 排除了店铺查询、优惠券查询、热门博客、发送验证码、登录等公开接口。

`UserHolder` 使用 ThreadLocal 保存当前请求用户，避免在 Controller 和 Service 间层层传参。请求结束必须清理，否则线程池复用可能造成用户上下文污染。

## 7. Redis 缓存设计

相关类：`CacheClient`、`ShopServiceImpl`、`RedisConstants`。

### 7.1 Cache Aside

店铺详情查询优先读 Redis，命中直接返回；未命中查询 MySQL 并写入 Redis。店铺更新时先更新 MySQL，再删除 Redis 缓存，后续查询自动回源并重建缓存。

### 7.2 缓存穿透

缓存穿透是指请求数据库中不存在的数据，导致每次都无法命中缓存并打到数据库。项目使用空值缓存：数据库查询为空时，将空字符串写入 Redis 并设置短 TTL，后续请求命中空值后直接返回。

### 7.3 缓存击穿

缓存击穿是热点 key 过期瞬间大量请求同时打到数据库。项目提供两种方案：

1. 互斥锁：只有拿到 Redis 锁的线程查询数据库并重建缓存，其他线程休眠重试。
2. 逻辑过期：缓存中保存数据和逻辑过期时间。过期后先返回旧数据，同时由拿到锁的线程异步重建缓存。

互斥锁保证强一致性更好，但请求可能等待；逻辑过期响应更快，但短时间可能返回旧数据。

## 8. 秒杀系统设计

相关文件：`VoucherOrderServiceImpl`、`VoucherServiceImpl`、`seckill.lua`、`RedisIdWorker`、`RedissonConfig`。

秒杀要解决高并发不超卖、一人一单、快速返回、削峰填谷、异步失败补偿等问题。

### 8.1 库存预热

新增秒杀券时将库存写入 Redis：

```text
seckill:stock:{voucherId} -> stock
```

秒杀请求先在 Redis 中完成资格判断和库存扣减，避免所有流量直接进入 MySQL。

### 8.2 全局唯一 ID

`RedisIdWorker` 生成订单 ID：

```text
订单ID = 时间戳部分 << 32 | Redis 自增序列
```

时间戳以 `2022-01-01 00:00:00` 为起点，自增序列按天分 key。这样生成的 ID 趋势递增、并发安全、适合分布式环境。

### 8.3 Lua 原子校验

`seckill.lua` 在 Redis 端一次性完成：

1. 判断库存是否大于 0。
2. 判断用户是否已经下单。
3. 扣减 Redis 库存。
4. 将用户加入已购 Set。
5. 向 `stream.orders` 写入订单消息。
6. 返回执行结果。

返回码：`0` 表示成功，`1` 表示库存不足，`2` 表示重复下单。Lua 脚本在 Redis 中原子执行，避免多条 Redis 命令之间被其他请求插入，解决并发超卖和重复下单的第一道防线。

### 8.4 Redis Stream 异步下单

接口线程执行 Lua 成功后立即返回订单 ID。后台单线程消费者从 `stream.orders` 读取订单消息，创建数据库订单并扣减 MySQL 库存。

消费者使用 Consumer Group 读取消息，正常处理后执行 ACK。若处理异常，进入 pending-list 处理逻辑，继续读取未确认消息并重试，提升可靠性。

### 8.5 Redisson 分布式锁

数据库落单前，项目使用 Redisson 锁：

```text
lock:order:{userId}
```

即使 Redis Lua 已经做了一人一单判断，数据库写入阶段仍再次加锁和查询订单，形成第二道保护，防止重复消费、消息重试或边界异常导致重复下单。

## 9. 博客、点赞与 Feed 流

相关类：`BlogServiceImpl`、`FollowServiceImpl`。

### 9.1 热门博客

热门博客按 `liked` 字段倒序分页查询。查询后补充作者昵称、头像，并判断当前用户是否点赞。

### 9.2 点赞功能

博客点赞使用 MySQL + Redis ZSet：

1. 未点赞时，MySQL `liked + 1`，并向 `blog:liked:{blogId}` 添加用户 ID，score 为当前时间戳。
2. 已点赞时，MySQL `liked - 1`，并从 ZSet 移除用户 ID。
3. 查询点赞 Top5 时，读取 ZSet 前 5 个用户，再按 Redis 顺序查询用户信息。

ZSet 既可以判断是否点赞，也可以按点赞时间排序。

### 9.3 Feed 推模式

用户发布博客后，系统查询该用户所有粉丝，将博客 ID 推送到每个粉丝的收件箱：

```text
feed:{userId} -> ZSet(blogId, timestamp)
```

粉丝查看关注动态时，使用 `reverseRangeByScoreWithScores` 按时间倒序滚动分页。`ScrollResult` 返回列表、最小时间戳和 offset，用于处理相同时间戳下的分页偏移。

推模式适合关注关系较少或中等规模的场景，读性能好，用户打开 Feed 时无需临时聚合所有关注者的内容。

## 10. 关注与共同关注

关注关系持久化在 MySQL 的 `tb_follow` 表中，同时写入 Redis Set：

```text
follows:{userId} -> Set(followUserId)
```

关注时写 MySQL 并 `SADD` Redis；取关时删 MySQL 并 `SREM` Redis。共同关注通过 Redis `SINTER` 求两个用户关注集合的交集，再批量查询用户信息。

这种设计将集合交集计算从数据库转移到 Redis，适合社交关系中的共同关注、共同好友等场景。

## 11. 附近商铺 GEO 查询

相关类：`ShopServiceImpl`。

店铺地理位置使用 Redis GEO 保存，key 通常按店铺类型拆分：

```text
shop:geo:{typeId}
```

查询附近商铺时：

1. 根据用户经纬度和店铺类型构造 GEO 查询。
2. 使用半径范围搜索附近店铺。
3. Redis 返回店铺 ID 和距离。
4. 根据分页参数截取结果。
5. 批量查询 MySQL 中的店铺详情。
6. 使用 `ORDER BY FIELD(id, ...)` 保持 Redis 距离排序。
7. 将距离写入返回对象。

Redis GEO 底层基于 Sorted Set 和 GeoHash，可高效完成经纬度附近搜索。

## 12. 用户签到 Bitmap

相关类：`UserServiceImpl`。

签到 key 按用户和月份拆分：

```text
sign:{userId}:yyyyMM
```

每天签到时，使用 `SETBIT` 将当月第几天对应的 bit 设置为 1。统计连续签到时，使用 `BITFIELD` 取出从本月 1 号到今天的位图，然后从低位开始连续判断 1 的个数，直到遇到 0。

Bitmap 的优势是空间占用极小。一个用户一个月签到最多只需要几十个 bit，非常适合签到、活跃状态、布尔标记类场景。

## 13. Redis Key 设计汇总

| Key 模式 | 数据结构 | 用途 |
|---|---|---|
| `login:code:{phone}` | String | 登录验证码 |
| `login:token:{token}` | Hash | 登录用户信息 |
| `cache:shop:{id}` | String(JSON) | 店铺详情缓存 |
| `lock:shop:{id}` | String | 店铺缓存重建互斥锁 |
| `seckill:stock:{voucherId}` | String | 秒杀库存 |
| `seckill:order:{voucherId}` | Set | 秒杀券已购用户集合 |
| `stream.orders` | Stream | 秒杀订单消息队列 |
| `lock:order:{userId}` | Redisson Lock | 用户下单分布式锁 |
| `blog:liked:{blogId}` | ZSet | 博客点赞用户及时间排序 |
| `feed:{userId}` | ZSet | 用户关注 Feed 收件箱 |
| `follows:{userId}` | Set | 用户关注集合 |
| `shop:geo:{typeId}` | GEO | 按类型保存店铺地理位置 |
| `sign:{userId}:yyyyMM` | Bitmap | 用户每月签到记录 |
| `icr:{prefix}:yyyy:MM:dd` | String Counter | 全局 ID 自增序列 |

## 14. 统一响应与异常处理

项目使用 `Result` 作为统一响应结构，包含成功标记、错误信息、数据和总数等字段。Controller 层统一返回 `Result.ok(...)` 或 `Result.fail(...)`。

`WebExceptionAdvice` 使用 `@RestControllerAdvice` 捕获运行时异常，记录错误日志，并返回统一失败响应，避免异常堆栈直接暴露给前端。

## 15. 运行与验证

### 15.1 环境依赖

1. JDK 8。
2. Maven。
3. MySQL。
4. Redis。

### 15.2 数据库初始化

SQL 文件位于：

```text
src/main/resources/db/hmdp.sql
docs/hmdp.sql
```

导入 SQL 后，确保 `application.yaml` 中的数据库连接指向正确的库。

### 15.3 启动项目

常用命令：

```bash
mvn spring-boot:run
```

或先打包：

```bash
mvn package
java -jar target/hm-dianping-0.0.1-SNAPSHOT.jar
```

### 15.4 测试

项目包含基础测试类：

```text
src/test/java/com/hmdp/HmDianPingApplicationTests.java
src/test/java/com/hmdp/NormalTest.java
src/test/java/com/hmdp/RedissonTest.java
```

可使用：

```bash
mvn test
```

需要注意：测试和启动依赖本地 MySQL、Redis 连接，若环境未准备好，测试可能因为连接失败而报错。

## 16. 项目特点总结

1. 使用 Spring Boot + MyBatis-Plus 快速构建后端业务。
2. 使用 Redis 缓存提升热点数据读取性能。
3. 使用空值缓存解决缓存穿透。
4. 使用互斥锁和逻辑过期解决缓存击穿。
5. 使用 Redis + Lua 在秒杀入口完成原子资格校验。
6. 使用 Redis Stream 实现异步下单和削峰填谷。
7. 使用 Redisson 分布式锁增强一人一单可靠性。
8. 使用 Redis ZSet 实现点赞排序和关注 Feed 流。
9. 使用 Redis Set 实现关注关系和共同关注。
10. 使用 Redis GEO 实现附近商铺查询。
11. 使用 Redis Bitmap 实现低成本签到统计。
12. 使用 ThreadLocal + 拦截器实现登录用户上下文管理。
13. 使用 DTO 对用户信息脱敏，避免直接暴露实体敏感字段。
14. 使用统一响应和全局异常处理提升接口一致性。
