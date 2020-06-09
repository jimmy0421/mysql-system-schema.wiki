* 创建一个当前服务器中正在执行的语句的分析报告(server根据总体或者增量活动进行计算)，该报告是根据在events_statements_summary_by_digest中的总数据或者events_statements_summary_by_digest表中的增量数据进行计算的，使用该存储过程步骤较为复杂，完整步骤为7个，最少步骤为3个，使用过程中可以使用临时表保存中间数据（根据三个传参具体值而定），然后基于中间数据做对比来输出总体、增量数据报告等
  * 该存储过程在diagnostics()存储过程中作为辅助存储过程使用，算是在MySQL 5.7.18版本中使用起来最为复杂的一个存储过程
  * 执行该存储过程需要SUPER权限，因为它在执行期间修改会话级别的sql_log_bin系统变量禁用二进制日志记录功能
  * 该存储过程在MySQL 5.7.9中新增
* 参数：
  * in_action ENUM（'snapshot'，'overall'，'delta'，'create_tmp'，'create_table'，'save'，'cleanup'）：该存储过程执行时需要采取什么action。action有效值如下：
    * snapshot：保存一个快照，默认情况是创建performance_schema.events_statements_summary_by_digest表的当前内容的快照，通过设置in_table参数，在执行'save'的action时会通过insert into ...select..语句把快照拷贝到in_table参数指定的表中(如果in_table参数给定的一个具体的表名，而不是NULL值或者now()函数的话)，快照存储在sys.tmp_digests临时表中
    * overall：overall action根据in_table参数指定的表中的内容进行总体分析报告（当in_table参数指定一个具体的表名时，overall action才会在in_table参数指定的表中查询数据做分析，如果指定NULL值，则overall action会使用指定表在sys.tmp_digests临时表中的最后一个快照来做分析----使用NULL值时如果不存在任何快照则会重新创建一个新的快照，如果使用NOW()函数，则overall action会在sys.tmp_digests临时表中创建一个新的快照来覆盖已经存在的快照数据并用来做分析），in_views参数值和statement_performance_analyzer.limit配置选项会影响此存储过程的操作
    * delta：生成增量分析报告。在in_table参数指定的引用表和快照数据之间进行计算(该快照必须存在，增量分析报告必须先执行snapshot action先生成一个初始快照，然后执行save action保存初始快照到in_table参数指定的表中，然后隔一段时间之后，再使用snapshot产生一个新的快照数据覆盖sys.tmp_digests临时表中的快照数据，再对in_table指定的表和sys.tmp_digests临时表之间的初始快照和结束快照时间做差值计算并保存到sys.tmp_digests_delta临时表)。计算增量分析报告在输出时查询sys.tmp_digests_delta临时表代替sys.tmp_digests表。in_views参数和statement_performance_analyzer.limit配置选项影响此过程的操作。
    * create_table：创建一个常规表(基表)供之后用于存储快照数据（例如：增量计算需要基于in_table参数指定的表内容和in_table参数指定的表中的快照数据之间进行差异计算得出）
    * create_tmp：创建一个临时表供之后用于存储快照数据（例如：增量计算需要基于in_table参数指定的表内容和in_table参数指定的表中的快照数据之间进行差异计算得出）
    * save：将sys.tmp_digests临时表中的快照数据保存到由in_table指定的表中。该表必须存在并具有正确的结构。如果sys.tmp_digests临时表中没有存在的快照，则会先创建一个新的快照
    * cleanup：删除用于保存快照和增量计算数据的临时表
  * in_table VARCHAR（129）：用于由in_action参数指定的某些action操作需要的表参数。使用格式为：db_name.tbl_name或tbl_name，不使用任何反引号（`）标识符引用字符。数据库名和表名字符串内不支持点号（'.'），in_table值的含义在各个in_action值描述中有详细说明
  * in_views SET（'with_runtimes_in_95th_percentile'，'analysis'，'with_errors_or_warnings'，'with_full_table_scans'，'with_sorting'，'with_temp_tables'，'custom'）：该存储过程执行会基于哪些视图做分析报告(可以理解为statement_performance_analyzer存储过程分析内容最终以那个视图来输出)，此参数是一个SET类型值，因此传入参数值可以包含多个视图名称，以逗号分隔(但需要引号把整个字符串引起来)。如果传入为NULL值，则使用默认值，默认值是除custom之外的所有视图（'with_runtimes_in_95th_percentile,analysis,with_errors_or_warnings,with_full_table_scans,with_sorting,with_temp_tables'），如下：
    * with_runtimes_in_95th_percentile：使用statements_with_runtimes_in_95th_percentile视图输出报告内容
    * analysis：使用statement_analysis视图输出报告内容
    * with_errors_or_warnings：使用statements_with_errors_or_warnings视图输出报告内容
    * with_full_table_scans：使用statements_with_full_table_scans视图输出报告内容
    * with_sorting：使用statements_with_sorting视图输出报告内容
    * with_temp_tables：使用statements_with_temp_tables视图输出报告内容
    * custom：使用自定义视图输出报告内容。该视图必须实现自己创建好且需要使用statement_performance_analyzer.view配置选项先指定，然后才能调用statement_performance_analyzer()存储过程
* 配置选项：
  * 详见2.2.1. sys_config表 小节

* 定义语句(定义语句太长，详见如下文本链接)


* 示例（以最复杂的步骤为例）
```
root@localhost : sys 12:13:01> CALL statement_performance_analyzer('create_tmp', 'luoxiaobo.tmp_digests_ini', NULL);
+-------------------+
| summary          |
+-------------------+
| Disabled 1 thread |
+-------------------+
1 row in set (0.01 sec)

