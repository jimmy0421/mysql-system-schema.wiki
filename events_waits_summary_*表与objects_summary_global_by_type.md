* 包含如下几张表，performance_schema在这些表中按照不同的分组列（不同纬度）进行聚合等待事件相关的数据（例如：执行次数，总等待时间，最小、最大、平均等待时间），注意：等待事件的采集功能有一部分默认是禁用的，需要的时候可以通过setup_instruments和setup_objects表动态开启（但对于锁、互斥、condition相关的等待事件，需要在server启动之前配置才会生效）
```
admin@localhost : performance_schema 06:17:11> show tables like '%events_waits_summary%';
+-------------------------------------------------------+
| Tables_in_performance_schema (%events_waits_summary%) |
+-------------------------------------------------------+
| events_waits_summary_by_account_by_event_name        |
| events_waits_summary_by_host_by_event_name            |
| events_waits_summary_by_instance                      |
| events_waits_summary_by_thread_by_event_name          |
| events_waits_summary_by_user_by_event_name            |
| events_waits_summary_global_by_event_name            |
+-------------------------------------------------------+
6 rows in set (0.00 sec)

admin@localhost : performance_schema 06:47:55> show tables like '%objects_%';
+-------------------------------------------+
| Tables_in_performance_schema (%objects_%) |
+-------------------------------------------+
| objects_summary_global_by_type            |
+-------------------------------------------+
1 row in set (0.00 sec)
```

* 其中，所有表都有events_waits_summary_global_by_event_name表中的字段，除此之外，events_waits_summary_by_account_by_event_name表多了USER和HOST列，events_waits_summary_by_host_by_event_name表多了个HOST列，events_waits_summary_by_instance 表多了个OBJECT_INSTANCE_BEGIN列，events_waits_summary_by_thread_by_event_name表多了个THREAD_ID列，events_waits_summary_by_user_by_event_name表多了个USER列，objects_summary_global_by_type表多了OBJECT_TYPE、OBJECT_SCHEMA、OBJECT_NAME但少了EVENT_NAME列
```
CREATE TABLE `events_waits_summary_global_by_event_name` (
  `EVENT_NAME` varchar(128) NOT NULL,
  `COUNT_STAR` bigint(20) unsigned NOT NULL,
  `SUM_TIMER_WAIT` bigint(20) unsigned NOT NULL,
  `MIN_TIMER_WAIT` bigint(20) unsigned NOT NULL,
  `AVG_TIMER_WAIT` bigint(20) unsigned NOT NULL,
  `MAX_TIMER_WAIT` bigint(20) unsigned NOT NULL
) ENGINE=PERFORMANCE_SCHEMA DEFAULT CHARSET=utf8
```

* 每个等待事件摘要表都有一个或多个分组列，以确定如何聚合事件信息。事件名称指的是setup_instruments表中instruments名称(注意：等待事件虽然有部分instruments没有开启，但是默认也开启了一部分，所以，即时等待事件的events_waits_xxx consumers没有开启，等待事件摘要表中也会有等待事件信息)：
  * events_waits_summary_by_account_by_event_name表：按照分组列EVENT_NAME、USER、HOST列进行分组事件信息
  * events_waits_summary_by_host_by_event_name表：按照分组列EVENT_NAME、HOST列进行分组事件信息
  * events_waits_summary_by_instance表：按照分组列EVENT_NAME、OBJECT_INSTANCE_BEGIN列进行分组事件信息。如果一个instruments(event_name)创建有多个实例，则每个实例都具有唯一的OBJECT_INSTANCE_BEGIN值，因此每个实例会进行单独分组
  * events_waits_summary_by_thread_by_event_name表：按照分组列THREAD_ID、EVENT_NAME列进行分组事件信息
  * events_waits_summary_by_user_by_event_name表：按照分组列EVENT_NAME、USER列进行分组事件信息
  * events_waits_summary_global_by_event_name表：按照EVENT_NAME列进行分组事件信息。一个instruments可能创建有多个实例，但是由于该表是全局的 只按照event_name进行聚合统计，所以一恶搞instrumetns的所有实例不会进行单独分组，而是汇总成一行分组信息
  * objects_summary_global_by_type表，详见3.14.5.小节
* 每个等待事件摘要表都包含如下含聚合列（这里排除了各个表各自的分组列，因为每个表的分组列不同，每个表的分组列前面已经提到过了，这里只介绍聚合列），含义如下：
  * COUNT_STAR：事件被执行的数量。此值包括所有事件的执行次数，无论instruments是否有启用计时功能
  * SUM_TIMER_WAIT：聚合给定计时事件的总等待时间。此值仅针对有计时功能的事件instruments或开启了计时功能事件的instruments，如果某事件的instruments不支持计时或者没有开启计时功能，则该字段为NULL。其他xxx_TIMER_WAIT字段值类似
  * MIN_TIMER_WAIT：给定计时事件的最小等待时间
  * AVG_TIMER_WAIT：给定计时事件的平均等待时间
  * MAX_TIMER_WAIT：给定计时时间的最大等待时间
* 等待事件摘要表允许使用TRUNCATE TABLE语句。执行该语句时有如下行为：
  * 对于未按照帐户、主机、用户聚合的摘要表，truncate语句会将聚合列值重置为零，而不是删除行
  * 对于按照帐户、主机、用户聚合的摘要表，truncate语句会删除已开端连接的帐户，主机或用户对应的行，并将其他有连接的行的摘要列值重置为零（实测跟未按照帐号、主机、用户聚合的摘要表一样，只会被重置不会被删除）
