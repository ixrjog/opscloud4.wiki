### ApacheDS安装
* 安装JDK8(直接官网下载rpm包安装)
```
rmp -ivh jdk-8u51-linux-x64.rpm
```
* 安装ApacheDS（官网下载apacheds-2.0.0.AM25-64bit.bin）
```
./apacheds-2.0.0.AM25-64bit.bin
```


### ApacheDS相关说明
* 默认安装程序目录 /opt/apacheds-2.0.0.AM25 (注意版本号)
* 默认安装数据目录 /var/lib/apacheds-2.0.0.AM25 (注意版本号)
* 默认的管理组 cn=Administrators,ou=groups,ou=system
  给外部平台（zabbix,sonar,jenkins..）的ldap账户建议绑定到cn=Administrators,ou=groups,ou=system

### ApacheDS远程同步
* 官网下载客户端ApacheDirectoryStudio
* 配置链接到ldapServer,右键菜单打开OpenConfiguration，Replication配置页，点Add按钮
```
Replication Mode : Refresh And Persist
Remote Host : {{填入远程LDAP服务器IP}}
Remote Port : {{填入远程LDAP服务器端口:10389}}
Bind DN : {{管理账户:uid=admin,ou=system}}
Bind Password : {{管理密码默认是:secret}}

Base DN : {{同步层级: ou=system}}
Attributes : 勾选All Attributes
```
远程同步不会同步cn=Administrators,ou=groups,ou=system,建议手动导出，导入配置


### Jenkins接入ApacheDS配置
* 安装Jenkins插件“LDAP Plugin”