+------------------+
| summary          |
+------------------+
| Enabled 1 thread |
+------------------+
1 row in set (0.04 sec)

Query OK, 0 rows affected (0.04 sec)

# 这里可以到其他会话里执行一些语句

root@localhost : sys 01:03:06> CALL statement_performance_analyzer('snapshot', NULL, NULL);
+-------------------+
| summary          |
+-------------------+
| Disabled 1 thread |
+-------------------+
1 row in set (0.00 sec)

+------------------+
| summary          |
+------------------+
| Enabled 1 thread |
+------------------+
1 row in set (0.03 sec)

Query OK, 0 rows affected (0.03 sec)

root@localhost : sys 01:03:25> CALL statement_performance_analyzer('save', 'luoxiaobo.tmp_digests_ini', NULL);
+-------------------+
| summary          |
+-------------------+
| Disabled 1 thread |
+-------------------+
1 row in set (0.00 sec)

+------------------+
| summary          |
+------------------+
| Enabled 1 thread |
+------------------+
1 row in set (0.02 sec)

Query OK, 0 rows affected (0.02 sec)

root@localhost : sys 01:03:36> DO SLEEP(60);
Query OK, 0 rows affected (59.99 sec)

# 这里可以到其他会话里执行一些语句

root@localhost : sys 01:07:56> CALL statement_performance_analyzer('snapshot', NULL, NULL);
+-------------------+
| summary          |
+-------------------+
| Disabled 1 thread |
+-------------------+
1 row in set (0.02 sec)

+------------------+
| summary          |
+------------------+
| Enabled 1 thread |
+------------------+
1 row in set (0.13 sec)

Query OK, 0 rows affected (0.13 sec)

root@localhost : sys 01:11:22> CALL statement_performance_analyzer('overall', NULL, 'with_runtimes_in_95th_percentile')\G;
*************************** 1. row ***************************
summary: Disabled 1 thread
1 row in set (0.01 sec)

*************************** 1. row ***************************
Next Output: Queries with Runtime in 95th Percentile
1 row in set (0.02 sec)

