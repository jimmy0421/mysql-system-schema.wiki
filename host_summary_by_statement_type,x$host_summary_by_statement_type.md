* 按照主机和语句分组的当前语句执行摘要信息（与host_summary_by_statement_latency 视图比起来，该视图只返回执行时间不为0的统计信息，且多了一个statement字段显示语句事件名称层级中的最后一部分字符），数据来源：events_statements_summary_by_host_by_event_name

* host_summary_by_statement_type,x\$host_summary_by_statement_type视图字段含义如下：
  * statement：显示语句事件名称层级中的最后一部分字符，如：statement/com/Prepare instruments，在statement字段中就显示Prepare
  * 其他字段含义与host_summary_by_statement_latency 视图字段含义相同，详见 2.3.5. host_summary_by_statement_latency,x\$host_summary_by_statement_latency

* 视图定义语句
```
# host_summary_by_statement_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW host_summary_by_statement_type (
  host,  statement,  total,  total_latency,  max_latency,  lock_latency,  rows_sent,  rows_examined,  rows_affected,  full_scans
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      SUBSTRING_INDEX(event_name, '/', -1) AS statement,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      sys.format_time(max_timer_wait) AS max_latency,
      sys.format_time(sum_lock_time) AS lock_latency,
      sum_rows_sent AS rows_sent,
      sum_rows_examined AS rows_examined,
      sum_rows_affected AS rows_affected,
      sum_no_index_used + sum_no_good_index_used AS full_scans
  FROM performance_schema.events_statements_summary_by_host_by_event_name
WHERE sum_timer_wait != 0
ORDER BY IF(host IS NULL, 'background', host), sum_timer_wait DESC;

# x$host_summary_by_statement_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$host_summary_by_statement_type (
  host,  statement,  total,  total_latency,  max_latency,  lock_latency,  rows_sent,  rows_examined,  rows_affected,  full_scans
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      SUBSTRING_INDEX(event_name, '/', -1) AS statement,
      count_star AS total,
      sum_timer_wait AS total_latency,
      max_timer_wait AS max_latency,
      sum_lock_time AS lock_latency,
      sum_rows_sent AS rows_sent,
      sum_rows_examined AS rows_examined,
      sum_rows_affected AS rows_affected,
      sum_no_index_used + sum_no_good_index_used AS full_scans
  FROM performance_schema.events_statements_summary_by_host_by_event_name
WHERE sum_timer_wait != 0
ORDER BY IF(host IS NULL, 'background', host), sum_timer_wait DESC;
```

* 视图查询信息示例
```
root@localhost : sys 12:40:40> select * from host_summary_by_statement_type limit 3;
+---------------+----------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
| host          | statement      | total | total_latency | max_latency | lock_latency | rows_sent | rows_examined | rows_affected | full_scans |
+---------------+----------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
| 192.168.2.122 | select        |    5 | 12.92 ms      | 12.55 ms    | 0 ps        |        5 |            0 |            0 |          0 |
| 192.168.2.122 | set_option    |    3 | 258.22 us    | 166.40 us  | 0 ps        |        0 |            0 |            0 |          0 |
| 192.168.2.122 | Register Slave |    1 | 37.68 us      | 37.68 us    | 0 ps        |        0 |            0 |            0 |          0 |
+---------------+----------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
3 rows in set (0.00 sec)

root@localhost : sys 12:41:00> select * from x$host_summary_by_statement_type limit 3;
+---------------+----------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
| host          | statement      | total | total_latency | max_latency | lock_latency | rows_sent | rows_examined | rows_affected | full_scans |
+---------------+----------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
| 192.168.2.122 | select        |    5 |  12922834000 | 12550251000 |            0 |        5 |            0 |            0 |          0 |
| 192.168.2.122 | set_option    |    3 |    258224000 |  166400000 |            0 |        0 |            0 |            0 |          0 |
| 192.168.2.122 | Register Slave |    1 |      37681000 |    37681000 |            0 |        0 |            0 |            0 |          0 |
+---------------+----------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
3 rows in set (0.01 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-host-summary-by-statement-type.html

------

上一篇： [host_summary_by_statement_latency,x$host_summary_by_statement_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/host_summary_by_statement_latency,x$host_summary_by_statement_latency) | 

下一篇： [innodb_buffer_stats_by_schema,x$innodb_buffer_stats_by_schema视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/innodb_buffer_stats_by_schema,x%24innodb_buffer_stats_by_schema)