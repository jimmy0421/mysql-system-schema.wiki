## mysql schema详解
### 1、MySQL 访问权限系统
#### 1.1. MySQL 访问权限系统详解
##### 1.1.1. MySQL 提供了哪些权限
##### 1.1.2. MySQL 帐号命名规则
##### 1.1.3. MySQL 帐号访问控制两阶段
###### 1.1.3.1. 第一阶段(帐号和密码认证)
###### 1.1.3.2. 第二阶段(权限检查)
##### 1.1.4. 权限变更的影响
##### 1.1.5. MySQL 常见连接问题
#### 1.2. MySQL 访问权限系统表定义详解
##### 1.2.1. user
##### 1.2.2. db
##### 1.2.3. tables_priv
##### 1.2.4. columns_priv
##### 1.2.5. procs_priv
##### 1.2.6. proxies_priv
### 2、元数据和统计信息表
#### 2.1. 统计信息表
##### 2.1.1. innodb_table_stats
##### 2.1.2. innodb_index_stats
#### 2.2. ndb_binlog_index
#### 2.3. plugin
#### 2.4. proc
#### 2.5. 优化器成本模型数据
##### 2.5.1. engine_cost
##### 2.5.2. server_cost
#### 2.6. event
#### 2.7. func
#### 2.8. gtid_executed
#### 2.9. 时区系统表
##### 2.9.1. time_zone
##### 2.9.2. time_zone_leap_second
##### 2.9.3. time_zone_name
##### 2.9.4. time_zone_transition
##### 2.9.5. time_zone_transition_type
#### 2.10. servers
### 3、复制信息表
#### 3.1. slave_master_info
#### 3.2. slave_relay_log_info
#### 3.3. slave_worker_info
### 4、日志表
#### 4.1. general_log
#### 4.2. slow_log
### 5、帮助信息表
#### 5.1. help_category
#### 5.2. help_keyword
#### 5.3. help_relation
#### 5.4. help_topic
#### 5.5. MySQL 命令行帮助
##### 5.5.1. Server端帮助文档
##### 5.5.2. Client 端帮助文档
### 6、其他
#### 6.1. 日志审计表
##### 6.1.1. audit_log_filter表
##### 6.1.2. audit_log_user表
#### 6.2. 防火墙规则表
##### 6.2.1. firewall_users表
##### 6.2.2. firewall_whitelist表