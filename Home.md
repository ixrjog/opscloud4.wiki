Welcome to the opsCloud wiki!

#### 主要功能
+ 动态数据源
  + Zabbix、Nacos、LDAP、Jenkins、Guacamole、Ansible、Nexus、Gitlab、Sonar、Dingtalk、TencentExmail
  + `Kubernetes`
    + ACK、EKS
  + `Aliyun`
    + ECS、Image、VPC、RAM[User、Policy]、RDS[Instance、Database、Redis]、DMS[User]、ONS[Instance、Topic、Group]、Log
  + `AWS`
    + EC2、IAM[User、Policy]、SQS[Queue]、SNS[Topic、Subscription]
+ 远程控制
  + 远程桌面[RDP、VNC]
    + apache-guacamole
  + WebTerminal
    + 支持多开、会话复制、命令同步
  + SSH-Server
    + 原生SSH协议实现，支持ED25519密钥
    + 简化用户登录，自动关联用户Gitlab账户中配置的公钥
    + 展示服务器环境，标签，授权账户
    + 支持Kubernetes容器登录或直接查看容器日志
    + 以事件驱动技术
    + 部署架构

```mermaid
flowchart LR
    A[User] -->|SSH:22| B{SLB}
    B-->|TCP:2222| C[Opscloud Server] 
    B-->|TCP:2222| D[Opscloud Server] 
```

+ 服务器批量任务
  + Ansible Playbook
  + 单服务器多线程实现，任务日志更加清晰
+ RBAC,MFA(OTP)
+ 集群架构
  + 实例健康检查接口 /api/instance/health/lb-check (GET) 
  + 分布式调度任务(Quartz)、定时任务分布式锁(Shedlock)、任务并发锁(Redis)
  + 高性能、可伸缩、高可用性
    + 集群SLA99.99%
    + 无管理服务器上限
    + 无Kubernetes集群上限
+ API文档
  + example.com/doc.html
  + API Token