* 此外，按照帐户、主机、用户、线程聚合的每个等待事件摘要表或者events_waits_summary_global_by_event_name表，如果依赖的连接表(accounts、hosts、users表)执行truncate时，那么依赖这些连接表数据的摘要表会同时被隐式truncate

* 表记录内容示例
```
# events_waits_summary_by_account_by_event_name表
admin@localhost : performance_schema 02:48:35> select * from events_waits_summary_by_account_by_event_name limit 1;
+------+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| USER | HOST | EVENT_NAME                                | COUNT_STAR | SUM_TIMER_WAIT | MIN_TIMER_WAIT | AVG_TIMER_WAIT | MAX_TIMER_WAIT |
+------+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| NULL | NULL | wait/synch/mutex/sql/TC_LOG_MMAP::LOCK_tc |          0 |              0 |              0 |              0 |              0 |
+------+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
1 row in set (0.01 sec)

# events_waits_summary_by_host_by_event_name表
admin@localhost : performance_schema 02:48:44> select * from events_waits_summary_by_host_by_event_name limit 1;
+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| HOST | EVENT_NAME                                | COUNT_STAR | SUM_TIMER_WAIT | MIN_TIMER_WAIT | AVG_TIMER_WAIT | MAX_TIMER_WAIT |
+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| NULL | wait/synch/mutex/sql/TC_LOG_MMAP::LOCK_tc |          0 |              0 |              0 |              0 |              0 |
+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
1 row in set (0.00 sec)

# events_waits_summary_by_instance表
admin@localhost : performance_schema 02:49:09> select * from events_waits_summary_by_instance limit 1;
+--------------------------------------+-----------------------+------------+----------------+----------------+----------------+----------------+
| EVENT_NAME                          | OBJECT_INSTANCE_BEGIN | COUNT_STAR | SUM_TIMER_WAIT | MIN_TIMER_WAIT | AVG_TIMER_WAIT | MAX_TIMER_WAIT |
+--------------------------------------+-----------------------+------------+----------------+----------------+----------------+----------------+
| wait/synch/mutex/mysys/THR_LOCK_heap |              32611680 |          0 |              0 |              0 |              0 |              0 |
+--------------------------------------+-----------------------+------------+----------------+----------------+----------------+----------------+
1 row in set (0.00 sec)

# events_waits_summary_by_thread_by_event_name表
admin@localhost : performance_schema 02:49:35> select * from events_waits_summary_by_thread_by_event_name limit 1;
+-----------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| THREAD_ID | EVENT_NAME                                | COUNT_STAR | SUM_TIMER_WAIT | MIN_TIMER_WAIT | AVG_TIMER_WAIT | MAX_TIMER_WAIT |
+-----------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
|        1 | wait/synch/mutex/sql/TC_LOG_MMAP::LOCK_tc |          0 |              0 |              0 |              0 |              0 |
+-----------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
1 row in set (0.00 sec)

# events_waits_summary_by_user_by_event_name表
admin@localhost : performance_schema 02:50:05> select * from events_waits_summary_by_user_by_event_name limit 1;
+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| USER | EVENT_NAME                                | COUNT_STAR | SUM_TIMER_WAIT | MIN_TIMER_WAIT | AVG_TIMER_WAIT | MAX_TIMER_WAIT |
+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| NULL | wait/synch/mutex/sql/TC_LOG_MMAP::LOCK_tc |          0 |              0 |              0 |              0 |              0 |
+------+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
1 row in set (0.00 sec)

# events_waits_summary_global_by_event_name表
admin@localhost : performance_schema 02:50:22> select * from events_waits_summary_global_by_event_name limit 1;
+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| EVENT_NAME                                | COUNT_STAR | SUM_TIMER_WAIT | MIN_TIMER_WAIT | AVG_TIMER_WAIT | MAX_TIMER_WAIT |
+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
| wait/synch/mutex/sql/TC_LOG_MMAP::LOCK_tc |          0 |              0 |              0 |              0 |              0 |
+-------------------------------------------+------------+----------------+----------------+----------------+----------------+
1 row in set (0.00 sec)

# objects_summary_global_by_type表
admin@localhost : performance_schema 02:50:45> select * from objects_summary_global_by_type limit 1;
+-------------+---------------+-------------+------------+----------------+----------------+----------------+----------------+
| OBJECT_TYPE | OBJECT_SCHEMA | OBJECT_NAME | COUNT_STAR | SUM_TIMER_WAIT | MIN_TIMER_WAIT | AVG_TIMER_WAIT | MAX_TIMER_WAIT |
+-------------+---------------+-------------+------------+----------------+----------------+----------------+----------------+
| TABLE      | mysql        | plugin      |          0 |              0 |              0 |              0 |              0 |
+-------------+---------------+-------------+------------+----------------+----------------+----------------+----------------+
1 row in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/wait-summary-tables.html

------

上一篇： [summary tables](https://github.com/xiaoboluo768/mysql-system-schema/wiki/summary-tables) | 下一篇： [events_stages_summary_*表](https://github.com/xiaoboluo768/mysql-system-schema/wiki/events_stages_summary_*%E8%A1%A8)