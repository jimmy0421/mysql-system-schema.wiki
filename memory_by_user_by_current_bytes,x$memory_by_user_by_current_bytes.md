* 按照用户分组的内存使用统计信息，默认按照当前内存使用量进行降序排序，数据来源：memory_summary_by_user_by_event_name
* memory_by_user_by_current_bytes和x\$memory_by_user_by_current_bytes视图字段含义如下：
  * user：客户端用户名。对于后台线程，该字段显示为background，对于前台线程，该字段显示user名称(不是account，不包含host部分)
  * 其他字段含义与memory_by_host_by_current_bytes视图的字段含义相同，详见 2.3.16. memory_by_host_by_current_bytes,x\$memory_by_host_by_current_bytes。但是这里是按照用户名分组统计的

* 视图定义语句
```
# memory_by_user_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW memory_by_user_by_current_bytes (
  user,  current_count_used,  current_allocated,  current_avg_alloc,  current_max_alloc,  total_allocated
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      SUM(current_count_used) AS current_count_used,
      sys.format_bytes(SUM(current_number_of_bytes_used)) AS current_allocated,
      sys.format_bytes(IFNULL(SUM(current_number_of_bytes_used) / NULLIF(SUM(current_count_used), 0), 0)) AS current_avg_alloc,
      sys.format_bytes(MAX(current_number_of_bytes_used)) AS current_max_alloc,
      sys.format_bytes(SUM(sum_number_of_bytes_alloc)) AS total_allocated
  FROM performance_schema.memory_summary_by_user_by_event_name
GROUP BY IF(user IS NULL, 'background', user)
ORDER BY SUM(current_number_of_bytes_used) DESC;

# x$memory_by_user_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = TEMPTABLE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$memory_by_user_by_current_bytes (
  user,  current_count_used,  current_allocated,  current_avg_alloc,  current_max_alloc,  total_allocated
) AS
SELECT IF(user IS NULL, 'background', user) AS user,
      SUM(current_count_used) AS current_count_used,
      SUM(current_number_of_bytes_used) AS current_allocated,
      IFNULL(SUM(current_number_of_bytes_used) / NULLIF(SUM(current_count_used), 0), 0) AS current_avg_alloc,
      MAX(current_number_of_bytes_used) AS current_max_alloc,
      SUM(sum_number_of_bytes_alloc) AS total_allocated
  FROM performance_schema.memory_summary_by_user_by_event_name
GROUP BY IF(user IS NULL, 'background', user)
ORDER BY SUM(current_number_of_bytes_used) DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 10:05:02> select * from memory_by_user_by_current_bytes limit 3;
+------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| user      | current_count_used | current_allocated | current_avg_alloc | current_max_alloc | total_allocated |
+------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| admin      |              58291 | 36.71 MiB        | 660 bytes        | 14.20 MiB        | 2.41 GiB        |
| background |                  5 | 176 bytes        | 35 bytes          | 160 bytes        | 358.17 KiB      |
| qfsys      |                  0 | 0 bytes          | 0 bytes          | 0 bytes          | 0 bytes        |
+------------+--------------------+-------------------+-------------------+-------------------+-----------------+
3 rows in set (0.01 sec)

admin@localhost : sys 10:05:21> select * from x$memory_by_user_by_current_bytes limit 3;
+------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| user      | current_count_used | current_allocated | current_avg_alloc | current_max_alloc | total_allocated |
+------------+--------------------+-------------------+-------------------+-------------------+-----------------+
| admin      |              58278 |          38460932 |          659.9563 |          14885584 |      2586890836 |
| background |                  5 |              176 |          35.2000 |              160 |          366828 |
| qfsys      |                  0 |                0 |            0.0000 |                0 |              0 |
+------------+--------------------+-------------------+-------------------+-------------------+-----------------+
3 rows in set (0.01 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-memory-by-user-by-current-bytes.html

------

上一篇： [memory_by_thread_by_current_bytes,x$memory_by_thread_by_current_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/memory_by_thread_by_current_bytes,x$memory_by_thread_by_current_bytes) | 

下一篇： [memory_global_by_current_bytes,x$memory_global_by_current_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/memory_global_by_current_bytes,x%24memory_global_by_current_bytes)