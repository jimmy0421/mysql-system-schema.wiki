* 按照内存分配类型（事件类型）分组的内存使用统计信息，默认情况下按照当前内存使用量进行降序排序，数据来源：memory_summary_global_by_event_name
* memory_global_by_current_bytes和x\$memory_global_by_current_bytes视图字段含义如下：
  * EVENT_NAME：内存事件名称
  * CURRENT_COUNT：当前已分配且未释放的内存对应的内存事件发生的总次数(内存分配次数)
  * current_alloc：当前已分配且未释放的内存字节数
  * current_avg_alloc：当前已分配且未释放的内存对应的内存事件平均内存字节数(平均每次内存分配的字节数)
  * high_count：内存事件发生的历史最高位(高水位)次数（来自memory_summary_global_by_event_name表中的HIGH_COUNT_USED字段：如果CURRENT_COUNT_USED增加1是一个新的最高值，则该字段值相应增加 ）
  * high_alloc：内存分配的历史最高位(高水位)字节数（来自memory_summary_global_by_event_name表中的HIGH_NUMBER_OF_BYTES_USED字段：如果CURRENT_NUMBER_OF_BYTES_USED增加N之后是一个新的最高值，则该字段值相应增加）
  * high_avg_alloc：内存事件发生的历史最高位(高水位)次数对应的平均每次内存分配的字节数(high_number_of_bytes_used/high_count_used)

* 视图定义语句
```
# memory_global_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW memory_global_by_current_bytes (
  event_name,  current_count,  current_alloc,  current_avg_alloc,  high_count,  high_alloc,  high_avg_alloc
) AS
SELECT event_name,
      current_count_used AS current_count,
      sys.format_bytes(current_number_of_bytes_used) AS current_alloc,
      sys.format_bytes(IFNULL(current_number_of_bytes_used / NULLIF(current_count_used, 0), 0)) AS current_avg_alloc,
      high_count_used AS high_count,
      sys.format_bytes(high_number_of_bytes_used) AS high_alloc,
      sys.format_bytes(IFNULL(high_number_of_bytes_used / NULLIF(high_count_used, 0), 0)) AS high_avg_alloc
  FROM performance_schema.memory_summary_global_by_event_name
WHERE current_number_of_bytes_used > 0
ORDER BY current_number_of_bytes_used DESC;

# x$memory_global_by_current_bytes
CREATE OR REPLACE
  ALGORITHM = MERGE
  DEFINER = 'root'@'localhost'
  SQL SECURITY INVOKER
VIEW x$memory_global_by_current_bytes (
  event_name,  current_count,  current_alloc,  current_avg_alloc,  high_count,  high_alloc,  high_avg_alloc
) AS
SELECT event_name,
      current_count_used AS current_count,
      current_number_of_bytes_used AS current_alloc,
      IFNULL(current_number_of_bytes_used / NULLIF(current_count_used, 0), 0) AS current_avg_alloc,
      high_count_used AS high_count,
      high_number_of_bytes_used AS high_alloc,
      IFNULL(high_number_of_bytes_used / NULLIF(high_count_used, 0), 0) AS high_avg_alloc
  FROM performance_schema.memory_summary_global_by_event_name
WHERE current_number_of_bytes_used > 0
ORDER BY current_number_of_bytes_used DESC;
```

* 视图查询信息示例
```
admin@localhost : sys 10:05:24> select * from memory_global_by_current_bytes limit 3;
+-----------------------------------------------------------------+---------------+---------------+-------------------+------------+------------+----------------+
| event_name                                                      | current_count | current_alloc | current_avg_alloc | high_count | high_alloc | high_avg_alloc |
+-----------------------------------------------------------------+---------------+---------------+-------------------+------------+------------+----------------+
| memory/innodb/lock0lock                                        |          9166 | 14.20 MiB    | 1.59 KiB          |      9166 | 14.20 MiB  | 1.59 KiB      |
| memory/performance_schema/events_statements_history_long        |            1 | 13.66 MiB    | 13.66 MiB        |          1 | 13.66 MiB  | 13.66 MiB      |
| memory/performance_schema/events_statements_history_long.tokens |            1 | 9.77 MiB      | 9.77 MiB          |          1 | 9.77 MiB  | 9.77 MiB      |
+-----------------------------------------------------------------+---------------+---------------+-------------------+------------+------------+----------------+
3 rows in set (0.01 sec)

admin@localhost : sys 10:07:19> select * from x$memory_global_by_current_bytes limit 3;
+-----------------------------------------------------------------+---------------+---------------+-------------------+------------+------------+----------------+
| event_name                                                      | current_count | current_alloc | current_avg_alloc | high_count | high_alloc | high_avg_alloc |
+-----------------------------------------------------------------+---------------+---------------+-------------------+------------+------------+----------------+
| memory/innodb/lock0lock                                        |          9166 |      14885584 |        1624.0000 |      9166 |  14885584 |      1624.0000 |
| memory/performance_schema/events_statements_history_long        |            1 |      14320000 |    14320000.0000 |          1 |  14320000 |  14320000.0000 |
| memory/performance_schema/events_statements_history_long.tokens |            1 |      10240000 |    10240000.0000 |          1 |  10240000 |  10240000.0000 |
+-----------------------------------------------------------------+---------------+---------------+-------------------+------------+------------+----------------+
3 rows in set (0.00 sec)
```

* 参考链接：https://dev.mysql.com/doc/refman/5.7/en/sys-memory-global-by-current-bytes.html

------

上一篇： [memory_by_user_by_current_bytes,x$memory_by_user_by_current_bytes视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/memory_by_user_by_current_bytes,x$memory_by_user_by_current_bytes) | 

下一篇： [memory_global_total,x$memory_global_total视图](https://github.com/xiaoboluo768/mysql-system-schema/wiki/memory_global_total,x%24memory_global_total)