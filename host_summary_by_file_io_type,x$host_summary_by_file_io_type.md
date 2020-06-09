* 按照主机和事件名称分组的文件I/O摘要信息，默认按照主机和总I/O等待时间降序排序。数据来源：events_waits_summary_by_host_by_event_name，调用了sys.format_time()自定义函数转换时间单位
* host_summary_by_file_io_type和x\$host_summary_by_file_io_type视图字段含义如下：
  * host：客户端连接的主机名或IP。在Performance Schema表中的HOST列为NULL的行在这里假定为后台线程，且在该视图host列显示为background
  * EVENT_NAME：文件I/O事件名称
  * total：文件I/O事件发生总次数
  * total_latency：文件I/O事件的总等待时间（执行时间）
  * max_latency：文件I/O事件的单次最大等待时间（执行时间）

* 视图定义语句
```
# host_summary_by_file_io_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW host_summary_by_file_io_type (
  host,  event_name,  total,  total_latency,  max_latency
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      event_name,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      sys.format_time(max_timer_wait) AS max_latency
  FROM performance_schema.events_waits_summary_by_host_by_event_name
WHERE event_name LIKE 'wait/io/file%'
  AND count_star > 0
ORDER BY IF(host IS NULL, 'background', host), sum_timer_wait DESC;

# x$host_summary_by_file_io_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$host_summary_by_file_io_type (
  host,  event_name,  total,  total_latency,  max_latency
) AS
SELECT IF(host IS NULL, 'background', host) AS host,
      event_name,
      count_star AS total,
      sum_timer_wait AS total_latency,
      max_timer_wait AS max_latency
  FROM performance_schema.events_waits_summary_by_host_by_event_name
WHERE event_name LIKE 'wait/io/file%'
  AND count_star > 0
ORDER BY IF(host IS NULL, 'background', host), sum_timer_wait DESC;
```

* 视图查询信息示例
```
root@localhost : sys 12:39:51> select * from host_summary_by_file_io_type limit 3;
+---------------+--------------------------------------+-------+---------------+-------------+
| host          | event_name                          | total | total_latency | max_latency |
+---------------+--------------------------------------+-------+---------------+-------------+
| 192.168.2.122 | wait/io/file/sql/binlog              |    11 | 53.33 us      | 24.33 us    |
| background    | wait/io/file/innodb/innodb_data_file |  1631 | 5.85 s        | 35.48 ms    |
| background    | wait/io/file/sql/FRM                |  2151 | 3.89 s        | 26.10 ms    |
+---------------+--------------------------------------+-------+---------------+-------------+
3 rows in set (0.01 sec)

root@localhost : sys 12:39:54> select * from x$host_summary_by_file_io_type limit 3;
+---------------+--------------------------------------+-------+---------------+-------------+
| host          | event_name                          | total | total_latency | max_latency |
+---------------+--------------------------------------+-------+---------------+-------------+
| 192.168.2.122 | wait/io/file/sql/binlog              |    11 |      53332848 |    24334839 |
| background    | wait/io/file/innodb/innodb_data_file |  1631 | 5851714703037 | 35476899531 |
| background    | wait/io/file/sql/FRM                |  2151 | 3894316306089 | 26099526756 |
+---------------+--------------------------------------+-------+---------------+-------------+
3 rows in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-host-summary-by-file-io-type.html

------

上一篇： [host_summary_by_file_io,x$host_summary_by_file_io视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/host_summary_by_file_io,x$host_summary_by_file_io) | 

下一篇： [host_summary_by_stages,x$host_summary_by_stages视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/host_summary_by_stages,x%24host_summary_by_stages)