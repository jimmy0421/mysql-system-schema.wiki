* 按照线程ID分组的内存使用统计信息（只统计前台线程），默认情况下按照当前内存使用量进行降序排序，数据来源：memory_summary_by_thread_by_event_name、threads
* memory_by_thread_by_current_bytes和x\$memory_by_thread_by_current_bytes视图字段含义如下：
  * thread_id：内部线程ID
  * user：对于前台线程，该字段显示为account名称，对于后台线程，该字段显示后台线程名称
  * 其他字段含义与memory_by_host_by_current_bytes视图的字段含义相同，详见 2.3.16. memory_by_host_by_current_bytes,x\$memory_by_host_by_current_bytes。但是这里是按照线程分组统计的

* 视图定义语句
```
# memory_by_thread_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW memory_by_thread_by_current_bytes (
  thread_id,  user,  current_count_used,  current_allocated,  current_avg_alloc,  current_max_alloc,  total_allocated
) AS
SELECT thread_id,
      IF(t.name = 'thread/sql/one_connection',
          CONCAT(t.processlist_user, '@', t.processlist_host),
          REPLACE(t.name, 'thread/', '')) user,
      SUM(mt.current_count_used) AS current_count_used,
      sys.format_bytes(SUM(mt.current_number_of_bytes_used)) AS current_allocated,
      sys.format_bytes(IFNULL(SUM(mt.current_number_of_bytes_used) / NULLIF(SUM(current_count_used), 0), 0)) AS current_avg_alloc,
      sys.format_bytes(MAX(mt.current_number_of_bytes_used)) AS current_max_alloc,
      sys.format_bytes(SUM(mt.sum_number_of_bytes_alloc)) AS total_allocated
  FROM performance_schema.memory_summary_by_thread_by_event_name AS mt
  JOIN performance_schema.threads AS t USING (thread_id)
GROUP BY thread_id, IF(t.name = 'thread/sql/one_connection',
          CONCAT(t.processlist_user, '@', t.processlist_host),
          REPLACE(t.name, 'thread/', ''))
ORDER BY SUM(current_number_of_bytes_used) DESC;

# x$memory_by_thread_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$memory_by_thread_by_current_bytes (
  thread_id,  user,  current_count_used,  current_allocated,  current_avg_alloc,  current_max_alloc,  total_allocated
) AS
SELECT t.thread_id,
      IF(t.name = 'thread/sql/one_connection',
          CONCAT(t.processlist_user, '@', t.processlist_host),
          REPLACE(t.name, 'thread/', '')) user,
      SUM(mt.current_count_used) AS current_count_used,
      SUM(mt.current_number_of_bytes_used) AS current_allocated,
      IFNULL(SUM(mt.current_number_of_bytes_used) / NULLIF(SUM(current_count_used), 0), 0) AS current_avg_alloc,
      MAX(mt.current_number_of_bytes_used) AS current_max_alloc,
      SUM(mt.sum_number_of_bytes_alloc) AS total_allocated
  FROM performance_schema.memory_summary_by_thread_by_event_name AS mt
  JOIN performance_schema.threads AS t USING (thread_id)
GROUP BY thread_id, IF(t.name = 'thread/sql/one_connection',
          CONCAT(t.processlist_user, '@', t.processlist_host),
          REPLACE(t.name, 'thread/', ''))
ORDER BY SUM(mt.current_number_of_bytes_used) DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 10:04:07> select * from memory_by_thread_by_current_bytes limit 3;
+-----------+--------------------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| thread_id | user                    | current_count_used | current_allocated | current_avg_alloc | current_max_alloc | total_allocated |
+-----------+--------------------------+--------------------+-------------------+-------------------+-------------------+-----------------+
|        45 | admin@localhost          |                34 | 4.91 MiB          | 147.98 KiB        | 4.00 MiB          | 29.36 MiB      |
|        41 | innodb/dict_stats_thread |                  5 | 176 bytes        | 35 bytes          | 160 bytes        | 346.31 KiB      |
|        47 | admin@localhost          |                  3 | 112 bytes        | 37 bytes          | 80 bytes          | 8.17 KiB        |
+-----------+--------------------------+--------------------+-------------------+-------------------+-------------------+-----------------+
3 rows in set (0.13 sec)

admin@localhost : sys 10:04:58> select * from x$memory_by_thread_by_current_bytes limit 3;
+-----------+--------------------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| thread_id | user                    | current_count_used | current_allocated | current_avg_alloc | current_max_alloc | total_allocated |
+-----------+--------------------------+--------------------+-------------------+-------------------+-------------------+-----------------+
|        45 | admin@localhost          |                19 |          5102538 |      268554.6316 |          4194304 |        44995979 |
|        41 | innodb/dict_stats_thread |                  5 |              176 |          35.2000 |              160 |          354620 |
|        47 | admin@localhost          |                  3 |              112 |          37.3333 |                80 |            8368 |
+-----------+--------------------------+--------------------+-------------------+-------------------+-------------------+-----------------+
3 rows in set (0.12 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-memory-by-thread-by-current-bytes.html

------

上一篇： [memory_by_host_by_current_bytes,x$memory_by_host_by_current_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/memory_by_host_by_current_bytes,x$memory_by_host_by_current_bytes) | 

下一篇： [memory_by_user_by_current_bytes,x$memory_by_user_by_current_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/memory_by_user_by_current_bytes,x%24memory_by_user_by_current_bytes)