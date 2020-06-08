## performance_schema详解
相关名词解释：
* instruments和consumers：performance_schema采用生产者/消费者模型
  * instruments：这里指的是用于在mysql源码文件中用于实现事件信息收集的一套机制的代码，我们可以把他叫做事件的监视器，用于检测mysql内部在做各种事情事产生了哪些事件，以及这些事件的资源开销等，它是事件数据的来源，提供者，生产者
  * consumers：这里指的是performance_schema下的视图表，用于存放instruments检测产生的事件数据，对于instruments来讲，它是事件数据的消费者
* objects：在performance_schema的setup_objects表中，按照特定对象作为配置规则来进行配置监控，如按库（schema）、表、事件（这里指的应该是任务调度器，即event scheduler）、存储程序(存储过程、存储函数)的纬度来进行配置，Objects指的就是这些库、表、事件、存储程序。

参考链接：
* performance_schema：https://dev.mysql.com/doc/refman/5.7/en/performance-schema.html
### [1、 简介](https://github.com/xiaoboluo768/mysql-system-schema/wiki/%E7%AE%80%E4%BB%8B)
### 2、配置
* 关于performance_schema的配置，按照官方文档的顺序梳理为三个部分，即编译安装时指定的编译配置选项、启动server时指定的配置选项、以及在server运行期间给定的配置选项分别进行讲解

#### [2.1. 编译安装配置](https://github.com/xiaoboluo768/mysql-system-schema/wiki/%E7%BC%96%E8%AF%91%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AE)
#### [2.2. 启动时配置](https://github.com/xiaoboluo768/mysql-system-schema/wiki/%E5%90%AF%E5%8A%A8%E6%97%B6%E9%85%8D%E7%BD%AE)
#### 2.3. 运行时配置
* performance_schema使用如下几张配置表来配置相关监视功能配置：
```
mysql> SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA = 'performance_schema' AND TABLE_NAME LIKE 'setup%';

+-------------------+
| TABLE_NAME        |
+-------------------+
| setup_actors      |
| setup_consumers   |
| setup_instruments |
| setup_objects     |
| setup_timers      |
+-------------------+
5 rows in set (0.01 sec)
```

* 通过这些表你可以配置哪些instruments需要打开，哪些consumers记录表需要打开，instruments使用的时间单位，以及查询相关设置信息等待，如果您具有UPDATE这些表的权限，则可以使用UPDATE语句来修改这些配置表中的配置信息
  * 另外，还有一张用于设置线程对象的配置表：threads，该表是在线程创建的时候根据前面5张配置表中的设置自动生成的，生成之后可以在threads表中单独对某个线程进行配置

##### [2.3.1. performance_schema事件计时器配置](https://github.com/xiaoboluo768/mysql-system-schema/wiki/performance_schema%E4%BA%8B%E4%BB%B6%E8%AE%A1%E6%97%B6%E5%99%A8%E9%85%8D%E7%BD%AE)
##### [2.3.2. performance_schema事件过滤配置](https://github.com/xiaoboluo768/mysql-system-schema/wiki/performance_schema%E4%BA%8B%E4%BB%B6%E8%BF%87%E6%BB%A4%E9%85%8D%E7%BD%AE)
##### [2.3.3. Pre-Filtering 事件配置](https://github.com/xiaoboluo768/mysql-system-schema/wiki/Pre-Filtering-%E4%BA%8B%E4%BB%B6%E9%85%8D%E7%BD%AE)
###### [2.3.3.1. Pre-Filtering by instruments](https://github.com/xiaoboluo768/mysql-system-schema/wiki/Pre-Filtering-by-instruments)
###### [2.3.3.2. Pre-Filtering by objects](https://github.com/xiaoboluo768/mysql-system-schema/wiki/Pre-Filtering-by-objects)
###### [2.3.3.3. Pre-Filtering by threads](https://github.com/xiaoboluo768/mysql-system-schema/wiki/Pre-Filtering-by-threads)
###### [2.3.3.4. Pre-Filtering by consumers](https://github.com/xiaoboluo768/mysql-system-schema/wiki/Pre-Filtering-by-consumers)
###### [2.3.3.5. setup_instruments和setup_consumers配置协作示例](https://github.com/xiaoboluo768/mysql-system-schema/wiki/setup_instruments%E5%92%8Csetup_consumers%E9%85%8D%E7%BD%AE%E5%8D%8F%E4%BD%9C%E7%A4%BA%E4%BE%8B)
### 3、performance_schema表描述
#### 3.1. setup_*配置表
##### 3.1.1. setup_actors
##### 3.1.2. setup_consumers
##### 3.1.3. setup_instruments
##### 3.1.4. setup_objects
##### 3.1.5. setup_timers
#### 3.2. instance tables
##### 3.2.1. cond_instances
##### 3.2.2. file_instances
##### 3.2.3. mutex_instances
##### 3.2.4. rwlock_instances
##### 3.2.5. socket_instances
#### 3.3. wait event tables
##### 3.3.1. events_waits_current
##### 3.3.2. events_waits_history
##### 3.3.3. events_waits_history_long
#### 3.4. stage event tables
##### 3.4.1. events_stages_current
##### 3.4.2. events_stages_history
##### 3.4.3. events_stages_history_long
#### 3.5. statement event tables
##### 3.5.1. events_statements_current
##### 3.5.2. events_statements_history
##### 3.5.3. events_statements_history_long
##### 3.5.4.prepared_statements_instances
#### 3.6. transacton tables
##### 3.6.1. events_transactions_current
##### 3.6.2. events_transactions_history
##### 3.6.3. events_transactions_history_long
#### 3.7. connection tables
##### 3.7.1. accounts
##### 3.7.2. hosts
##### 3.7.3. users
#### 3.8. connection attribute tables
##### 3.8.1. session_account_connect_attrs
##### 3.8.2. session_connect_attrs
#### 3.9. user variables tables
##### 3.9.1. user_variables_by_thread
#### 3.10. replication tables
##### 3.10.1. replication_applier_configuration
##### 3.10.2.replication_applier_status
##### 3.10.3.replication_applier_status_by_coordinator
##### 3.10.4.replication_applier_status_by_worker
##### 3.10.5.replication_connection_configuration
##### 3.10.6.replication_connection_status
##### 3.10.7.replication_group_member_stats
##### 3.10.8.replication_group_members
#### 3.11. lock tables
##### 3.11.1. metadata_locks
##### 3.11.2. table_handles
#### 3.12. system variables tables
##### 3.12.1. global_variables与session_variables
#### 3.13. status variables tables
##### 3.13.1. global_status与session_status
#### 3.14. summary tables
##### 3.14.1. events_waits_summary_*表与objects_summary_global_by_type
##### 3.14.2. events_stages_summary_*表
##### 3.14.3. events_statements_summary_*表与prepared_statements_instances
##### 3.14.4. events_transactions_summary_*表
##### 3.14.5. objects_summary_global_by_type表
##### 3.14.6.file_summary_*表
##### 3.14.7. table_*_summary_*表
##### 3.14.8. socket_summary_*表
##### 3.14.9. memory_summary_*表
##### 3.14.10. status_by_account、status_by_host、status_by_user
#### 3.15. 其他混杂表
##### 3.15.1. host_cache
##### 3.15.2. performance_timers
##### 3.15.3. threads
#### 3.16. performance_schema中信息摘要表
### 4、performance_schema内存分配模型
### 5、性能分析思路
### 6、相关system variables和status variables
### 7、使用示例
#### 7.1. 快速入门
### 8、总结