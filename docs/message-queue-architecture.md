# 消息队列架构图 (Message Queue Architecture)

本项目使用 RabbitMQ 作为消息队列中间件，实现订单、库存等业务的异步处理和解耦。

## 整体架构图 (Overall Architecture)

```mermaid
graph TB
    subgraph "订单服务 (Order Service)"
        OS[OrderServiceImpl]
        OSK[SeckillServiceImpl]
        OCL[OrderCloseListener]
        OSKL[OrderSecKillListener]
    end
    
    subgraph "库存服务 (Warehouse Service)"
        WS[WareSkuServiceImpl]
        SRL[StockReleaseListener]
    end
    
    subgraph "订单事件交换机 (order-event-exchange)"
        OEE[order-event-exchange<br/>TopicExchange]
    end
    
    subgraph "库存事件交换机 (stock-event-exchange)"
        SEE[stock-event-exchange<br/>TopicExchange]
    end
    
    subgraph "订单队列"
        ODQ[order.delay.queue<br/>延时队列 TTL:60s]
        ORQ[order.release.order.queue<br/>订单释放队列]
        OSQ[order.seckill.order.queue<br/>秒杀订单队列]
    end
    
    subgraph "库存队列"
        SDQ[stock.delay.queue<br/>延时队列 TTL:120s]
        SRQ[stock.release.stock.queue<br/>库存释放队列]
    end
    
    %% 订单创建流程
    OS -->|1. order.create.order| OEE
    OEE -->|routing: order.create.order| ODQ
    ODQ -->|消息过期<br/>Dead Letter| OEE
    OEE -->|routing: order.release.order| ORQ
    ORQ -->|消费| OCL
    
    %% 秒杀订单流程
    OSK -->|2. order.seckill.order| OEE
    OEE -->|routing: order.seckill.order| OSQ
    OSQ -->|消费| OSKL
    
    %% 订单释放触发库存释放
    OCL -->|3. order.release.other| OEE
    OEE -->|routing: order.release.other.#| SRQ
    SRQ -->|消费| SRL
    
    %% 库存锁定流程
    WS -->|4. stock.locked| SEE
    SEE -->|routing: stock.locked| SDQ
    SDQ -->|消息过期<br/>Dead Letter| SEE
    SEE -->|routing: stock.release.#| SRQ
    
    style ODQ fill:#ffe6e6
    style SDQ fill:#ffe6e6
    style ORQ fill:#e6f3ff
    style SRQ fill:#e6f3ff
    style OSQ fill:#fff4e6
    style OEE fill:#e8f5e9
    style SEE fill:#e8f5e9
```

## 订单相关消息流转 (Order Message Flow)

### 1. 订单创建与自动关闭流程

```mermaid
sequenceDiagram
    participant OS as 订单服务<br/>OrderServiceImpl
    participant OEE as order-event-exchange
    participant ODQ as order.delay.queue<br/>(TTL: 60s)
    participant ORQ as order.release.order.queue
    participant OCL as OrderCloseListener
    participant SRQ as stock.release.stock.queue
    participant SRL as StockReleaseListener
    
    Note over OS: 用户下单
    OS->>OEE: 发送消息<br/>routing-key: order.create.order
    OEE->>ODQ: 路由到延时队列
    Note over ODQ: 消息等待60秒
    ODQ-->>OEE: 消息过期，发送到死信交换机<br/>routing-key: order.release.order
    OEE->>ORQ: 路由到订单释放队列
    ORQ->>OCL: 消费消息
    Note over OCL: 检查订单状态<br/>如果未支付则关闭订单
    OCL->>OEE: 发送消息<br/>routing-key: order.release.other
    OEE->>SRQ: 路由到库存释放队列
    SRQ->>SRL: 消费消息
    Note over SRL: 解锁库存
```

### 2. 秒杀订单流程

```mermaid
sequenceDiagram
    participant SS as 秒杀服务<br/>SeckillServiceImpl
    participant OEE as order-event-exchange
    participant OSQ as order.seckill.order.queue
    participant OSKL as OrderSecKillListener
    participant OS as 订单服务
    
    Note over SS: 秒杀成功
    SS->>OEE: 发送秒杀订单消息<br/>routing-key: order.seckill.order
    OEE->>OSQ: 路由到秒杀订单队列
    OSQ->>OSKL: 消费消息
    OSKL->>OS: 创建秒杀订单
    Note over OS: 生成订单
```

## 库存相关消息流转 (Stock Message Flow)

### 库存锁定与自动释放流程

```mermaid
sequenceDiagram
    participant WS as 库存服务<br/>WareSkuServiceImpl
    participant SEE as stock-event-exchange
    participant SDQ as stock.delay.queue<br/>(TTL: 120s)
    participant SRQ as stock.release.stock.queue
    participant SRL as StockReleaseListener
    
    Note over WS: 锁定库存
    WS->>SEE: 发送消息<br/>routing-key: stock.locked
    SEE->>SDQ: 路由到延时队列
    Note over SDQ: 消息等待120秒
    SDQ-->>SEE: 消息过期，发送到死信交换机<br/>routing-key: stock.release
    SEE->>SRQ: 路由到库存释放队列
    SRQ->>SRL: 消费消息
    Note over SRL: 检查订单状态<br/>根据订单状态决定是否解锁库存
```

