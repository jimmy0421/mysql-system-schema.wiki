* 用于Trace给定digest值（第一个传参）的语句的Performance Schema监控过程，根据传入的采集时间和采集间隔（第二第三传参），定期从events_statements_history_long和events_stages_history_long表中采集数据，分别创建两张临时表stmt_trace、stmt_stages，从两张consumers表中使用insert ... select...语句分别插入两张临时表，每个采集间隔时间操作一次该语句，然后通过查询各种统计聚合要求从这两张表中执行查询并打印，期间会关闭后台线程和执行该存储过程调用的线程的instruments采集和binlog记录功能(需要SUPER权限)，第四个传参控制是否在执行trace数据收集前清空两个历史事件记录表，第五个传参控制是否自动开启需要的consumers表
  * 如果在performance_schema.events_statements_summary_by_digest表找到了你想要执行追踪分析的语句，可以通过调用该存储过程传入其语句的DIGEST列值，并指定执行追踪时长和间隔，执行完成之后会打印该语句的相关统计信息报告
  * 该存储过程还会尝试执行EXPLAIN操作，但此尝试可能会失败，因为超长的SQL语句可能在存入events_statements_summary_by_digest表时已经被截断了
* 参数：
  * in_digest VARCHAR（32）：要追踪分析的语句在events_statements_summary_by_digest表中的DIGEST列值
  * in_runtime INT：该语句需要追踪收集多长时间的数据，单位秒
  * in_interval DECIMAL（2,2）：在追踪收集期间尝试拍摄快照(其实就是执行一次从两个历史表查询数据并写入查询数据到临时表的操作)的分析间隔时间（以秒为单位，值可以是小数）
  * in_start_fresh BOOLEAN：是否在该存储过程开始执行之前清空performance_schema下的events_statements_history_long和events_stages_history_long表
  * in_auto_enable BOOLEAN：是否自动启用所需的配置(如果没有开启对应的配置，则会在threads、setup_consumers、setup_instruments表中自动对所需要的配置进行开启，在执行结束时自动恢复配置)，注意：如果是执行该存储过程时才开启，对应的consumers表中可能没有指定语句的数据，所以，你最好提前单独开启'%\_history'、'events_wait%'、 'events_transactions%'的consumers配置，'statement/%' 、'stage/%'的instruments配置，开启对应的线程监控配置

* 定义语句(由于定义语句超长，详见如下文本链接)


* 示例
```
# 会话一执行存储过程
root@localhost : sys 10:23:17>  select DIGEST from performance_schema.events_statements_summary_by_digest where SCHEMA_NAME is not null and DIGEST_TEXT regexp 'delete|select|update|insert|alter' \
order by COUNT_STAR desc limit 1 into @x;
Query OK, 1 row affected (0.00 sec)

root@localhost : sys 10:23:21> call ps_trace_statement_digest(@x,10,0.1,true,true);
+-------------------+
| summary          |
+-------------------+
| Disabled 1 thread |
+-------------------+
1 row in set (0.01 sec)

# 会话二执行对应的语句（注意：这里是手工传入digest值，该存储过程可能更多时候用于嵌套在其他存储过程中查询某个资源消耗最多的SQL的digest）
root@localhost : luoxiaobo 10:26:15> select * from t_luoxiaobo limit 100;  #这里执行了10次
+-----+------+---------------------+-------+
| id  | test | datet_time          | test1 |
+-----+------+---------------------+-------+
|  5 | 1    | 2017-07-04 00:13:14 | NULL  |
|  7 | 2    | 2017-07-04 00:13:14 | NULL  |
......

# 回到会话一 10秒后查看结果
......
+--------------------+
| SUMMARY STATISTICS |
+--------------------+
| SUMMARY STATISTICS |
+--------------------+
1 row in set (9.91 sec)

+------------+-----------+-----------+-----------+---------------+---------------+------------+------------+
| executions | exec_time | lock_time | rows_sent | rows_affected | rows_examined | tmp_tables | full_scans |
+------------+-----------+-----------+-----------+---------------+---------------+------------+------------+
|          7 | 1.38 ms  | 488.00 us |      700 |            0 |          700 |          0 |          7 |
+------------+-----------+-----------+-----------+---------------+---------------+------------+------------+
1 row in set (9.93 sec)

+--------------------------------+-------+-----------+
| event_name                    | count | latency  |
+--------------------------------+-------+-----------+
| stage/sql/Sending data        |    7 | 532.58 us |
| stage/sql/starting            |    6 | 279.46 us |
| stage/sql/init                |    7 | 93.88 us  |
| stage/sql/Opening tables      |    7 | 70.64 us  |
| stage/sql/query end            |    7 | 53.42 us  |
| stage/sql/preparing            |    7 | 50.81 us  |
| stage/sql/statistics          |    7 | 45.71 us  |
| stage/sql/freeing items        |    6 | 45.26 us  |
| stage/sql/checking permissions |    9 | 36.30 us  |
| stage/sql/System lock          |    7 | 34.39 us  |
| stage/sql/closing tables      |    7 | 22.69 us  |
| stage/sql/optimizing          |    7 | 18.91 us  |
| stage/sql/end                  |    7 | 4.35 us  |
| stage/sql/cleaning up          |    7 | 3.04 us  |
| stage/sql/executing            |    7 | 1.41 us  |
+--------------------------------+-------+-----------+
15 rows in set (9.93 sec)

+---------------------------+
| LONGEST RUNNING STATEMENT |
+---------------------------+
| LONGEST RUNNING STATEMENT |
+---------------------------+
1 row in set (9.93 sec)

+-----------+-----------+-----------+-----------+---------------+---------------+------------+-----------+
| thread_id | exec_time | lock_time | rows_sent | rows_affected | rows_examined | tmp_tables | full_scan |
+-----------+-----------+-----------+-----------+---------------+---------------+------------+-----------+
|        48 | 344.39 us | 114.00 us |      100 |            0 |          100 |          0 |        1 |
+-----------+-----------+-----------+-----------+---------------+---------------+------------+-----------+
1 row in set (9.93 sec)

+-------------------------------------+
| sql_text                            |
+-------------------------------------+
| select * from t_luoxiaobo limit 100 |
+-------------------------------------+
1 row in set (9.93 sec)

+--------------------------------+-----------+
| event_name                    | latency  |
+--------------------------------+-----------+
| stage/sql/starting            | 75.62 us  |
| stage/sql/checking permissions | 12.90 us  |
| stage/sql/Opening tables      | 19.51 us  |
| stage/sql/init                | 20.83 us  |
| stage/sql/System lock          | 13.88 us  |
| stage/sql/optimizing          | 993.00 ns |
| stage/sql/statistics          | 6.74 us  |
| stage/sql/preparing            | 16.79 us  |
| stage/sql/executing            | 269.00 ns |
| stage/sql/Sending data        | 148.06 us |
| stage/sql/end                  | 716.00 ns |
| stage/sql/query end            | 15.88 us  |
| stage/sql/closing tables      | 3.48 us  |
| stage/sql/freeing items        | 7.28 us  |
| stage/sql/cleaning up          | 456.00 ns |
+--------------------------------+-----------+
15 rows in set (9.93 sec)

+------------------+
| summary          |
+------------------+
| Enabled 1 thread |
+------------------+
1 row in set (10.17 sec)

Query OK, 0 rows affected (10.17 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-ps-trace-statement-digest.html

------

上一篇： [存储过程]() | 下一篇： [存储过程]()