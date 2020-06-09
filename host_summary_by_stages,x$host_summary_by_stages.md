* 按照主机和事件名称分组的阶段事件摘要信息，默认按照主机和总的执行时间降序排序。数据来源：events_stages_summary_by_host_by_event_name，调用了sys.format_time()自定义函数转换时间单位
* host_summary_by_stages和x\$host_summary_by_stages视图字段含义如下：
  * host：客户端连接的主机名或IP。在Performance Schema表中的HOST列为NULL的行在这里假定为后台线程，且在该视图host列显示为background
  * EVENT_NAME：阶段事件名称
  * total：阶段事件总发生次数
  * total_latency：阶段事件总执行时间
  * avg_latency：阶段事件平均执行时间

* 视图定义语句
```
# host_summary_by_stages
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW host_summary_by_stages (
  host,  event_name,  total,  total_latency,  avg_latency
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      event_name,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      sys.format_time(avg_timer_wait) AS avg_latency
  FROM performance_schema.events_stages_summary_by_host_by_event_name
WHERE sum_timer_wait != 0
ORDER BY IF(host IS NULL, 'background', host), sum_timer_wait DESC;

# x$host_summary_by_stages
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$host_summary_by_stages (
  host,  event_name,  total,  total_latency,  avg_latency
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      event_name,
      count_star AS total,
      sum_timer_wait AS total_latency,
      avg_timer_wait AS avg_latency
  FROM performance_schema.events_stages_summary_by_host_by_event_name
WHERE sum_timer_wait != 0
ORDER BY IF(host IS NULL, 'background', host), sum_timer_wait DESC;
```

* 视图查询信息示例
```
root@localhost : sys 12:39:57> select * from host_summary_by_stages limit 3;
+------------+-------------------------------+-------+---------------+-------------+
| host      | event_name                    | total | total_latency | avg_latency |
+------------+-------------------------------+-------+---------------+-------------+
| background | stage/innodb/buffer pool load |    1 | 4.68 s        | 4.68 s      |
+------------+-------------------------------+-------+---------------+-------------+
1 row in set (0.00 sec)

root@localhost : sys 12:40:15> select * from x$host_summary_by_stages limit 3;
+------------+-------------------------------+-------+---------------+---------------+
| host      | event_name                    | total | total_latency | avg_latency  |
+------------+-------------------------------+-------+---------------+---------------+
| background | stage/innodb/buffer pool load |    1 | 4678671071000 | 4678671071000 |
+------------+-------------------------------+-------+---------------+---------------+
1 row in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-host-summary-by-stages.html

------

上一篇： [host_summary_by_file_io_type,x$host_summary_by_file_io_type视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/host_summary_by_file_io_type,x$host_summary_by_file_io_type) | 

下一篇： [host_summary_by_statement_latency,x$host_summary_by_statement_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/host_summary_by_statement_latency,x%24host_summary_by_statement_latency)