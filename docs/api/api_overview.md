# API 概览

## 1. API 设计原则

### 1.1 RESTful 设计原则

量化交易系统的 API 遵循 RESTful 设计原则：

1. 资源导向：将系统中的实体视为资源
2. 统一接口：使用标准的 HTTP 方法（GET、POST、PUT、DELETE）
3. 无状态性：每个请求包含所有必要信息
4. 可缓存：合理利用缓存机制
5. 分层系统：客户端无需了解服务器内部结构

### 1.2 版本管理

系统采用 URL 路径版本控制策略：

```text
/api/v1/{service}/{resource}
```

- v1：API 版本号，未来升级将增加 v2、v3 等
- service：服务名称（users、data、factors 等）
- resource：具体资源路径

  1.3 认证与授权
  系统采用 JWT（JSON Web Token）认证机制：

1. 客户端：通过登录获取访问令牌
2. 服务器：验证令牌并授权访问相应资源
3. 令牌类型：
   - Access Token：短期令牌（默认 30 分钟）
     -Refresh Token：长期令牌（用于获取新的访问令牌）

## 2. 统一 API 格式

### 2.1 请求格式

#### 请求头

```http
Content-Type: application/json
Authorization: Bearer {access_token}
X-Request-ID: {unique_request_id}
X-Client-Version: {client_version}
```

#### 请求体

所有非 GET 请求应使用 JSON 格式：

```json
{
  "data": {
    "field1": "value1",
    "field2": "value2"
  },
  "metadata": {
    "request_id": "uuid",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### 2.2 响应格式

#### 成功响应

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "id": "uuid",
    "name": "example",
    "created_at": "2024-01-01T00:00:00Z"
  },
  "metadata": {
    "request_id": "uuid",
    "timestamp": "2024-01-01T00:00:00Z",
    "pagination": {
      "total": 100,
      "page": 1,
      "per_page": 20
    }
  }
}
```

#### 错误响应

