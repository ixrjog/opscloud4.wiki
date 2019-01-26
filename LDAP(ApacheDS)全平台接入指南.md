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
* 在ApacheDS服务器上创建2个组(可通过opscloud创建)
  - cn=jenkins-admin,ou=groups,ou=system (管理组)
  - cn=jenkins-users,ou=groups,ou=system (普通用户)
* 在opscloud中创建用户admin-jenkins,并加入Administrators组（cn=admin-jenkins,ou=users,ou=system）
* Jenkins-系统管理-全局安全配置
```
Security Realm : 选择"LDAP"
   Server : {{配置ldap服务器url: ldap://ldap.example.com:10389}}
   root DN : ou=system
   User search base : ou=users
   User search filter : cn={0}
   Group search base : ou=groups
   Group search filter : (&(cn={0})(objectclass=groupOfUniqueNames))
   Group membership : 选择“Search for LDAP groups containing user”
   Manager DN : {{管理账户参考:cn=admin-jenkins,ou=users,ou=system}}
   Manager Password : {{管理账户密码}}
   Display Name LDAP attribute : displayname
   Email Address LDAP attribute : mail

Authorization : 选择"安全矩阵"
   "Add user or group.."按钮添加jenkins-admin，jenkins-users(这2个组提前用opscloud建好)
   勾选组对应的权限，jenkins-admin可勾选全部
```

### Sonar接入ApacheDS配置
* 在ApacheDS服务器上创建2个组(可通过opscloud创建)
  - cn=sonar-administrators,ou=groups,ou=system (管理员组，此名称不要修改可直接和sonar用户组绑定)
  - cn=sonar-users,ou=groups,ou=system (普通用户组，此名称不要修改可直接和sonar用户组绑定)
* 在opscloud中创建用户admin-sonar,并加入Administrators组（cn=sonar-admin,ou=users,ou=system）
* 修改sonar配置文件 conf/sonar.properties
```
# LDAP configuration
# General Configuration
sonar.security.realm=LDAP
ldap.url=ldap://ldap.example.com:10389
ldap.bindDn=cn=admin-sonar,ou=users,ou=system
ldap.bindPassword={{此处填入管理账户密码}}

# User Configuration
ldap.user.baseDn=ou=users,ou=system
ldap.user.request=(&(objectClass=inetOrgPerson)(cn={login}))
ldap.user.realNameAttribute=displayName
ldap.user.emailAttribute=mail

# Group Configuration
ldap.group.baseDn=ou=groups,ou=system
ldap.group.request=(&(objectClass=groupOfUniqueNames)(uniqueMember={dn}))
```
