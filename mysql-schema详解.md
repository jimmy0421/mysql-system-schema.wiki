## mysql schema详解
### [1、MySQL 访问权限系统](https://github.com/xiaoboluo768/mysql-system-schema/wiki/MySQL-%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90%E7%B3%BB%E7%BB%9F)
#### 1.1. MySQL 访问权限系统详解
##### [1.1.1. MySQL 提供了哪些权限](https://github.com/xiaoboluo768/mysql-system-schema/wiki/MySQL-%E6%8F%90%E4%BE%9B%E4%BA%86%E5%93%AA%E4%BA%9B%E6%9D%83%E9%99%90)
##### [1.1.2. MySQL 帐号命名规则](https://github.com/xiaoboluo768/mysql-system-schema/wiki/MySQL-%E5%B8%90%E5%8F%B7%E5%91%BD%E5%90%8D%E8%A7%84%E5%88%99)
##### 1.1.3. MySQL 帐号访问控制两阶段
###### [1.1.3.1. 第一阶段(帐号和密码认证)](https://github.com/xiaoboluo768/mysql-system-schema/wiki/%E7%AC%AC%E4%B8%80%E9%98%B6%E6%AE%B5(%E5%B8%90%E5%8F%B7%E5%92%8C%E5%AF%86%E7%A0%81%E8%AE%A4%E8%AF%81))
###### [1.1.3.2. 第二阶段(权限检查)](https://github.com/xiaoboluo768/mysql-system-schema/wiki/%E7%AC%AC%E4%BA%8C%E9%98%B6%E6%AE%B5(%E6%9D%83%E9%99%90%E6%A3%80%E6%9F%A5))
##### [1.1.4. 权限变更的影响](https://github.com/xiaoboluo768/mysql-system-schema/wiki/%E6%9D%83%E9%99%90%E5%8F%98%E6%9B%B4%E7%9A%84%E5%BD%B1%E5%93%8D)
##### [1.1.5. MySQL 常见连接问题](https://github.com/xiaoboluo768/mysql-system-schema/wiki/MySQL-%E5%B8%B8%E8%A7%81%E8%BF%9E%E6%8E%A5%E9%97%AE%E9%A2%98)
#### 1.2. MySQL 访问权限系统表定义详解
* MySQL 访问权限系统表包含如下几张表：
 * user：包含用户帐户和全局权限和其他非权限列表(安全配置选项和资源控制选项列)
 * db：数据库级别的权限表
 * tables_priv：表级别的权限表
 * columns_priv：列级权限表
 * procs_priv：存储过程和函数权限表
 * proxies_priv：代理用户权限表

* 要更改权限表的内容，推荐使用帐号管理语句（如：CREATE USER、GRANT、REVOKE）来间接修改，不建议直接使用DML语句修改权限表，否则后果自负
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