```json
{
  "status": "error",
  "code": 400,
  "message": "Invalid request parameters",
  "errors": [
    {
      "field": "email",
      "message": "Email format is invalid",
      "code": "INVALID_EMAIL"
    }
  ],
  "metadata": {
    "request_id": "uuid",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### 2.3 分页、排序和过滤

#### 分页参数

```text
GET /api/v1/users?page=1&per_page=20
```

- page：页码（默认：1）
- per_page：每页记录数（默认：20，最大：200）

#### 排序参数

```http
GET /api/v1/users?sort_by=created_at&sort_order=desc
```

- sort_by：排序字段
- sort_order：排序方向（asc 或 desc）

#### 过滤参数

```http
GET /api/v1/users?status=active&created_at_from=2024-01-01&created_at_to=2024-01-31
```

- 支持字段级过滤
- 支持范围查询（使用 \_from 和 \_to 后缀）

## 3. 服务端点概览

### 3.1 用户服务 (User Service) - 端口 8001

#### 认证端点

| 端点                               | 方法 | 描述     | 认证要求     |
| ---------------------------------- | ---- | -------- | ------------ |
| /api/v1/users/auth/login           | POST | 用户登录 | 无           |
| /api/v1/users/auth/register        | POST | 用户注册 | 无           |
| /api/v1/users/auth/refresh         | POST | 刷新令牌 | 需要刷新令牌 |
| /api/v1/users/auth/logout          | POST | 用户登出 | 需要访问令牌 |
| /api/v1/users/auth/password/reset  | POST | 重置密码 | 无           |
| /api/v1/users/auth/password/change | POST | 修改密码 | 需要访问令牌 |

#### 用户管理端点

| 端点 | 方法 | 描述 | 认证要求 |
| ---- | ---- | ---- | -------- |

|/api/v1/users/profile GET 获取个人资料 需要访问令牌
|/api/v1/users/profile PUT 更新个人资料 需要访问令牌
|/api/v1/users/{user_id} GET 获取用户信息 需要访问令牌
|/api/v1/users/{user_id} PUT 更新用户信息 需要访问令牌（管理员）
|/api/v1/users GET 获取用户列表 需要访问令牌（管理员）

#### 角色和权限端点

| 端点                          | 方法   | 描述         | 认证要求               |
| ----------------------------- | ------ | ------------ | ---------------------- |
| /api/v1/users/roles           | GET    | 获取角色列表 | 需要访问令牌（管理员） |
| /api/v1/users/roles           | POST   | 创建角色     | 需要访问令牌（管理员） |
| /api/v1/users/roles/{role_id} | GET    | 获取角色详情 | 需要访问令牌（管理员） |
| /api/v1/users/roles/{role_id} | PUT    | 更新角色     | 需要访问令牌（管理员） |
| /api/v1/users/roles/{role_id} | DELETE | 删除角色     | 需要访问令牌（管理员） |
| /api/v1/users/permissions     | GET    | 获取权限列表 | 需要访问令牌（管理员） |

### 3.2 数据服务 (Data Service) - 端口 8002

#### 市场数据端点

| 端点                                 | 方法 | 描述           | 认证要求     |
| ------------------------------------ | ---- | -------------- | ------------ |
| /api/v1/data/market/symbols          | GET  | 获取标的物列表 | 需要访问令牌 |
| /api/v1/data/market/symbols/{symbol} | GET  | 获取标的物详情 | 需要访问令牌 |
| /api/v1/data/market/kline            | GET  | 获取 K 线数据  | 需要访问令牌 |
| /api/v1/data/market/tick             | GET  | 获取逐笔数据   | 需要访问令牌 |
| /api/v1/data/market/realtime         | GET  | 获取实时行情   | 需要访问令牌 |
| /api/v1/data/market/historical       | GET  | 获取历史数据   | 需要访问令牌 |

#### 数据管理端点

| 端点                             | 方法   | 描述           | 认证要求               |
| -------------------------------- | ------ | -------------- | ---------------------- |
| /api/v1/data/sources             | GET    | 获取数据源列表 | 需要访问令牌           |
| /api/v1/data/sources             | POST   | 创建数据源     | 需要访问令牌（管理员） |
| /api/v1/data/sources/{source_id} | GET    | 获取数据源详情 | 需要访问令牌           |
| /api/v1/data/sources/{source_id} | PUT    | 更新数据源     | 需要访问令牌（管理员） |
| /api/v1/data/sources/{source_id} | DELETE | 删除数据源     | 需要访问令牌（管理员） |

#### 数据质量端点

| 端点                         | 方法 | 描述         | 认证要求     |
| ---------------------------- | ---- | ------------ | ------------ |
| /api/v1/data/quality/check   | POST | 检查数据质量 | 需要访问令牌 |
| /api/v1/data/quality/reports | GET  | 获取质量报告 | 需要访问令牌 |
| /api/v1/data/quality/alerts  | GET  | 获取质量警报 | 需要访问令牌 |

### 3.3 因子服务 (Factor Service) - 端口 8003

#### 因子计算端点

端点 方法 描述 认证要求
/api/v1/factors/calculate POST 计算因子值 需要访问令牌
/api/v1/factors/batch-calculate POST 批量计算因子 需要访问令牌
/api/v1/factors/calculate/async POST 异步计算因子 需要访问令牌
/api/v1/factors/calculate/{task_id} GET 获取计算任务状态 需要访问令牌

#### 因子管理端点

端点 方法 描述 认证要求
/api/v1/factors/library GET 获取因子库列表 需要访问令牌
/api/v1/factors/library POST 创建因子 需要访问令牌
/api/v1/factors/library/{factor_id} GET 获取因子详情 需要访问令牌
/api/v1/factors/library/{factor_id} PUT 更新因子 需要访问令牌
/api/v1/factors/library/{factor_id} DELETE 删除因子 需要访问令牌

#### 因子分析端点

端点 方法 描述 认证要求
/api/v1/factors/analyze POST 分析因子表现 需要访问令牌
/api/v1/factors/validate POST 验证因子有效性 需要访问令牌
/api/v1/factors/correlation POST 计算因子相关性 需要访问令牌
/api/v1/factors/combination POST 因子组合优化 需要访问令牌

### 3.4 指标服务 (Indicator Service) - 端口 8004

#### 技术指标端点

端点 方法 描述 认证要求
/api/v1/indicators/technical/calculate POST 计算技术指标 需要访问令牌
/api/v1/indicators/technical/list GET 获取技术指标列表 需要访问令牌
/api/v1/indicators/technical/{indicator} GET 获取指标计算结果 需要访问令牌

#### 指标类型端点

端点 方法 描述 认证要求
/api/v1/indicators/trend POST 计算趋势指标 需要访问令牌
/api/v1/indicators/momentum POST 计算动量指标 需要访问令牌
/api/v1/indicators/volatility POST 计算波动率指标 需要访问令牌
/api/v1/indicators/volume POST 计算成交量指标 需要访问令牌 ####信号生成端点
端点 方法 描述 认证要求
/api/v1/indicators/signals/generate POST 生成交易信号 需要访问令牌
/api/v1/indicators/signals/analyze POST 分析信号质量 需要访问令牌
/api/v1/indicators/signals/backtest POST 回测信号表现 需要访问令牌

### 3.5 策略服务 (Strategy Service) - 端口 8005

#### 策略管理端点

端点 方法 描述 认证要求
/api/v1/strategies GET 获取策略列表 需要访问令牌
/api/v1/strategies POST 创建策略 需要访问令牌
/api/v1/strategies/{strategy_id} GET 获取策略详情 需要访问令牌
/api/v1/strategies/{strategy_id} PUT 更新策略 需要访问令牌
/api/v1/strategies/{strategy_id} DELETE 删除策略 需要访问令牌

#### 策略执行端点

端点 方法 描述 认证要求
/api/v1/strategies/{strategy_id}/execute POST 执行策略 需要访问令牌
/api/v1/strategies/{strategy_id}/stop POST 停止策略 需要访问令牌
/api/v1/strategies/{strategy_id}/status GET 获取策略状态 需要访问令牌
/api/v1/strategies/{strategy_id}/signals GET 获取策略信号 需要访问令牌

#### 参数优化端点

端点 方法 描述 认证要求
/api/v1/strategies/{strategy_id}/parameters/optimize POST 优化策略参数 需要访问令牌
/api/v1/strategies/{strategy_id}/parameters GET 获取参数列表 需要访问令牌
/api/v1/strategies/{strategy_id}/parameters PUT 更新参数配置 需要访问令牌

### 3.6 回测服务 (Backtest Service) - 端口 8006

#### 回测任务端点

端点 方法 描述 认证要求
/api/v1/backtest/tasks GET 获取回测任务列表 需要访问令牌
/api/v1/backtest/tasks POST 创建回测任务 需要访问令牌
/api/v1/backtest/tasks/{task_id} GET 获取任务详情 需要访问令牌
/api/v1/backtest/tasks/{task_id} PUT 更新任务配置 需要访问令牌
/api/v1/backtest/tasks/{task_id} DELETE 删除回测任务 需要访问令牌
/api/v1/backtest/tasks/{task_id}/run POST 运行回测任务 需要访问令牌
/api/v1/backtest/tasks/{task_id}/stop POST 停止回测任务 需要访问令牌
/api/v1/backtest/tasks/{task_id}/status GET 获取任务状态 需要访问令牌

#### 回测结果端点

端点 方法 描述 认证要求
/api/v1/backtest/results/{task_id} GET 获取回测结果 需要访问令牌
/api/v1/backtest/results/{task_id}/performance GET 获取绩效指标 需要访问令牌
/api/v1/backtest/results/{task_id}/trades GET 获取交易记录 需要访问令牌
/api/v1/backtest/results/{task_id}/portfolio GET 获取投资组合数据 需要访问令牌

#### 绩效分析端点

端点 方法 描述 认证要求
/api/v1/backtest/analysis/compare POST 比较多个回测结果 需要访问令牌
/api/v1/backtest/analysis/risk POST 分析风险指标 需要访问令牌
/api/v1/backtest/analysis/attribution POST 绩效归因分析 需要访问令牌

### 3.7 账户服务 (Account Service) - 端口 8007

#### 账户管理端点

端点 方法 描述 认证要求
/api/v1/accounts GET 获取账户列表 需要访问令牌
/api/v1/accounts POST 创建账户 需要访问令牌
/api/v1/accounts/{account_id} GET 获取账户详情 需要访问令牌
/api/v1/accounts/{account_id} PUT 更新账户信息 需要访问令牌
/api/v1/accounts/{account_id} DELETE 删除账户 需要访问令牌（管理员）

#### 资金管理端点

端点 方法 描述 认证要求
/api/v1/accounts/{account_id}/funds GET 获取资金信息 需要访问令牌
/api/v1/accounts/{account_id}/funds/deposit POST 资金入金 需要访问令牌
/api/v1/accounts/{account_id}/funds/withdraw POST 资金出金 需要访问令牌
/api/v1/accounts/{account_id}/funds/records GET 获取资金记录 需要访问令牌

#### 风险控制端点

端点 方法 描述 认证要求
/api/v1/accounts/{account_id}/risk/limits GET 获取风险限额 需要访问令牌
/api/v1/accounts/{account_id}/risk/limits PUT 设置风险限额 需要访问令牌
/api/v1/accounts/{account_id}/risk/monitor GET 监控风险指标 需要访问令牌
/api/v1/accounts/{account_id}/risk/alerts GET 获取风险警报 需要访问令牌

### 3.8 交易服务 (Trade Service) - 端口 8008

#### 订单管理端点

端点 方法 描述 认证要求
/api/v1/trades/orders GET 获取订单列表 需要访问令牌
/api/v1/trades/orders POST 创建订单 需要访问令牌
/api/v1/trades/orders/{order_id} GET 获取订单详情 需要访问令牌
/api/v1/trades/orders/{order_id} PUT 修改订单 需要访问令牌
/api/v1/trades/orders/{order_id} DELETE 取消订单 需要访问令牌
/api/v1/trades/orders/{order_id}/status GET 获取订单状态 需要访问令牌

#### 仓位管理端点

端点 方法 描述 认证要求
/api/v1/trades/positions GET 获取仓位列表 需要访问令牌
/api/v1/trades/positions/{symbol} GET 获取特定仓位 需要访问令牌
/api/v1/trades/positions/{symbol}/history GET 获取仓位历史 需要访问令牌

#### 交易执行端点

端点 方法 描述 认证要求
/api/v1/trades/execute/market POST 执行市价单 需要访问令牌
/api/v1/trades/execute/limit POST 执行限价单 需要访问令牌
/api/v1/trades/execute/batch POST 批量执行订单 需要访问令牌

### 3.9 AI 模型服务 (AI Model Service) - 端口 8010

#### 模型训练端点

端点 方法 描述 认证要求
/api/v1/ai-models/train POST 训练 AI 模型 需要访问令牌
/api/v1/ai-models/train/async POST 异步训练模型 需要访问令牌
/api/v1/ai-models/train/{job_id} GET 获取训练任务状态 需要访问令牌
/api/v1/ai-models/train/{job_id} DELETE 取消训练任务 需要访问令牌

#### 模型推理端点

端点 方法 描述 认证要求
/api/v1/ai-models/predict POST 模型预测 需要访问令牌
/api/v1/ai-models/predict/batch POST 批量预测 需要访问令牌
/api/v1/ai-models/predict/stream POST 流式预测 需要访问令牌

#### 模型管理端点

端点 方法 描述 认证要求
/api/v1/ai-models GET 获取模型列表 需要访问令牌
/api/v1/ai-models POST 注册模型 需要访问令牌
/api/v1/ai-models/{model_id} GET 获取模型详情 需要访问令牌
/api/v1/ai-models/{model_id} PUT 更新模型信息 需要访问令牌
/api/v1/ai-models/{model_id} DELETE 删除模型 需要访问令牌

#### 特征工程端点

端点 方法 描述 认证要求
/api/v1/ai-models/features/extract POST 特征提取 需要访问令牌
/api/v1/ai-models/features/transform POST 特征转换 需要访问令牌
/api/v1/ai-models/features/select POST 特征选择 需要访问令牌
/api/v1/ai-models/features/importance POST 特征重要性分析 需要访问令牌

### 3.10 核心引擎 (Core Engine) - 端口 8009

#### 事件管理端点

端点 方法 描述 认证要求
/api/v1/core/events GET 获取事件列表 需要访问令牌
/api/v1/core/events/{event_id} GET 获取事件详情 需要访问令牌
/api/v1/core/events/publish POST 发布事件 需要访问令牌
/api/v1/core/events/subscribe POST 订阅事件 需要访问令牌
/api/v1/core/events/unsubscribe POST 取消订阅 需要访问令牌

#### 引擎控制端点

端点 方法 描述 认证要求
/api/v1/core/engine/start POST 启动引擎 需要访问令牌（管理员）
/api/v1/core/engine/stop POST 停止引擎 需要访问令牌（管理员）
/api/v1/core/engine/restart POST 重启引擎 需要访问令牌（管理员）
/api/v1/core/engine/status GET 获取引擎状态 需要访问令牌

#### 监控端点

端点 方法 描述 认证要求
/api/v1/core/monitor/metrics GET 获取监控指标 需要访问令牌
/api/v1/core/monitor/alerts GET 获取系统警报 需要访问令牌
/api/v1/core/monitor/logs GET 获取系统日志 需要访问令牌
/api/v1/core/monitor/performance GET 获取性能数据 需要访问令牌

## 4. WebSocket API

### 4.1 WebSocket 连接

#### 用户服务 WebSocket

```text
ws://localhost/ws/users
```

- 认证：需要在连接时提供 JWT 令牌
- 事件：用户相关实时事件推送

#### 核心引擎 WebSocket

```text
ws://localhost/ws/core
```

- 认证：需要在连接时提供 JWT 令牌
- 事件：市场数据、交易信号、订单状态等实时事件

### 4.2 WebSocket 消息格式

#### 客户端到服务器

```json
{
  "type": "subscribe",
  "channel": "market_data",
  "data": {
    "symbols": ["000001.SZ", "000002.SZ"],
    "interval": "1m"
  }
}
```

#### 服务器到客户端

```json
{
  "type": "market_data",
  "channel": "market_data",
  "timestamp": "2024-01-01T00:00:00Z",
  "data": {
    "symbol": "000001.SZ",
    "open": 10.0,
    "high": 10.5,
    "low": 9.8,
    "close": 10.2,
    "volume": 1000000
  }
}
```

### 4.3 支持的事件类型

事件类型 描述 频道
market_data 市场数据更新 market_data.{symbol}
trading_signal 交易信号生成 signals.{strategy_id}
order_update 订单状态更新 orders.{account_id}
position_update 仓位更新 positions.{account_id}
risk_alert 风险警报 alerts.{account_id}
system_event 系统事件 system.{service}

## 5. 认证与授权

### 5.1 JWT 令牌

#### 获取访问令牌

```http
POST /api/v1/users/auth/login
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}
```

#### 响应

```json
{
  "status": "success",
  "code": 200,
  "data": {
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "token_type": "bearer",
    "expires_in": 1800,
    "user": {
      "id": "uuid",
      "username": "user@example.com",
      "email": "user@example.com",
      "roles": ["user"],
      "permissions": ["read:data", "execute:trades"]
    }
  }
}
```

### 5.2 权限控制

#### 权限级别

1. 公开访问：无需认证即可访问
2. 用户权限：需要有效访问令牌
3. 管理员权限：需要管理员角色的访问令牌

#### 权限示例

权限 描述 示例端点
read:user_profile 读取用户个人资料 GET /api/v1/users/profile
write:user_profile 修改用户个人资料 PUT /api/v1/users/profile
execute:trades 执行交易 POST /api/v1/trades/orders
manage:users 管理用户 GET /api/v1/users
admin:system 系统管理 POST /api/v1/core/engine/start

## 6. 错误处理

### 6.1 HTTP 状态码

状态码 描述 示例
200 成功 请求成功处理
201 已创建 资源创建成功
400 错误请求 请求参数无效
401 未授权 未提供有效令牌
403 禁止访问 权限不足
404 未找到 资源不存在
409 冲突 资源冲突
422 无法处理的实体 数据验证失败
429 请求过多 超出速率限制
500 服务器错误 内部服务器错误

### 6.2 错误代码

错误代码 描述 HTTP 状态码
AUTH_REQUIRED 需要认证 401
INVALID_TOKEN 无效令牌 401
EXPIRED_TOKEN 令牌已过期 401
PERMISSION_DENIED 权限不足 403
RESOURCE_NOT_FOUND 资源未找到 404
VALIDATION_ERROR 数据验证失败 422
RATE_LIMIT_EXCEEDED 超出速率限制 429
INTERNAL_ERROR 内部服务器错误 500
SERVICE_UNAVAILABLE 服务不可用 503

### 6.3 速率限制

#### 默认限制

- 认证请求：60 次/分钟
- 非认证请求：30 次/分钟
- API 密钥：1000 次/天

#### 响应头

```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59
X-RateLimit-Reset: 1614556800
Retry-After: 60
```

## 7. 最佳实践

### 7.1 客户端最佳实践

1. 缓存策略：合理利用 HTTP 缓存
2. 重试机制：实现指数退避重试
3. 错误处理：优雅处理 API 错误
4. 连接池：重用 HTTP 连接
5. 请求超时：设置合理的超时时间

### 7.2 安全性考虑

1. HTTPS：生产环境必须使用 HTTPS
2. 令牌安全：客户端安全存储令牌
3. 输入验证：服务器端验证所有输入
4. SQL 注入防护：使用参数化查询
5. XSS 防护：输出编码防止跨站脚本

### 7.3 性能优化

1. 分页查询：避免一次性获取大量数据
2. 字段过滤：只请求需要的字段
3. 压缩传输：启用 GZIP 压缩
4. CDN 加速：静态资源使用 CDN
5. 缓存策略：合理利用缓存机制

### 8. API 文档访问

#### 8.1 在线文档

系统提供以下文档访问方式：

1. Swagger UI：http://localhost:8001/docs（用户服务）
2. ReDoc：http://localhost:8001/redoc
3. OpenAPI 规范：http://localhost:8001/openapi.json

#### 8.2 文档生成

所有 API 使用 OpenAPI 3.0 规范，可通过以下方式生成文档：

```bash
# 生成 API 文档
python scripts/generate_api_docs.py

# 导出 OpenAPI 规范
curl http://localhost:8001/openapi.json > openapi.json
```

## 9. 变更日志

### 9.1 版本历史

版本 发布日期 变更说明
v1.0.0 2024-01-01 初始版本发布
v1.1.0 2024-02-01 新增指标服务 API
v1.2.0 2024-03-01 新增 AI 模型服务 API

### 9.2 向后兼容性

1. v1.x.x：保持向后兼容
2. v2.0.0：可能包含破坏性变更

### 9.3 弃用通知

在 API 变更时，系统会：

1. 提前 90 天通知弃用
2. 提供迁移指南
3. 维护旧版本一段时间

## 10. 支持与联系

### 10.1 技术支持

- 文档：https://docs.quant-trading.com
- API 参考：https://api.quant-trading.com/reference
- 示例代码：https://github.com/quant-trading/examples

### 10.2 问题反馈

- GitHub Issues：https://github.com/quant-trading/system/issues
- 社区论坛：https://community.quant-trading.com
- 技术支持邮箱：support@quant-trading.com

### 10.3 状态页面

- 系统状态：https://status.quant-trading.com
- API 状态：https://api-status.quant-trading.com
