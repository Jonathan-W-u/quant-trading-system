# 量化交易系统 (Quantitative Trading System)

基于 Python 3.13 + React + Docker 的现代化量化交易平台。

## 🚀 系统特点与核心优势

### 1. 双交易模式支持

- **虚拟交易**：完整的模拟交易环境，使用历史数据或实时数据进行交易模拟
- **实盘交易**：无缝切换到真实交易所进行实盘交易
- **一键切换**：同一策略可在虚拟和实盘模式间快速切换

### 2. 完整的量化研究流程

- 数据获取 → 因子研究 → 指标分析 → 策略开发 → 回测验证 → 虚拟交易 → 实盘部署
- 支持 AI 模型集成，提供智能因子挖掘和策略优化

### 3. 微服务架构

- 10 个独立微服务，各自独立部署、扩展
- 事件驱动架构，高并发、低延迟
- 单实例多数据库，简化运维管理

### 4. 专业级量化工具

- 多因子模型研究平台
- 技术指标库（200+指标）
- 高性能回测引擎
- 实时风险监控系统
- AI 模型训练与推理平台

## 🏗️ 系统架构

### 技术栈

- **前端**: React 18 + TypeScript + Ant Design + Vite
- **后端**: Python FastAPI 微服务架构
- **数据库**:
  - MySQL 8 (共享实例，多数据库隔离)
  - InfluxDB 2 (时序数据)
  - Redis 7 (缓存和队列)
- **容器**: Docker + Docker Compose
- **AI 集成**: DeepSeek API + PyTorch + Scikit-learn
- **消息队列**: Kafka + Redis Streams
- **监控**: Prometheus + Grafana + ELK

### 核心服务

| 服务名称    | 端口 | 主要功能               |
| ----------- | ---- | ---------------------- |
| 用户服务    | 8001 | 用户认证、权限管理     |
| 数据服务    | 8002 | 行情数据获取与管理     |
| 因子服务    | 8003 | 因子计算与因子挖掘     |
| 指标服务    | 8004 | 技术指标计算与信号生成 |
| 策略服务    | 8005 | 策略管理与参数优化     |
| 回测服务    | 8006 | 回测引擎与绩效分析     |
| 账户服务    | 8007 | 账户管理与资金管理     |
| 交易服务    | 8008 | 交易执行与订单管理     |
| 核心引擎    | 8009 | 事件驱动交易引擎       |
| AI 模型服务 | 8010 | AI 模型训练与推理      |

## 📋 环境要求

### 开发环境

- Windows 10/11 64-bit
- 8GB+ RAM（推荐 16GB）
- 20GB+ 可用磁盘空间
- 多核 CPU (推荐 4 核+)

### 软件要求

- Docker Desktop 4.0+
- Conda3 (Python 3.13)
- Node.js 18+
- VSCode + PowerShell 5.1+
- Git 2.30+

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone git@github.com:Jonathan-W-u/quant-trading-system.git
cd quant-trading-system
```

### 2. 配置环境

```powershell
# 复制环境变量文件
Copy-Item .env.example .env

# 编辑 .env 文件，设置密码和配置
# 使用文本编辑器打开 .env 文件
```

### 3. 启动服务

```powershell
# 启动基础服务
docker-compose up -d

# 查看服务状态
docker-compose ps
```

### 4. 访问服务

- 前端: http://localhost:3000
- API 网关: http://localhost:80
- API 文档: http://localhost:8000/docs
- Grafana: http://localhost:3001
- Adminer: http://localhost:8080
- InfluxDB UI: http://localhost:8086

## 📊 数据库架构

### MySQL 数据库 (共享实例，多数据库隔离)

- user_db - 用户相关表
- data_db - 数据元数据
- factor_db - 因子定义和配置
- indicator_db - 指标定义和配置
- strategy_db - 策略配置
- backtest_db - 回测任务和配置
- account_db - 账户信息
- trade_db - 交易记录
- ai_model_db - AI 模型元数据
- core_db - 核心引擎配置

### Redis (缓存和队列)

- DB0: 用户会话管理
- DB1: 数据服务缓存
- DB2: 因子服务缓存
- DB3: 指标服务缓存
- DB4: 策略服务缓存
- DB5: 回测任务队列
- DB6: 账户状态缓存
- DB7: 交易队列
- DB8: 核心引擎事件队列
- DB9: AI 模型缓存
- DB10: 系统级缓存

## 🔧 开发指南

### Python 环境配置

```bash
# 1. 安装 conda 并创建环境:
conda create -n quant-trading python=3.13
conda activate quant-trading

# 2. 安装 Python 依赖:
pip install -r requirements/base.txt
pip install -r requirements/dev.txt
```

### 前端开发

```bash
cd frontend
npm install
npm run dev
```

### 服务开发

```bash
# 进入服务目录
cd services/user_service
# 安装服务依赖
pip install -e .
# 运行服务
python main.py
```

## 📈 性能指标

- 数据获取：支持 1000+标的物实时行情
- 因子计算：支持 100+因子实时计算，延迟<100ms
- 回测速度：日线级别回测（5 年数据）<30 秒
- 订单执行：虚拟交易延迟<10ms，实盘交易延迟<50ms
- 并发用户：支持 100+用户同时在线

## 🔒 安全设计

- 传输加密：HTTPS + TLS 1.3
- 数据加密：敏感数据加密存储
- 访问控制：基于角色的访问控制（RBAC）
- 审计日志：完整操作审计日志
