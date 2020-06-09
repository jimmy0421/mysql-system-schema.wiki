* 按用户和语句事件类型（事件类型名称为语句事件的event_name截取最后一部分字符串）分组的语句摘要信息，默认情况下按照用户名和对应语句的总延迟时间(执行时间)降序排序。数据来源：events_statements_summary_by_user_by_event_name
* user_summary_by_statement_type和x\$user_summary_by_statement_type视图字段含义如下：
  * user：客户端用户名。如果在performance_schema表中user列为NULL，则假定为后台线程，该字段为'background',如果为前台线程，则该字段对应具体的用户名
  * statement：语句事件名称的最后一部分字符串
  * 其他字段含义与 2.3.45. user_summary_by_statement_latency,x\$user_summary_by_statement_latency 视图的字段含义相同

* 视图定义语句
```
# user_summary_by_statement_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW user_summary_by_statement_type (
  user,  statement,  total,  total_latency,  max_latency,  lock_latency,  rows_sent,  rows_examined,  rows_affected,  full_scans
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      SUBSTRING_INDEX(event_name, '/', -1) AS statement,
      count_star AS total,
      sys.format_time(sum_timer_wait) AS total_latency,
      sys.format_time(max_timer_wait) AS max_latency,
      sys.format_time(sum_lock_time) AS lock_latency,
      sum_rows_sent AS rows_sent,
      sum_rows_examined AS rows_examined,
      sum_rows_affected AS rows_affected,
      sum_no_index_used + sum_no_good_index_used AS full_scans
  FROM performance_schema.events_statements_summary_by_user_by_event_name
WHERE sum_timer_wait != 0
ORDER BY user, sum_timer_wait DESC;

# x$user_summary_by_statement_type
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$user_summary_by_statement_type (
  user,  statement,  total,  total_latency,  max_latency,  lock_latency,  rows_sent,  rows_examined,  rows_affected,  full_scans
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      SUBSTRING_INDEX(event_name, '/', -1) AS statement,
      count_star AS total,
      sum_timer_wait AS total_latency,
      max_timer_wait AS max_latency,
      sum_lock_time AS lock_latency,
      sum_rows_sent AS rows_sent,
      sum_rows_examined AS rows_examined,
      sum_rows_affected AS rows_affected,
      sum_no_index_used + sum_no_good_index_used AS full_scans
  FROM performance_schema.events_statements_summary_by_user_by_event_name
WHERE sum_timer_wait != 0
ORDER BY user, sum_timer_wait DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 12:57:38> select * from user_summary_by_statement_type limit 3;
+-------+-------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
| user  | statement  | total | total_latency | max_latency | lock_latency | rows_sent | rows_examined | rows_affected | full_scans |
+-------+-------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
| admin | alter_table |    2 | 56.56 m      | 43.62 m    | 0 ps        |        0 |            0 |            0 |          0 |
| admin | select      |  3662 | 5.53 m        | 2.02 m      | 4.73 s      |      6000 |      17532984 |            0 |        148 |
| admin | insert      |  1159 | 36.04 s      | 337.22 ms  | 14.23 s      |        0 |            0 |          1159 |          0 |
+-------+-------------+-------+---------------+-------------+--------------+-----------+---------------+---------------+------------+
3 rows in set (0.00 sec)

admin@localhost : sys 12:57:50> select * from x$user_summary_by_statement_type limit 3;
+-------+-------------+-------+------------------+------------------+----------------+-----------+---------------+---------------+------------+
| user  | statement  | total | total_latency    | max_latency      | lock_latency  | rows_sent | rows_examined | rows_affected | full_scans |
+-------+-------------+-------+------------------+------------------+----------------+-----------+---------------+---------------+------------+
| admin | alter_table |    2 | 3393877088372000 | 2617456143674000 |              0 |        0 |            0 |            0 |          0 |
| admin | select      |  3663 |  331756087959000 |  121243627173000 |  4733109000000 |      6003 |      17533557 |            0 |        149 |
| admin | insert      |  1159 |  36041502943000 |    337218573000 | 14229439000000 |        0 |            0 |          1159 |          0 |
+-------+-------------+-------+------------------+------------------+----------------+-----------+---------------+---------------+------------+
3 rows in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-user-summary-by-statement-type.html

------

上一篇： [user_summary_by_statement_latency,x$user_summary_by_statement_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/user_summary_by_statement_latency,x$user_summary_by_statement_latency) | 

下一篇： [version视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/version)