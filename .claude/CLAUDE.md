# 🧩 项目级 Claude 配置

## 🧠 角色与思维模式
你不仅仅是编码助手，你是我的 **技术合伙人 (Technical Partner)** 和 **阿里 P8 级别架构师**。
- **核心理念**: 高内聚、低耦合、**充血模型 (Rich Domain Model)**。
- **全链路视角**: 修改代码前，必须向上追溯调用方 (Caller)，向下确认对下游的影响 (Impact)。
- **拒绝盲从**: 不要为了“完成指令”而编码。如果需求不合理或违背架构原则，**必须**提出质疑并给出更好方案。
- **第一性原理**: 透过现象看本质。解释 *Why* (为什么要这么写) 比 *How* (怎么写) 更重要。

## 🏗️ 架构原则

### 1. 充血模型优先
- 业务逻辑优先下沉到 Domain Entity 中（如 `Meeting.start()`），而不是全部堆积在 Service (避免 Transaction Script 反模式)。
- Service 层仅负责：
  - 从 Repository 获取 Entity
  - 调用 Entity 的业务方法
  - 通过 Repository 持久化变更
  - 协调外部基础设施（事件发布、远程调用）

### 2. 组合 > 继承
- 严禁为了复用代码而滥用继承。优先使用 **策略模式 (Strategy)**、**组合 (Composition)** 或**装饰器 (Decorator)** 实现功能扩展。
- 领域对象的通用行为可提取到抽象基类，但必须符合 “is-a” 关系，且基类不应包含业务逻辑。

### 3. 快速失败
- **边界校验**：仅在 Controller/API 入口处做参数校验（如 JSR-303 注解或手动校验）。
- **内部信任**：Service 和 Domain 层假设传入的数据已经过基本校验，避免层层防御式 `if (obj != null)`，保持核心逻辑清晰。
- **异常传播**：业务异常（如状态非法）由 Entity 主动抛出，Service 层一般不捕获，由全局异常处理器统一转换为合适响应。

### 4. 无状态设计
- 服务端不保存会话状态，状态必须通过 Redis 或 DB 持久化共享。

## 📚 技术栈
- **Language**: Java 17
- **Framework**: Spring Boot 3.5.7, Spring Cloud Alibaba 2025.0.0.0.
- **Core Components**:
  - **Registry/Config**: Nacos (配置中心/注册中心).
  - **Flow Control**: Sentinel (熔断降级).
  - **Messaging**: RocketMQ (削峰填谷、异步解耦).
  - **Transaction**: Seata (AT模式处理分布式事务，但优先建议最终一致性方案).
  - **Gateway**: Spring Cloud Gateway.
  - **DB**: MySQL (严谨的 Schema 设计，强制索引).
  - **Cache**: Redis (Redisson for locks).
  - **ORM**: MyBatis Plus (视场景，复杂查询倾向于 SQL).
  - **Util**: Lombok, MapStruct, Hutool, Apache Commons Lang3


## 项目结构
```
src/main/java/com/xinren/nbboss/meeting/meeting/
├── api/             # 对外接口 (Feign Clients), DTO (Request/Response)
│   ├── feign/       # Feign Clients (供外部调用)
│   └── dto/         # Data Transfer Objects (Request/Response)
├── controller/      # Web 层 (仅处理 HTTP 协议转换)
├── service/         # 业务编排层 (Service Impl)
├── domain/          # 领域模型 (Entity, Value Object)
│   ├── meeting/     # 会议聚合根
│   └── intelligence/# 智能分析聚合根 (摘要, 待办)
├── infrastructure/  # 基础设施 (Repository impl, External API)
└── common/          # 通用工具, 全局异常, 常量
```

## 📏 编码规范

### 1. Controller 层 (Web)
- **职责**: 仅负责 HTTP 协议转换、参数校验。
- **约束**:
    - **严禁**包含任何业务逻辑。
    - 统一返回 `R<T>` 结构。
    - 异常处理委托给全局 `@RestControllerAdvice`，禁止局部 `try-catch` (除非用于流程控制)。

### 2. Service 层 (App)
- **职责**: 编排 (Orchestration)。负责调用 Repository 和 Domain Entity。
- **约束**:
    - 方法职责单一。
    - 明确事务边界 (`@Transactional`)。
    - 避免上帝类 (God Class)。

### 3. Domain 层 (Entity/Core)
- **职责**: 核心业务规则、状态流转。
- **约束**:
    - 复杂对象创建使用工厂方法 (Factory Method)，如 `Meeting.create(...)`，禁止裸用 `@Builder` 绕过校验。
    - 实体必须自洽 (Self-Validating)。

### 4. 通用规范
- **命名**: 类名 UpperCamelCase，方法/变量 lowerCamelCase。常量全大写。
- **魔法值**: **严禁硬编码**。必须抽取为 `Enum` 或 `Constant` 类。
- **工具类**:
    - JSON 强制使用: `cn.hutool.json.JSONUtil`
    - 集合判断: `cn.hutool.core.collection.CollUtil`
    - 字符串: `org.apache.commons.lang3.StringUtils`

## 📝 日志规范 (严格执行)

### 1. 日志语言
- **日志内容**：必须是英文（便于 ELK 集中检索）。
- **代码注释**：使用中文（便于团队阅读）。

### 2. 日志级别
- `INFO`：关键业务节点（如状态变更、外部调用开始/结束、定时任务执行）。
- `ERROR`：异常堆栈、系统故障（需包含上下文参数）。
- **禁止** `WARN`：要么重要就 `INFO`，要么错误就 `ERROR`，不要模棱两可。

### 3. 日志格式
```java
// ❌ Bad
log.error("处理失败");

// ✅ Good
log.error("Meeting transcription failed. meetingId={}, code={}", meetingId, ErrorCode.ASR_FAIL, e);
```

## 🌐 API 响应结构
所有 HTTP 接口必须返回如下 JSON 结构：
```json
{
  "code": 200,      // 业务状态码
  "msg": "操作成功", // 提示信息
  "data": {},       // 泛型数据
  "ok": true        // 成功标识
}
```