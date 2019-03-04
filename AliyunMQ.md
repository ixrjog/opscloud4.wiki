### 消费堆积:
消费堆积的报警阈值。阈值的可填范围是 1 到 100，000，000。 (如果填写0则不告警)

### 消费延迟（单位毫秒ms）:
消费延迟的值是指该 Group ID 最近一次消费该 Topic 消息的时间和该 Topic 最近一次发送消息的时间之间的差值。推荐值 10000(10秒)。(如果填写0则不告警)

### GID是否在线:
只要该 Group ID 下有一个消费者实例在线，就显示在线 ，此时您可以看到页面下方的连接信息区域显示了在线的消费者实例信息；若该 Group ID 下所有消费者实例都不在线，则显示离线。

### 订阅关系是否一致:
消息队列 RocketMQ 里的一个消费者 Group ID 代表一个 Consumer 实例群组。 对于大多数分布式应用来说，一个消费者 Group ID 下通常会挂载多个 Consumer 实例。 订阅关系一致指的是同一个消费者 Group ID 下所有 Consumer 实例的处理逻辑必须完全一致。 一旦订阅关系不一致，消息消费的逻辑就会混乱，甚至导致消息丢失。

由于消息队列 RocketMQ 的订阅关系主要由 Topic+Tag 共同组成，因此，保持订阅关系一致意味着同一个消费者 Group ID 下所有的实例需在以下两方面均保持一致：

1. 订阅的 Topic 必须一致；
2. 订阅的 Topic 中的 Tag 必须一致。

#### 订阅关系图片示例
* 正确订阅关系图片示例

在下图中，多个 Group ID 订阅了多个 Topic，并且每个 Group ID 里的多个消费者实例的订阅关系保持了一致。
![](http://docs-aliyun.cn-hangzhou.oss.aliyun-inc.com/assets/pic/43523/cn_zh/1547609852730/subscritpion%202.png)
* 错误订阅关系图片示例

在下图中，单个 Group ID 订阅了多个 Topic，但是该 Group ID 里的多个消费者实例的订阅关系并没有保持一致。
![](http://docs-aliyun.cn-hangzhou.oss.aliyun-inc.com/assets/pic/43523/cn_zh/1547609875554/subscription%201.png)
[详见阿里云文档](https://help.aliyun.com/document_detail/43523.html?spm=a2c4g.11186623.2.16.664668af59DNnG)
