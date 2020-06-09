* 按照文件读写字节数排序的全局I/O操作时间开销统计信息，默认情况下按照总I/O读写总字节数进行降序排序。数据来源：file_summary_by_event_name
* io_global_by_wait_by_bytes和x\$io_global_by_wait_by_bytes视图字段含义如下：
  * EVENT_NAME：去掉了'wait/io/file/'前缀的I/O事件名称
  * total：按照事件名称分组的读写I/O事件发生的总次数
  * total_latency：按照事件名称分组的I/O事件的总等待时间(执行时间)
  * min_latency：按照事件名称分组的I/O事件单次最短等待时间（执行时间）
  * avg_latency：按照事件名分组的I/O事件的平均等待时间（执行时间）
  * max_latency：按照事件名称分组的I/O事件单次最大等待时间（执行时间）
  * count_read：按照事件名称分组的读I/O事件的请求次数
  * total_read：按照事件名称分组的读I/O事件的总字节数
  * avg_read：按照事件名称分组的读I/O事件的平均字节数
  * count_write：按照事件名称分组的写I/O事件的请求次数
  * total_written：按照事件名称分组的写I/O事件的总字节数
  * avg_written：按照事件名称分组的写I/O事件的平均字节数
  * total_requested：按照事件名称分组的读写I/O事件的总字节数

* 视图定义语句
```
# io_global_by_wait_by_bytes
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW io_global_by_wait_by_bytes (
  event_name,  total,  total_latency,  min_latency,  avg_latency,  max_latency,  count_read,  total_read,  avg_read,  count_write,  total_written,  avg_written,  total_requested
) AS
SELECT SUBSTRING_INDEX(event_name, '/', -2) event_name,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      sys.format_time(min_timer_wait) AS min_latency,
      sys.format_time(avg_timer_wait) AS avg_latency,
      sys.format_time(max_timer_wait) AS max_latency,
      count_read,
      sys.format_bytes(sum_number_of_bytes_read) AS total_read,
      sys.format_bytes(IFNULL(sum_number_of_bytes_read / NULLIF(count_read, 0), 0)) AS avg_read,
      count_write,
      sys.format_bytes(sum_number_of_bytes_write) AS total_written,
      sys.format_bytes(IFNULL(sum_number_of_bytes_write / NULLIF(count_write, 0), 0)) AS avg_written,
      sys.format_bytes(sum_number_of_bytes_write + sum_number_of_bytes_read) AS total_requested
  FROM performance_schema.file_summary_by_event_name
WHERE event_name LIKE 'wait/io/file/%'
  AND count_star > 0
ORDER BY sum_number_of_bytes_write + sum_number_of_bytes_read DESC;

# x$io_global_by_wait_by_bytes
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$io_global_by_wait_by_bytes (
  event_name,  total,  total_latency,  min_latency,  avg_latency,  max_latency,  count_read,  total_read,  avg_read,  count_write,  total_written,  avg_written,  total_requested
) AS
SELECT SUBSTRING_INDEX(event_name, '/', -2) AS event_name,
      count_star AS total,
      sum_timer_wait AS total_latency,
      min_timer_wait AS min_latency,
      avg_timer_wait AS avg_latency,
      max_timer_wait AS max_latency,
      count_read,
      sum_number_of_bytes_read AS total_read,
      IFNULL(sum_number_of_bytes_read / NULLIF(count_read, 0), 0) AS avg_read,
      count_write,
      sum_number_of_bytes_write AS total_written,
      IFNULL(sum_number_of_bytes_write / NULLIF(count_write, 0), 0) AS avg_written,
      sum_number_of_bytes_write + sum_number_of_bytes_read AS total_requested
  FROM performance_schema.file_summary_by_event_name
WHERE event_name LIKE 'wait/io/file/%'
  AND count_star > 0
ORDER BY sum_number_of_bytes_write + sum_number_of_bytes_read DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 09:35:20> select * from io_global_by_wait_by_bytes limit 1\G;
*************************** 1. row ***************************
    event_name: innodb/innodb_data_file
          total: 843
  total_latency: 439.19 ms
    min_latency: 0 ps
    avg_latency: 520.99 us
    max_latency: 9.52 ms
    count_read: 627
    total_read: 13.64 MiB
      avg_read: 22.28 KiB
    count_write: 60
  total_written: 12.88 MiB
    avg_written: 219.73 KiB
total_requested: 26.52 MiB
1 row in set (0.01 sec)

ERROR: 
No query specified

admin@localhost : sys 09:35:22> select * from x$io_global_by_wait_by_bytes limit 1\G;
*************************** 1. row ***************************
    event_name: innodb/innodb_data_file
          total: 843
  total_latency: 439194939750
    min_latency: 0
    avg_latency: 520990125
    max_latency: 9521262750
    count_read: 627
    total_read: 14303232
      avg_read: 22812.1722
    count_write: 60
  total_written: 13500416
    avg_written: 225006.9333
total_requested: 27803648
1 row in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-io-global-by-wait-by-bytes.html

------

上一篇： [io_global_by_file_by_latency,x$io_global_by_file_by_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/io_global_by_file_by_latency,x$io_global_by_file_by_latency) | 

下一篇： [io_global_by_wait_by_latency,x$io_global_by_wait_by_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/io_global_by_wait_by_latency,x%24io_global_by_wait_by_latency)