*************************** 1. row ***************************
            query: SELECT * FROM `t_luoxiaobo` WHERE `id` > ? ORDER BY `test` 
              db: luoxiaobo
        full_scan: 
      exec_count: 1
        err_count: 1
      warn_count: 0
    total_latency: 2.68 m
      max_latency: 2.68 m
      avg_latency: 2.68 m
        rows_sent: 0
    rows_sent_avg: 0
    rows_examined: 33569902
rows_examined_avg: 33569902
      first_seen: 2017-09-09 01:11:11
        last_seen: 2017-09-09 01:11:11
          digest: 16161a958d360be1efa81886eb2057ee
*************************** 2. row ***************************
            query: CALL `sys` . `ps_trace_thread` ... , ... , TRUE , FALSE , TRUE ) 
              db: sys
        full_scan: 
      exec_count: 1
        err_count: 0
      warn_count: 0
    total_latency: 1.00 m
      max_latency: 1.00 m
      avg_latency: 1.00 m
        rows_sent: 0
    rows_sent_avg: 0
    rows_examined: 0
rows_examined_avg: 0
      first_seen: 2017-09-09 00:13:02
        last_seen: 2017-09-09 00:13:02
          digest: 6c0b94107d35e627268233db0810b042
*************************** 3. row ***************************
            query: DO `SLEEP` (?) 
              db: sys
        full_scan: 
      exec_count: 1
        err_count: 0
      warn_count: 0
    total_latency: 1.00 m
      max_latency: 1.00 m
      avg_latency: 1.00 m
        rows_sent: 0
    rows_sent_avg: 0
    rows_examined: 0
rows_examined_avg: 0
      first_seen: 2017-09-09 01:04:43
        last_seen: 2017-09-09 01:04:43
          digest: 624e28afd2bdb6c3dade7145a8b4b873
3 rows in set (0.03 sec)

*************************** 1. row ***************************
summary: Enabled 1 thread
1 row in set (0.04 sec)

Query OK, 0 rows affected (0.04 sec)

ERROR: 
No query specified

root@localhost : sys 01:12:19> CALL statement_performance_analyzer('delta', 'luoxiaobo.tmp_digests_ini', 'with_runtimes_in_95th_percentile')\G;
*************************** 1. row ***************************
summary: Disabled 1 thread
1 row in set (0.00 sec)

*************************** 1. row ***************************
Next Output: Queries with Runtime in 95th Percentile
1 row in set (0.02 sec)

*************************** 1. row ***************************
            query: SELECT * FROM `t_luoxiaobo` WHERE `id` > ? ORDER BY `test` 
              db: luoxiaobo
        full_scan: 
      exec_count: 1
        err_count: 1
      warn_count: 0
    total_latency: 2.68 m
      max_latency: 2.68 m
      avg_latency: 2.68 m
        rows_sent: 0
    rows_sent_avg: 0
    rows_examined: 33569902
rows_examined_avg: 33569902
      first_seen: 2017-09-09 01:11:11
        last_seen: 2017-09-09 01:11:11
          digest: 16161a958d360be1efa81886eb2057ee
*************************** 2. row ***************************
            query: DO `SLEEP` (?) 
              db: sys
        full_scan: 
      exec_count: 1
        err_count: 0
      warn_count: 0
    total_latency: 1.00 m
      max_latency: 1.00 m
      avg_latency: 1.00 m
        rows_sent: 0
    rows_sent_avg: 0
    rows_examined: 0
rows_examined_avg: 0
      first_seen: 2017-09-09 01:04:43
        last_seen: 2017-09-09 01:04:43
          digest: 624e28afd2bdb6c3dade7145a8b4b873
2 rows in set (0.04 sec)

*************************** 1. row ***************************
summary: Enabled 1 thread
1 row in set (0.05 sec)

Query OK, 0 rows affected (0.05 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-statement-performance-analyzer.html

------

上一篇： [存储过程]() | 下一篇： [存储过程]()