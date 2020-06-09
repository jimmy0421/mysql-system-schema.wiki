* 按用户分组的阶段事件摘要信息，默认情况下按照用户名和阶段事件总延迟时间(执行时间)降序排序。数据来源：events_stages_summary_by_user_by_event_name
* user_summary_by_stages和x\$user_summary_by_stages视图字段含义如下：
  * user：客户端用户名。如果在performance_schema表中user列为NULL，则假定为后台线程，该字段为'background',如果为前台线程，则该字段对应具体的用户名
  * EVENT_NAME：阶段事件名称
  * total：对应用户的阶段事件的总次数
  * total_latency：对应用户的阶段事件的总等待时间(执行时间)
  * avg_latency：对应用户的阶段事件的平均等待时间(执行时间)

* 视图定义语句
```
# user_summary_by_stages
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW user_summary_by_stages (
  user,  event_name,  total,  total_latency,  avg_latency
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      event_name,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      sys.format_time(avg_timer_wait) AS avg_latency
  FROM performance_schema.events_stages_summary_by_user_by_event_name
WHERE sum_timer_wait != 0
ORDER BY user, sum_timer_wait DESC;

# x$user_summary_by_stages
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$user_summary_by_stages (
  user,  event_name,  total,  total_latency,  avg_latency
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      event_name,
      count_star AS total,
      sum_timer_wait AS total_latency,
      avg_timer_wait AS avg_latency
  FROM performance_schema.events_stages_summary_by_user_by_event_name
WHERE sum_timer_wait != 0
ORDER BY user, sum_timer_wait DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 12:56:51> select * from user_summary_by_stages limit 3;
+------------+-------------------------------+-------+---------------+-------------+
| user      | event_name                    | total | total_latency | avg_latency |
+------------+-------------------------------+-------+---------------+-------------+
| background | stage/innodb/buffer pool load |    1 | 12.56 s      | 12.56 s    |
+------------+-------------------------------+-------+---------------+-------------+
1 row in set (0.01 sec)

admin@localhost : sys 12:57:10> select * from x$user_summary_by_stages limit 3;
+------------+-------------------------------+-------+----------------+----------------+
| user      | event_name                    | total | total_latency  | avg_latency    |
+------------+-------------------------------+-------+----------------+----------------+
| background | stage/innodb/buffer pool load |    1 | 12561724877000 | 12561724877000 |
+------------+-------------------------------+-------+----------------+----------------+
1 row in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-user-summary-by-stages.html

------

上一篇： [user_summary_by_file_io_type,x$user_summary_by_file_io_type视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/user_summary_by_file_io_type,x$user_summary_by_file_io_type) | 

下一篇： [user_summary_by_statement_latency,x$user_summary_by_statement_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/user_summary_by_statement_latency,x%24user_summary_by_statement_latency)