* 按照事件名称分组、IO操作时间排序的全局I/O等待时间统计信息，数据来源：file_summary_by_event_name
* io_global_by_wait_by_latency和x\$io_global_by_wait_by_latency视图字段含义如下：
  * EVENT_NAME：去掉了'wait/io/file/'前缀的I/O事件名称
  * total：I/O事件的发生总次数
  * total_latency：I/O事件的总等待时间（执行时间）
  * avg_latency：I/O事件的平均等待时间（执行时间）
  * max_latency：I/O事件单次最大等待时间（执行时间）
  * read_latency：读I/O事件的总等待时间（执行时间）
  * write_latency：写I/O事件的总等待时间（执行时间）
  * misc_latency：其他混杂I/O事件的总等待时间（执行时间）
  * count_read：读I/O事件的总请求次数
  * total_read：读I/O事件的总字节数
  * avg_read：读I/O事件的平均字节数
  * count_write：写I/O事件的总请求次数
  * total_written：写I/O事件的总字节数
  * avg_written：写I/O事件的平均字节数

* 视图定义语句
```
# io_global_by_wait_by_latency
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW io_global_by_wait_by_latency (
  event_name,  total,  total_latency,  avg_latency,  max_latency,  read_latency,  write_latency,  misc_latency,  count_read,  total_read,  avg_read,  count_write,  total_written,  avg_written
) AS
SELECT SUBSTRING_INDEX(event_name, '/', -2) AS event_name,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      sys.format_time(avg_timer_wait) AS avg_latency,
      sys.format_time(max_timer_wait) AS max_latency,
      sys.format_time(sum_timer_read) AS read_latency,
      sys.format_time(sum_timer_write) AS write_latency,
      sys.format_time(sum_timer_misc) AS misc_latency,
      count_read,
      sys.format_bytes(sum_number_of_bytes_read) AS total_read,
      sys.format_bytes(IFNULL(sum_number_of_bytes_read / NULLIF(count_read, 0), 0)) AS avg_read,
      count_write,
      sys.format_bytes(sum_number_of_bytes_write) AS total_written,
      sys.format_bytes(IFNULL(sum_number_of_bytes_write / NULLIF(count_write, 0), 0)) AS avg_written
  FROM performance_schema.file_summary_by_event_name
WHERE event_name LIKE 'wait/io/file/%'
  AND count_star > 0
ORDER BY sum_timer_wait DESC;

# x$io_global_by_wait_by_latency
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$io_global_by_wait_by_latency (
  event_name,  total,  total_latency,  avg_latency,  max_latency,  read_latency,  write_latency,  misc_latency,  count_read,  total_read,  avg_read,  count_write,  total_written,  avg_written
) AS
SELECT SUBSTRING_INDEX(event_name, '/', -2) AS event_name,
      count_star AS total,
      sum_timer_wait AS total_latency,
      avg_timer_wait AS avg_latency,
      max_timer_wait AS max_latency,
      sum_timer_read AS read_latency,
      sum_timer_write AS write_latency,
      sum_timer_misc AS misc_latency,
      count_read,
      sum_number_of_bytes_read AS total_read,
      IFNULL(sum_number_of_bytes_read / NULLIF(count_read, 0), 0) AS avg_read,
      count_write,
      sum_number_of_bytes_write AS total_written,
      IFNULL(sum_number_of_bytes_write / NULLIF(count_write, 0), 0) AS avg_written
  FROM performance_schema.file_summary_by_event_name
WHERE event_name LIKE 'wait/io/file/%'
  AND count_star > 0
ORDER BY sum_timer_wait DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 09:35:52> select * from io_global_by_wait_by_latency limit 1\G;
*************************** 1. row ***************************
  event_name: innodb/innodb_data_file
        total: 843
total_latency: 439.19 ms
  avg_latency: 520.99 us
  max_latency: 9.52 ms
read_latency: 317.18 ms
write_latency: 105.05 ms
misc_latency: 16.96 ms
  count_read: 627
  total_read: 13.64 MiB
    avg_read: 22.28 KiB
  count_write: 60
total_written: 12.88 MiB
  avg_written: 219.73 KiB
1 row in set (0.01 sec)

ERROR: 
No query specified

admin@localhost : sys 09:35:55> select * from x$io_global_by_wait_by_latency limit 1\G;
*************************** 1. row ***************************
  event_name: innodb/innodb_data_file
        total: 843
total_latency: 439194939750
  avg_latency: 520990125
  max_latency: 9521262750
read_latency: 317177728125
write_latency: 105052561875
misc_latency: 16964649750
  count_read: 627
  total_read: 14303232
    avg_read: 22812.1722
  count_write: 60
total_written: 13500416
  avg_written: 225006.9333
1 row in set (0.01 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-io-global-by-wait-by-latency.html

------

上一篇： [io_global_by_wait_by_bytes,x$io_global_by_wait_by_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/io_global_by_wait_by_bytes,x$io_global_by_wait_by_bytes) | 

下一篇： [latest_file_io,x$latest_file_io视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/latest_file_io,x%24latest_file_io)