* 按照用户和事件类型(事件名称)分组的文件I/O等待和IOS摘要信息，默认情况下按照用户名和总文件I/O时间延迟时间(执行时间)降序排序。数据来源：events_waits_summary_by_user_by_event_name
* user_summary_by_file_io_type和x\$user_summary_by_file_io_type视图字段含义如下：
  * user：客户端用户名。如果在performance_schema表中user列为NULL，则假定为后台线程，该字段为'background',如果为前台线程，则该字段对应具体的用户名
  * EVENT_NAME：文件I/O事件名称
  * total：对应用户发生的文件I/O事件总次数
  * latency：对应用户的文件I/O事件的总等待时间(执行时间)
  * max_latency：对应用户的单次文件I/O事件的最大等待时间(执行时间)

* 视图定义语句
```
# user_summary_by_file_io_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW user_summary_by_file_io_type (
  user,  event_name,  total,  latency,  max_latency
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      event_name,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS latency,
      sys.format_time(max_timer_wait) AS max_latency
  FROM performance_schema.events_waits_summary_by_user_by_event_name
WHERE event_name LIKE 'wait/io/file%'
  AND count_star > 0
ORDER BY user, sum_timer_wait DESC;

# x$user_summary_by_file_io_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$user_summary_by_file_io_type (
  user,  event_name,  total,  latency,  max_latency
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      event_name,
      count_star AS total,
      sum_timer_wait AS latency,
      max_timer_wait AS max_latency
  FROM performance_schema.events_waits_summary_by_user_by_event_name
WHERE event_name LIKE 'wait/io/file%'
  AND count_star > 0
ORDER BY user, sum_timer_wait DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 12:56:24> select * from user_summary_by_file_io_type limit 3;
+-------+-------------------------------------+-------+---------+-------------+
| user  | event_name                          | total | latency | max_latency |
+-------+-------------------------------------+-------+---------+-------------+
| admin | wait/io/file/sql/io_cache          | 27955 | 10.53 s | 67.61 ms    |
| admin | wait/io/file/innodb/innodb_log_file |  912 | 2.14 s  | 28.22 ms    |
| admin | wait/io/file/sql/binlog            |  879 | 2.05 s  | 31.75 ms    |
+-------+-------------------------------------+-------+---------+-------------+
3 rows in set (0.00 sec)

admin@localhost : sys 12:56:48> select * from x$user_summary_by_file_io_type limit 3;
+-------+-------------------------------------+-------+----------------+-------------+
| user  | event_name                          | total | latency        | max_latency |
+-------+-------------------------------------+-------+----------------+-------------+
| admin | wait/io/file/sql/io_cache          | 27955 | 10534662677625 | 67608294000 |
| admin | wait/io/file/innodb/innodb_log_file |  912 |  2143870695375 | 28216455000 |
| admin | wait/io/file/sql/binlog            |  879 |  2054976453000 | 31745275125 |
+-------+-------------------------------------+-------+----------------+-------------+
3 rows in set (0.01 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-user-summary-by-file-io-type.html

------

上一篇： [user_summary_by_file_io,x$user_summary_by_file_io视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/user_summary_by_file_io,x$user_summary_by_file_io) | 

下一篇： [user_summary_by_stages,x$user_summary_by_stages视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/user_summary_by_stages,x%24user_summary_by_stages)