## 交换机、队列和绑定关系详细说明

### 订单事件交换机 (order-event-exchange)

| 队列名称 | 路由键 (Routing Key) | 说明 |
|---------|---------------------|------|
| order.delay.queue | order.create.order | 订单创建时发送到延时队列，60秒后自动过期 |
| order.release.order.queue | order.release.order | 订单延时队列过期后的目标队列，用于关闭超时未支付订单 |
| order.seckill.order.queue | order.seckill.order | 秒杀订单队列，处理秒杀订单创建 |
| stock.release.stock.queue | order.release.other.# | 订单关闭时通知库存服务释放库存 |

### 库存事件交换机 (stock-event-exchange)

| 队列名称 | 路由键 (Routing Key) | 说明 |
|---------|---------------------|------|
| stock.delay.queue | stock.locked | 库存锁定时发送到延时队列，120秒后自动过期 |
| stock.release.stock.queue | stock.release.# | 库存延时队列过期后的目标队列，用于自动解锁库存 |

## 死信队列机制 (Dead Letter Queue)

项目使用死信队列实现延时消息功能：

### 订单延时队列配置

```yaml
# order.delay.queue 配置
x-dead-letter-exchange: order-event-exchange
x-dead-letter-routing-key: order.release.order
x-message-ttl: 60000  # 60秒
```

当订单创建消息发送到 `order.delay.queue` 后，60秒内没有被消费，消息会自动过期，并以 `order.release.order` 作为路由键重新发送到 `order-event-exchange`，最终路由到 `order.release.order.queue` 进行订单关闭处理。

### 库存延时队列配置

```yaml
# stock.delay.queue 配置
x-dead-letter-exchange: stock-event-exchange
x-dead-letter-routing-key: stock.release
x-message-ttl: 120000  # 120秒
```

当库存锁定消息发送到 `stock.delay.queue` 后，120秒内没有被消费，消息会自动过期，并以 `stock.release` 作为路由键重新发送到 `stock-event-exchange`，最终路由到 `stock.release.stock.queue` 进行库存释放处理。

## 消息可靠性保证

### 生产者确认机制 (Publisher Confirms)

配置项：
- `spring.rabbitmq.publisher-confirm-type=correlated` - 开启发送方确认（推荐使用此配置，替代已废弃的 publisher-confirms）
- `spring.rabbitmq.publisher-returns=true` - 开启发送失败回调
- `spring.rabbitmq.template.mandatory=true` - 消息路由失败时返回给生产者

实现：
- `ConfirmCallback`: 消息到达 Broker 时回调
- `ReturnCallback`: 消息未路由到队列时回调

### 消费者手动确认 (Manual Acknowledgement)

配置项：
- `spring.rabbitmq.listener.simple.acknowledge-mode=manual` - 手动确认模式

实现方式：
- 成功处理：`channel.basicAck(deliveryTag, false)` - 确认消息
- 处理失败：`channel.basicReject(deliveryTag, true)` - 拒绝消息并重新入队

## 关键业务场景

### 场景1: 订单超时自动关闭

1. 用户下单成功后，订单服务发送消息到 `order.delay.queue`
2. 60秒后消息过期，自动转发到 `order.release.order.queue`
3. `OrderCloseListener` 消费消息，检查订单支付状态
4. 如果订单未支付，关闭订单并发送库存释放消息
5. 库存服务收到消息后解锁库存

### 场景2: 库存自动解锁

1. 订单服务锁定库存后，库存服务发送消息到 `stock.delay.queue`
2. 120秒后消息过期，自动转发到 `stock.release.stock.queue`
3. `StockReleaseListener` 消费消息，检查订单状态
4. 如果订单已取消或超时，解锁库存
5. 如果订单已支付，保持库存锁定状态

### 场景3: 秒杀订单处理

1. 用户参与秒杀，秒杀服务验证通过后发送消息到 `order.seckill.order.queue`
2. `OrderSecKillListener` 异步消费消息创建订单
3. 提升系统响应速度，避免秒杀时订单服务压力过大

## 服务模块说明

- **mall-order**: 订单服务，负责订单创建、订单关闭、秒杀订单处理
- **mall-ware**: 库存服务，负责库存锁定、库存释放
- **mall-seckill**: 秒杀服务，负责秒杀活动和秒杀订单生成

## 消息格式

所有消息使用 JSON 格式序列化（通过 `Jackson2JsonMessageConverter` 实现）。

## 总结

该消息队列架构实现了：
1. **订单和库存的异步解耦**: 通过消息队列实现服务间异步通信
2. **延时消息功能**: 利用死信队列机制实现订单超时关闭和库存自动解锁
3. **消息可靠性保证**: 通过生产者确认和消费者手动确认机制保证消息不丢失
4. **业务解耦**: 订单关闭自动触发库存释放，减少服务间直接调用
5. **高并发支持**: 秒杀场景使用消息队列削峰填谷，保护订单服务
