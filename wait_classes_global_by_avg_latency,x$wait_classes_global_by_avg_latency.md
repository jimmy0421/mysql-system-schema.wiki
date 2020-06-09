* 按照数据库事件大类(等待事件名称层级中前三层组件组成的名称前缀)分组（如：wait/io/table、wait/io/file、wait/lock/table）的等待事件平均延迟时间（总IO等待时间/总IOS）等摘要信息，默认按照平均延迟时间(执行时间)降序排序。数据来源：events_waits_summary_global_by_event_name
  * 该视图忽略空闲事件信息
* wait_classes_global_by_avg_latency和x\$wait_classes_global_by_avg_latency视图字段含义如下：
  * event_class：事件类别，事件名称层级中前三层组件组成的名称前缀，如'wait/io/file/sql/slow_log'，截取后保留'wait/io/file' 字符串作为事件类别
  * total：对应事件大类的事件总次数
  * total_latency：对应事件大类的事件总等待时间(执行时间)
  * min_latency：对应事件大类的单次事件最小等待时间(执行时间)
  * avg_latency：对应事件大类中，每个事件的平均等待时间(执行时间)
  * max_latency：对应事件大类的单次事件在最大等待时间(执行时间)

* 视图定义语句
```
# wait_classes_global_by_avg_latency
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW wait_classes_global_by_avg_latency (
  event_class,  total,  total_latency,  min_latency,  avg_latency,  max_latency
) AS
SELECT SUBSTRING_INDEX(event_name,'/', 3) AS event_class,
      SUM(COUNT_STAR) AS total,
      sys.format_time(CAST(SUM(sum_timer_wait) AS UNSIGNED)) AS total_latency,
      sys.format_time(MIN(min_timer_wait)) AS min_latency,
      sys.format_time(IFNULL(SUM(sum_timer_wait) / NULLIF(SUM(COUNT_STAR), 0), 0)) AS avg_latency,
      sys.format_time(CAST(MAX(max_timer_wait) AS UNSIGNED)) AS max_latency
  FROM performance_schema.events_waits_summary_global_by_event_name
WHERE sum_timer_wait > 0
  AND event_name != 'idle'
GROUP BY event_class
ORDER BY IFNULL(SUM(sum_timer_wait) / NULLIF(SUM(COUNT_STAR), 0), 0) DESC;

# x$wait_classes_global_by_avg_latency
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$wait_classes_global_by_avg_latency (
  event_class,  total,  total_latency,  min_latency,  avg_latency,  max_latency
) AS
SELECT SUBSTRING_INDEX(event_name,'/', 3) AS event_class,
      SUM(COUNT_STAR) AS total,
      SUM(sum_timer_wait) AS total_latency,
      MIN(min_timer_wait) AS min_latency,
      IFNULL(SUM(sum_timer_wait) / NULLIF(SUM(COUNT_STAR), 0), 0) AS avg_latency,
      MAX(max_timer_wait) AS max_latency
  FROM performance_schema.events_waits_summary_global_by_event_name
WHERE sum_timer_wait > 0
  AND event_name != 'idle'
GROUP BY event_class
ORDER BY IFNULL(SUM(sum_timer_wait) / NULLIF(SUM(COUNT_STAR), 0), 0) DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 12:58:11> select * from wait_classes_global_by_avg_latency limit 3;
+--------------------+-------+---------------+-------------+-------------+-------------+
| event_class        | total | total_latency | min_latency | avg_latency | max_latency |
+--------------------+-------+---------------+-------------+-------------+-------------+
| wait/lock/metadata |    2 | 56.57 m      | 12.94 m    | 28.28 m    | 43.63 m    |
| wait/synch/cond    |  7980 | 4.37 h        | 0 ps        | 1.97 s      | 5.01 s      |
| wait/io/socket    | 28988 | 21.02 s      | 0 ps        | 725.29 us  | 103.18 ms  |
+--------------------+-------+---------------+-------------+-------------+-------------+
3 rows in set (0.05 sec)

admin@localhost : sys 12:58:22> select * from x$wait_classes_global_by_avg_latency limit 3;
+--------------------+-------+-------------------+-----------------+-----------------------+------------------+
| event_class        | total | total_latency    | min_latency    | avg_latency          | max_latency      |
+--------------------+-------+-------------------+-----------------+-----------------------+------------------+
| wait/lock/metadata |    2 |  3393932470401750 | 776378395041375 | 1696966235200875.0000 | 2617554075360375 |
| wait/synch/cond    |  7980 | 15739342570225500 |              0 |    1972348693010.7143 |    5006888904375 |
| wait/io/socket    | 28990 |    21024710924250 |              0 |        725240114.6689 |    103181011500 |
+--------------------+-------+-------------------+-----------------+-----------------------+------------------+
3 rows in set (0.02 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-wait-classes-global-by-avg-latency.html

------

上一篇： [version视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/version) | 

下一篇： [wait_classes_global_by_latency,x$wait_classes_global_by_latency视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/wait_classes_global_by_latency,x%24wait_classes_global_by_latency)